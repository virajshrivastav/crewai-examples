# Examples for crewAI

## Introduction
crewAI is designed to facilitate the collaboration of role-playing AI agents.
This is a collection of examples of different ways to use the crewAI framework to automate the processes.

## Prerequisites

Before running any of the examples, ensure you have the following installed:

- **Python 3.10+**: Required for running the scripts
- **Poetry**: Python dependency management tool
  ```bash
  pip install poetry
  ```

## General Setup

Each example follows a similar setup pattern:

1. **Navigate to the example directory**:
   ```bash
   cd <example_name>
   ```

2. **Install dependencies**:
   ```bash
   poetry install --no-root
   ```

3. **Configure environment variables**:
   - Copy the `.env.example` file to `.env`
   - Fill in the required API keys and configuration values

4. **Run the script**:
   ```bash
   poetry run python main.py
   ```
   or
   ```bash
   python main.py
   ```

## API Keys & Services

Different examples require different API keys. Here are the common services used:

- **OpenAI API**: Required for GPT-4/GPT-3.5 models
  - Get your key at: https://platform.openai.com/api-keys
  - Set in `.env` as: `OPENAI_API_KEY=your_key_here`

- **Serper API**: For internet search capabilities
  - Get your key at: https://serper.dev/
  - Set in `.env` as: `SERPER_API_KEY=your_key_here`

- **Browserless API**: For web scraping functionality
  - Get your key at: https://www.browserless.io/
  - Set in `.env` as: `BROWSERLESS_API_KEY=your_key_here`

- **SEC API**: For stock analysis (SEC filings)
  - Get your key at: https://sec-api.io
  - Set in `.env` as: `SEC_API_KEY=your_key_here`

## Examples

### [Trip Planner](./trip_planner)
Automates trip planning by comparing different city options and creating a full itinerary based on your preferences.

**Required APIs**: OpenAI, Serper, Browserless

**Usage**: Run the script and provide your trip preferences when prompted.

### [Stock Analysis](./stock_analysis)
Provides comprehensive stock analysis and investment recommendations using financial data and market trends.

**Required APIs**: OpenAI, Serper, Browserless, SEC API

**Usage**: Run the script and input the stock ticker you want to analyze.

### [Landing Page Generator](./landing_page_generator)
Creates complete landing pages from a single idea by selecting templates and customizing them.

**Required APIs**: OpenAI, Serper, Browserless

**Additional Requirements**: Tailwind UI templates (see project README for details)

**Usage**: Run the script and describe your landing page idea.

### [Create Instagram Post](./instagram_post)
Automates the creation of Instagram posts with content generation.

**Required APIs**: Varies (check project README)

**Usage**: Run the script and provide your post idea.

## Using Local Models with Ollama

All examples support local models through Ollama as an alternative to OpenAI:

1. **Install Ollama**: Download from https://ollama.ai
2. **Download a model**:
   ```bash
   ollama pull openhermes
   ```
3. **Configure the example**: Update the `.env` file to use Ollama instead of OpenAI
4. **Modify the code**: See individual project READMEs for specific integration instructions

## Cost Considerations

**Important**: Examples using GPT-4 will incur costs on your OpenAI account. Typical costs range from $2-9 USD per full run, depending on the complexity. Execution time can range from 10-45 minutes.

To reduce costs:
- Use GPT-3.5 instead of GPT-4 (see individual project READMEs)
- Use local models with Ollama (free)
- Monitor your API usage on the OpenAI dashboard

## Troubleshooting

- **Poetry not found**: Install with `pip install poetry`
- **API key errors**: Verify your `.env` file has all required keys
- **Module not found**: Run `poetry install --no-root` in the project directory
- **Rate limiting**: Add delays or upgrade your API plan

## License
This project is released under the MIT License.