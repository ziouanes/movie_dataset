# Movie Dataset

A CSV dataset of 4,803 movies with their budget, revenue, genres, cast, crew, ratings and other metadata. It is suitable for exploratory data analysis, visualization and building movie recommendation systems (for example, content-based filtering on genres, keywords, cast and director).

## Content

- **File**: `movie_dataset.csv` (about 23 MB)
- **Rows**: 4,803 movies, one row per movie
- **Columns**: 24
- **Release dates**: from 1916 to 2017
- **Original languages**: 37 different language codes
- **Status**: almost all movies are `Released` (a handful are `Rumored` or `Post Production`)

## Columns

| Column | Description |
|---|---|
| `index` | Row index (0-based) |
| `budget` | Production budget (0 when unknown) |
| `genres` | Genres as a space-separated string (e.g. `Action Adventure Fantasy Science Fiction`) |
| `homepage` | Official website URL (often empty) |
| `id` | Movie identifier |
| `keywords` | Plot keywords as a space-separated string |
| `original_language` | ISO 639-1 code of the original language (e.g. `en`) |
| `original_title` | Title in the original language |
| `overview` | Short plot summary |
| `popularity` | Popularity score |
| `production_companies` | JSON list of production companies (`name`, `id`) |
| `production_countries` | JSON list of production countries (`iso_3166_1`, `name`) |
| `release_date` | Release date (`YYYY-MM-DD`) |
| `revenue` | Box-office revenue (0 when unknown) |
| `runtime` | Running time in minutes |
| `spoken_languages` | JSON list of spoken languages (`iso_639_1`, `name`) |
| `status` | Release status (`Released`, `Rumored`, `Post Production`) |
| `tagline` | Marketing tagline |
| `title` | Title |
| `vote_average` | Average user rating (0 to 10) |
| `vote_count` | Number of votes |
| `cast` | Main cast members as a space-separated string of names |
| `crew` | List of crew members with `name`, `gender`, `department`, `job`, `credit_id` and `id` |
| `director` | Director's name |

## Data Quality Notes

- `homepage` is empty for about 3,100 movies and `tagline` for about 840.
- `keywords` is empty for about 410 movies; `genres`, `cast` and `director` are missing for a few dozen.
- About 1,000 movies have a `budget` of 0 and about 1,400 a `revenue` of 0; treat these as missing values before computing financial statistics.
- `production_companies`, `production_countries` and `spoken_languages` are JSON strings, while `crew` uses Python-style quoting; parse them before use (for example with `json.loads` and `ast.literal_eval`).
- `genres`, `keywords` and `cast` are flattened into space-separated text, so multi-word values (such as `Science Fiction`) are not delimited.

## Getting Started

Load the dataset with pandas:

```python
import pandas as pd

df = pd.read_csv("movie_dataset.csv")
print(df.shape)          # (4803, 24)
print(df.columns.tolist())
```

Example: combine text features for a content-based recommender:

```python
features = ["keywords", "cast", "genres", "director"]
df[features] = df[features].fillna("")
df["combined_features"] = df[features].agg(" ".join, axis=1)
```
