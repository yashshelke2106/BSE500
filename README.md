# BSE 500 market snapshot, 28 November 2025

> **Known problem: this covers 50 companies, not 500.** The scraper asked for ten pages, but the website sent back the first page every time. `Data.csv` has 500 rows because the same 50 companies appear ten times. They are also the biggest risers of that day, up between 1.4% and 5.0%, so they don't represent the index.
>
> Every count and percentage in the notebook and the slides describes those companies only. That includes the "61% risky" figure, which is 30 of 49 companies with a price-to-earnings ratio of 35 or more.

An exercise in web scraping, cleaning and exploring stock data with Python.

## Files

| File | What it is |
|---|---|
| `Code_of_Scraping.ipynb` | Collects price, market value, yearly high and low, and six financial ratios from moneyworks4me.com with `requests` and BeautifulSoup |
| `Data.csv` | The raw result |
| `Cleaning&EDA.ipynb` | Cleans the text into numbers, then charts valuation, return on equity, growth and distance from the yearly high |
| `Final_df.csv` | 49 companies after cleaning |
| `Presentation_BSE500.pdf` | Slides |

## To fix it

1. Load pages 2 to 10 another way. The site ignores `?page=` in the address.
2. Stop the scraper if a page repeats a company that is already in the list.
3. Run the notebook again and replace the slides.

Not investment advice.
