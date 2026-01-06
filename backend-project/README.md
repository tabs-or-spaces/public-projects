# Backend Project - Harborstone Ledger

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip or conda

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd backend-project
   ```

2. **Create a virtual environment**
   ```bash
   # On Windows
   python -m venv venv
   venv\Scripts\activate
   
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   # Copy the example file
   cp .env.example .env
   
   # Edit .env with your local settings
   # (Never commit .env to version control)
   ```

5. **Run the application**
   ```bash
   uvicorn main:app --reload
   ```

## Project Structure

```
backend-project/
├── harborstone-ledger/    # Main project package
│   ├── data/             # Data files
│   ├── docs/             # Documentation
│   ├── src/              # Source code
│   └── tests/            # Test files
├── requirements.txt      # Python dependencies
├── .env.example         # Environment variables template
└── README.md           # This file
```

## Environment Variables

See `.env.example` for all required environment variables. Copy it to `.env` and fill in your local values.

## Testing

```bash
pytest tests/
```

## Contributing

1. Create a virtual environment (see setup above)
2. Make your changes
3. Run tests to ensure everything works
4. Submit a pull request
# public-projects
