# AlgoChains LSTM Trading Signals

Automated LSTM signals for quantitative trading strategies.

## 📊 Current Signal

See `latest_signal.json` for the most recent signal.

## 🔄 Updates

Signals are updated daily at 8:00 AM ET via automated LSTM training.

## 📈 Signal Format

```json
{
  "regime": "bull|bear|neutral",
  "regime_conf": 0.0-1.0,
  "as_of": "YYYY-MM-DD HH:MM:SS",
  "model_accuracy": 0.0-1.0,
  "hints": {
    "momentum": "strong|weak|neutral",
    "volatility": "high|low|moderate"
  }
}
```

## 🤖 Usage

Fetch the signal in your trading bot:

```python
url = "https://raw.githubusercontent.com/YOUR_USERNAME/algochains-signals/main/latest_signal.json"
response = requests.get(url)
signal = response.json()
```

## 📜 History

Historical signals are archived in the `history/` folder.

## ⚡ Powered By

- Polygon.io (1-min bars)
- Unusual Whales (options flow)
- TensorFlow/Keras LSTM
- RTX 5080 GPU training

---

**Last Updated:** Auto-generated daily
