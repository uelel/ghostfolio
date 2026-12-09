# CLAUDE.md

## Reference

See [README.md](../README.md) for the upstream Ghostfolio project overview, including the technology stack (NestJS + Angular + PostgreSQL + Prisma + Redis), self-hosting instructions, supported environment variables, and the public API reference.

For local development environment setup, refer to [DEVELOPMENT.md](../DEVELOPMENT.md).

## FORK

This app allows maintenance of a dividend portfolio:

- Add company tickers to the portfolio, including information such as purchase date, price, share quantity, sector, etc.
- Companies that are not part of the portfolio can also be added — same entity, but without a realized purchase.
- For each company, manage data such as prices, dividends, fundamental data (historical EPS, DPS), valuation (PE ratio, chart screenshot), financial data from each annual report, business description and investment thesis, competitive advantages, and risks.
- Configure a cron job to download up-to-date data for each company (prices, dividends, financial data).
- Filter the portfolio by any data (sector, dates, valuation, dividends, etc.).
- Portfolio overview — value evolution over time, dividend evolution over time, sector breakdown, etc.

## Notes

- [Universal findings for new features](https://claude.ai/code/artifact/875c00cc-8d8a-466d-be2b-ceda2832d057) — codebase gotchas learned while adding fork features

## TODO

- Research tab: autosave when clicking outside text fields
- Valuation tab: show valuations from oldest (top) to latest (bottom)
- Financials tab: add additional fields for banks - deposits, other?
- Research tab: highlight the bullet textarea border with the same color as other components
- Research tab: allow selecting all bullet points on multiple lines at once
- Research tab: wrapped bullet points show only the first line by default, other lines are displayed only by clicking the row and moving the cursor to the line. display all point lines by default
