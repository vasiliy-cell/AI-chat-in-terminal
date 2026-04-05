# AI Terminal Chat (DeepSeek TUI)

A minimal TUI agent for interacting with the DeepSeek API directly from the terminal. Built with Textual and asyncio.

## requirements

Install dependencies:

textual
aiohttp

Example:

pip install textual aiohttp

## API Key

Get your API key from DeepSeek.
1. Go to: https://platform.deepseek.com/api_keys
2. Create an **API Key** (paid service, but affordable)
3. Create a file in the project root named: api_key.txt
4. Put your key inside the file.
    Important:
    only the key
    no extra characters

The file name api_key.txt must not be changed!

## Run

From the project root:

python3 ./utils/main.py

-----

![alt text](<pictures for readme/Screenshot from 2026-04-05 11-40-37.png>)

----

![alt text](<pictures for readme/Screenshot from 2026-04-05 11-40-48.png>)