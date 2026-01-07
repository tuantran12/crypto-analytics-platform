# Crypto Analytics Platform

Professional cryptocurrency data analytics platform with real-time market monitoring and professional data analysis.

## Features

- Real-time market overview (Open Interest, Liquidations, RSI, Fear & Greed Index)
- - Trading pairs market data with 4-hour analysis
  - - Bitcoin ETF inflow tracking
    - - Long/Short ratio analysis
      - - Funding rates monitoring
        - - Altcoin season detection
          - - Responsive mobile design
           
            - ## Tech Stack
           
            - - Next.js 14+
              - - React 18+
                - - TypeScript
                  - - Tailwind CSS
                    - - TradingView Lightweight Charts
                      - - Free Crypto APIs (CoinGecko, Binance, Bybit, OKX, Gate.io)
                       
                        - ## Environment Variables
                       
                        - ```env
                          NEXT_PUBLIC_COINGECKO_API_URL=https://api.coingecko.com/api/v3
                          NEXT_PUBLIC_BINANCE_API_URL=https://api.binance.com/api/v3
                          NEXT_PUBLIC_ALTERNATIVE_API_URL=https://api.alternative.me
                          NEXT_PUBLIC_BYBIT_API_URL=https://api.bybit.com
                          NEXT_PUBLIC_OKX_API_URL=https://www.okx.com/api/v5
                          NEXT_PUBLIC_GATE_API_URL=https://api.gateio.ws/api/v4
                          NEXT_PUBLIC_CACHE_DURATION=300000
                          NEXT_PUBLIC_UPDATE_INTERVAL=30000
                          ```

                          ## Development

                          ```bash
                          npm install
                          npm run dev
                          ```

                          ## Deployment

                          Deployed on Vercel at https://senkai.xyz

                          ## License

                          MIT
