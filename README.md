# Sector Value Screener

A small command-line tool that pulls the top companies in a market sector from Yahoo Finance, scores them on a few simple value metrics, and saves the results to an Excel file.

## What it does
For each company in the chosen sector it collects:
- **P/E** (trailing price-to-earnings)
- **P/B** (price-to-book)
- **Profit margin** (net income / revenue)
- **Growing**: whether net income rose compared with the year before

It then ranks the companies by P/E and P/B and writes three sheets:
| Sheet | Contents |
|---|---|
| `by p-b` | All companies, cheapest P/B first |
| `by p-e` | All companies, cheapest P/E first |
| `combined top 50` | Companies ranked in the top 50 on both |

## Requirements
- Python 3.9+
- `pip install pandas yfinance openpyxl`

## Usage
    python screener.py

1. Enter the **full** path to the folder for the Excel files.
2. Pick a sector by number or name (AZERTY number keys work too).
3. Confirm. The file is saved as `<sector>-financialdata.xlsx`.
4. Leave the prompt empty to quit.

If the folder can't be written to, the file is saved as `financialdata.xlsx` in the current folder.

## Sectors
basic-materials, communication-services, consumer-cyclical, consumer-defensive, energy, financial-services, healthcare, industrials, real-estate, technology, utilities

## Notes
- Data comes from Yahoo Finance via `yfinance` and can be missing or delayed.
- If the sector lookup fails, a fixed list of large US companies is used instead.
- This is for learning only, not financial advice.
