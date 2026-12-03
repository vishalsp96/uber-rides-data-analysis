# Uber Rides Data Analysis using Python

Exploratory data analysis (EDA) of Uber ride records using Python, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

## Project overview

This project explores ride patterns and trip characteristics in the Uber dataset. The notebook includes:

- Loading and inspecting the dataset
- Handling missing values and duplicate records
- Converting trip start/end columns to datetime
- Creating date, hour and day/night features
- Exploring categorical variables such as `CATEGORY` and `PURPOSE`
- One-hot encoding selected categorical columns
- Correlation analysis on numeric columns
- Monthly and weekday ride analysis
- Miles distribution and boxplot-based outlier exploration

> This repository contains the notebook, not the source dataset. The notebook expects a file named `UberDataset.csv`. Obtain the dataset from a source you are permitted to use and place it in the `data/` directory. Do not commit private or licensed data unless you have permission.

## Repository structure

```text
uber-rides-data-analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── Uber_Rides_Data_Analysis_using_Python.ipynb
├── outputs/
│   └── .gitkeep
├── .dockerignore
├── .gitignore
├── compose.yaml
├── Dockerfile
├── LICENSE
├── README.md
└── requirements.txt
```

## Dataset setup

1. Place your dataset at `data/UberDataset.csv`.
2. The notebook currently loads `UberDataset.csv` from its working directory.
3. When running the notebook from `notebooks/`, either copy the CSV into `notebooks/` or update its loading cell to:

```python
dataset = pd.read_csv("../data/UberDataset.csv")
```

For Docker, the recommended approach is to keep the dataset in `data/` and use the same `../data/UberDataset.csv` path from the notebook.

## Run locally

Requires Python 3.10.

```bash
git clone https://github.com/<your-username>/uber-rides-data-analysis.git
cd uber-rides-data-analysis

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/Uber_Rides_Data_Analysis_using_Python.ipynb`.

## Run with Docker

Install Docker Desktop (Windows/macOS) or Docker Engine + Compose (Linux).

Build and start JupyterLab:

```bash
docker compose up --build
```

Open the URL printed in the terminal, normally:

```text
http://localhost:8888
```

Stop the container:

```bash
docker compose down
```

Build and run without Compose:

```bash
docker build -t uber-rides-eda .
docker run --rm -p 8888:8888 -v "${PWD}:/app" uber-rides-eda
```

On Windows PowerShell, `${PWD}` is supported by current Docker Desktop versions. If needed, use an absolute path for the project folder.

## Important notebook compatibility notes

The notebook was retained as uploaded. Its code uses older Seaborn and Scikit-learn API patterns (for example, `sns.distplot()` and `OneHotEncoder(sparse=False)`). The pinned dependencies in `requirements.txt` are selected to support those calls.

The notebook also uses positional Seaborn plotting arguments that are supported by the pinned Seaborn version. If you upgrade dependencies, update the affected notebook cells to the newer APIs.

The current feature engineering defines bins `[0, 10, 15, 19, 24]`; note that pandas `cut` uses right-closed intervals by default, so hour `0` is not assigned a day/night category with these defaults. Review the bin boundaries if you want midnight included.

## Technologies

- Python 3.10
- JupyterLab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Docker

## Future improvements

- Add a reproducible data-cleaning pipeline
- Add trip duration and distance summaries
- Compare ride purpose and category across time periods
- Add business-focused findings and recommendations
- Export plots and summary tables into `outputs/`
- Add automated tests for reusable data-processing functions

## License

This project is provided under the MIT License. Check dataset licensing separately; the repository license does not grant rights to third-party data.
