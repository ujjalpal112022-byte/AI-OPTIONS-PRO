# AI OPTIONS PRO — ICT + SMC Paper Trading APK

## Build APK with GitHub Actions
1. Create a GitHub repository and upload the **contents** of this folder (including hidden `.github` folder).
2. Open Actions → “Build AI OPTIONS PRO APK” → Run workflow.
3. Download artifact `AI-OPTIONS-PRO-debug-apk`; extract `app-debug.apk` and install it on Android.

## Local build
Requires Android SDK + JDK 17 + Gradle 8.9+.
Run: `gradle assembleDebug`
APK: `app/build/outputs/apk/debug/app-debug.apk`

## What this prototype does
- Android WebView wrapper with offline HTML/JS interface.
- ₹10,000 virtual balance; simulated CE/PE paper positions; manual close; trade history.
- 15m bias + 5m setup display; OB/FVG/BOS/CHOCH/liquidity sweep tags; chart with entry/SL/TP lines.
- Auto-entry in the simulator; ₹100 planned risk, max two losses/day and ₹200 daily loss lock.

## Important limitations
- Demo/synthetic candles only. No live NSE feed, no option-chain/Greeks, no Dhan API, and no real orders.
- The rule engine is an educational approximation of ICT/SMC, not a canonical or proven profitable system. The prototype uses underlying-index price levels as a simplified paper P&L reference, **not actual option premium pricing**.
- The current code is a functional UI/logic prototype; validate and improve the signal definitions with historical data and paper-forward testing before relying on it.
- 100% rule-based execution does not mean 100% win rate or guaranteed profit.
