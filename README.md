# Tech Forex Trading Analysis Tool

A comprehensive Python software tool for analyzing Forex trading charts, specifically designed for Deriv indices (Boom, Crash, Volatility, and Jump indices). The tool utilizes price action analysis, smart money concepts, and ICT (Inner Circle Trader) trading methodologies to generate predictive entries that could lead to profitable trades.

## Features

### 1. Data Collection
- **API Integration**: Fetches historical and real-time price data via Deriv WebSocket API
- **Database Storage**: Stores data in SQLite or PostgreSQL for efficient analysis
- **Real-time Updates**: Continuously updates price data for live analysis

### 2. Market Analysis
- **Price Action Analysis**:
  - Identifies key support and resistance levels
  - Detects trend directions
  - Recognizes chart patterns (double tops/bottoms, triangles)
  - Calculates technical indicators (RSI, MACD, Bollinger Bands)
  
- **Smart Money Concepts**:
  - Identifies order blocks (institutional buying/selling zones)
  - Detects liquidity zones (stop loss areas)
  - Calculates volume profile and value areas
  - Analyzes accumulation/distribution phases
  
- **ICT Trading Strategies**:
  - Market structure analysis (break of structure)
  - Fair Value Gap (FVG) identification
  - Mitigation zone detection
  - Breaker block identification

### 3. Predictive Modeling
- **Machine Learning**: Uses Random Forest or Gradient Boosting classifiers
- **Feature Engineering**: Extracts 50+ technical features for prediction
- **Signal Generation**: Provides BUY/SELL/HOLD signals with confidence scores
- **Backtesting**: Comprehensive backtesting framework to evaluate strategy performance

### 4. User Interface
- **Modern PyQt6 GUI**: Intuitive and user-friendly interface
- **Real-time Charts**: Interactive price charts with support/resistance levels
- **Signal Display**: Table view of recent trading signals
- **Analysis Reports**: Detailed text analysis of market conditions
- **Backtest Results**: Performance metrics and trade statistics

### 5. Alerts and Notifications
- **Email Alerts**: Sends email notifications for high-confidence signals
- **SMS Alerts**: Optional SMS notifications via Twilio
- **Configurable Thresholds**: Set minimum confidence levels for alerts

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Step 1: Clone or Download
```bash
cd Tech_Forex
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Install TA-Lib (Optional but Recommended)

**Windows:**
1. Download TA-Lib wheel from: https://www.lfd.uci.edu/~gohlke/pythonlibs/#ta-lib
2. Install the appropriate wheel file:
```bash
pip install TA_Lib-0.4.28-cp39-cp39-win_amd64.whl  # Adjust version as needed
```

**Linux:**
```bash
sudo apt-get install ta-lib
pip install TA-Lib
```

**macOS:**
```bash
brew install ta-lib
pip install TA-Lib
```

### Step 4: Configure the Application

1. Edit `config.yaml`:
   - Set your Deriv API `app_id` (get from https://deriv.com/)
   - Configure database settings (SQLite by default)
   - Set up email/SMS notifications if desired

2. **For Email Notifications** (Gmail example):
   - Enable "Less secure app access" or use App Password
   - Update `config.yaml` with your email credentials

3. **For SMS Notifications** (Twilio):
   - Sign up at https://www.twilio.com/
   - Get Account SID and Auth Token
   - Update `config.yaml` with Twilio credentials

## Usage

### Starting the Application

```bash
python main.py
```

### Using the Interface

1. **Select Symbol**: Choose a Deriv index from the dropdown menu
2. **Click Analyze**: The tool will:
   - Fetch historical data (if needed)
   - Perform comprehensive analysis
   - Generate trading signals
   - Display results in charts and tables

3. **View Results**:
   - **Charts Tab**: Visual price action with support/resistance and signals
   - **Signals Tab**: Table of recent trading signals
   - **Analysis Tab**: Detailed text report of analysis
   - **Backtest Tab**: Performance metrics from backtesting

### Understanding Signals

- **BUY Signal**: Predicted upward price movement (confidence > 70%)
- **SELL Signal**: Predicted downward price movement (confidence > 70%)
- **HOLD Signal**: No clear direction or low confidence

### Signal Components

Each signal includes:
- **Entry Price**: Suggested entry point
- **Stop Loss**: Risk management level
- **Take Profit**: Target profit level
- **Confidence**: ML model confidence score (0-100%)
- **Reasoning**: Human-readable explanation

## Configuration

### config.yaml Structure

```yaml
database:
  type: "sqlite"  # or "postgresql"
  sqlite_path: "data/trading_data.db"

