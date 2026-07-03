📈 Stock Amplefire: Agentic AI Technical Analysis
Stock Amplefire is an advanced, automated n8n workflow that functions as an AI-powered quantitative and visual stock analyst. By leveraging parallel processing, the workflow simultaneously pulls raw market data for algorithmic calculation and generates visual charts for multimodal AI inspection. A final "Senior Technical Analyst" LLM agent synthesizes both data streams into a structured, actionable trading summary.

🧠 Architecture Overview
This workflow utilizes a Dual-Agent Synthesis pattern:

Agent 1 (Visual Analyst): Uses Google's Gemini 2.0 Flash Vision to inspect candlestick charts and extract visual cues (trend direction, candlestick patterns, RSI divergence).

Agent 2 (Quantitative Analyst): Uses custom JavaScript nodes to parse time-series data, calculate Fibonacci retracement levels, and evaluate MACD/Bollinger Band positions.

Synthesis Agent: Merges the structured JSON outputs from both agents to generate a cohesive, five-part market report.

⚙️ Prerequisites & Credentials
To run this workflow, you will need an active n8n instance and the following API credentials:

Google Gemini API: Required for the Google Gemini(PaLM) Api account credential to power the visual and synthesis agents (using gemini-2.0-flash).

Twelve Data API: Required for pulling historical price data, MACD, and Bollinger Bands. (Configured dynamically via the TwelveData_API_Key variable).

Chart-Img API: Required for generating the advanced TradingView charts. Uses Header Auth account (Content-Type: application/json).

🔄 Workflow Logic & Data Flow
1. Trigger & Initialization
Workflow Input Trigger: Accepts dynamic inputs like ticker (e.g., AAPL) and chart_style.

Set Variables: Injects the target stock symbol and the Twelve Data API key into the pipeline.

2. Parallel Processing Branches
📉 Branch A: Visual Analysis
Get Chart URL: Sends a POST request to api.chart-img.com to generate a 1W (weekly) candlestick chart with Volume, EMA (200), and RSI overlays.

Download Chart: Fetches the generated image binary.

Analyze an Image (Gemini 2.0 Flash): Acts as a visual analyst. It reviews the chart image and strictly outputs a JSON object containing visual deductions: rsiNumeric, rsiState, trendDirection, candlestickPatterns, emaRelation, and visual priceZones.

📊 Branch B: Quantitative Analysis
Get Price History / Bollinger Bands / MACD: Three parallel HTTP requests pull technical indicators from Twelve Data.

Calculate Support Resistance (Code Node): Analyzes the raw closing prices to algorithmically map out local minimums (support) and maximums (resistance), alongside calculating exact Fibonacci levels.

Organizing Data (Code Node): Merges the raw indicator data into a comprehensive technical JSON. (Note: The internal logic for bullish/bearish sentiment tagging in this specific node contains localized Hebrew strings—e.g., "מחיר מעל רצועת בולינגר העליונה"—which can be translated to English based on your localization needs).

3. Synthesis & Output
Merge: The structured JSONs from Branch A and Branch B are combined.

Wrap as JSON for GPT: Formats the combined data safely for the final LLM prompt.

Message a Model (Gemini 2.0 Flash): Taking the persona of a Senior Technical Analyst, this node writes a strict 5-section report:

Quick Stats

Candles and EMA

RSI

Indicator Synthesis

Actionable Takeaway

Set Final Response: Packages the text summary and the generated chart image URL for delivery to your front-end, email, or database.

🚀 Setup Instructions
Download the stock amplefire.json file.

Open your n8n workspace.

Click Add Workflow -> Import from File and select the JSON file.

Open the credential modals for the Chart-Img (Header Auth), Twelve Data (API Params), and Google Gemini nodes to input your specific keys.

Click Execute Workflow and pass a test payload (e.g., {"ticker": "AAPL"}) to verify the pipeline.