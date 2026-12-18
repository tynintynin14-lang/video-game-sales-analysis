# Video Game Sales Analysis

[Dataset Link](https://www.kaggle.com/datasets/gregorut/videogamesales) | [Live Demo / Repo](https://github.com/tynintynin14-lang/video-game-sales-analysis)

## Table of Contents
- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Analytical Questions](#analytical-questions)
- [Screenshots of Visualizations/Results](#screenshots-of-visualizationsresults)
- [Technologies](#technologies)
- [Setup](#setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding
The video game industry generates billions in revenue across different regions, platforms, and genres. This project analyzes historical video game sales to identify which genres and platforms perform best globally and regionally, helping publishers make data-backed decisions on where to focus future releases.

## Data Understanding
- **Dataset:** Video Game Sales (`vgsales.csv`) from Kaggle
- **Scope:** Historical sales data for video games with sales greater than 100,000 copies (in millions) across North America, Europe, Japan, and other regions.

### Data Dictionary (5 Key Columns)
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Name` | String (Object) | The title of the video game. |
| `Platform` | String (Object) | The console or platform the game was released on (e.g., PS4, Wii, PC). |
| `Year` | Integer / Float | The year the game was released. |
| `Genre` | String (Object) | The category/genre of the game (e.g., Action, Sports, RPG). |
| `Global_Sales` | Float | Total worldwide sales (in millions of units). |

## Analytical Questions
1. Which **top 5 video game genres** generated the highest total `Global_Sales` between 2000 and 2015?
2. How does the average `Global_Sales` per game compare across the **top 5 platforms** (measured by number of releases)?
3. What percentage of total `Global_Sales` comes from **North America (`NA_Sales`) vs. Japan (`JP_Sales`)** for the Action and Role-Playing genres?

## Screenshots of Visualizations/Results
*(Add charts here once analysis is complete)*
- **Chart 1:** Total Global Sales by Genre (Bar Chart)
- **Chart 2:** Average Sales per Game by Platform (Bar Chart)
- **Chart 3:** Regional Sales Share by Genre (Stacked Bar Chart)

## Technologies
- **Python** (or Excel / SQL, update to match your tools)
- **Pandas & NumPy** (data cleaning & aggregation)
- **Matplotlib / Seaborn** (visualizations)
- **Jupyter Notebook** & **GitHub**

## Setup
1. Clone this repository:
   ```bash
   git clone [https://github.com/tynintynin14-lang/video-game-sales-analysis.git](https://github.com/tynintynin14-lang/video-game-sales-analysis.git)