api:
  deriv:
    app_id: "your_app_id"
    websocket_url: "wss://ws.binaryws.com/websockets/v3"

analysis:
  timeframe: "1m"  # 1m, 5m, 15m, 1H, 4H, 1D
  lookback_periods: 1000
  support_resistance_levels: 5

ml:
  model_type: "random_forest"  # or "gradient_boosting"
  features_window: 50

alerts:
  min_confidence_score: 0.7
```

## Trading Concepts Explained

### Price Action
- **Support/Resistance**: Key price levels where buying/selling pressure is strong
- **Trend**: Overall market direction (Bullish/Bearish/Neutral)
- **Patterns**: Recurring chart formations that may indicate future movements

### Smart Money Concepts
- **Order Blocks**: Zones where institutions placed large orders
- **Liquidity Zones**: Areas where stop losses are likely clustered
- **Volume Profile**: Distribution of trading volume at different price levels

### ICT Concepts
- **Market Structure**: Overall price movement pattern and breaks
- **Fair Value Gaps**: Price inefficiencies that tend to be filled
- **Mitigation Zones**: Areas where price is likely to return

## Backtesting

The tool includes a comprehensive backtesting module that:
- Simulates trading based on generated signals
- Calculates win rate, profit factor, Sharpe ratio
- Shows maximum drawdown
- Provides detailed trade-by-trade analysis

View backtest results in the "Backtest" tab after analysis.

## Troubleshooting

### API Connection Issues
- Verify your Deriv `app_id` in `config.yaml`
- Check internet connection
- The tool will use sample data if API is unavailable (for testing)

### Database Errors
- Ensure write permissions in the `data/` directory
- For PostgreSQL, verify connection credentials

### ML Model Training Fails
- Ensure sufficient historical data (at least 100+ data points)
- The tool will use default predictions if training fails

### GUI Not Showing
- Verify PyQt6 is installed: `pip install PyQt6`
- Check for error messages in console

## Performance Tips

1. **Database Optimization**: Use PostgreSQL for large datasets
2. **ML Training**: Models train automatically on first analysis
3. **Data Updates**: Tool fetches fresh data when needed
4. **Memory Usage**: Close and reopen for very long sessions

## Limitations

- Requires internet connection for API data (with fallback to sample data)
- ML predictions are based on historical patterns, not guarantees
- Trading involves risk; use signals as one tool in your strategy
- Past performance does not guarantee future results

## Contributing

This is a comprehensive trading analysis tool. Contributions are welcome for:
- Additional indicators
- New ML models
- UI improvements
- Documentation enhancements

## License

This software is provided for educational and research purposes. Use at your own risk. Trading involves substantial risk of loss.

## Support

For issues or questions:
1. Check the logs in `trading_tool.log`
2. Review configuration in `config.yaml`
3. Ensure all dependencies are installed

## Disclaimer

**This software is for educational purposes only. Trading involves substantial risk of loss. The predictions and signals generated by this tool are not financial advice. Always do your own research and consider consulting with a financial advisor before making trading decisions. Past performance does not guarantee future results.**

## Acknowledgments

- Deriv API for market data
- ICT (Inner Circle Trader) methodologies
- Smart Money Concepts principles
- Open-source ML libraries (scikit-learn)

---

**Version**: 1.0.0  
**Last Updated**: 2024

