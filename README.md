# Tokedy Python SDK

Use [Tokedy™](https://tokedy.ai) for private LLM inference from Python or the command line. The SDK wraps the official [OpenAI Python library](https://pypi.org/project/openai/), sets the Tokedy API endpoint and reads your `TOKEDY_API_KEY`.

## Install

Install the SDK with Python 3.9 or newer.

```bash
python -m pip install tokedy
```

[Request access for your company](https://tokedy.ai/#request), then [create an API key](https://tokedy.ai/app/keys) once approved. Save the key securely when it's shown.

If you haven't already set `TOKEDY_API_KEY`, run these commands in Bash or zsh. The prompt hides your key as you type and sets it for the current terminal session.

```bash
printf 'Tokedy API key: '
read -r -s TOKEDY_API_KEY
echo
export TOKEDY_API_KEY
```

## Quickstart

This example sends a request to Amazon Ergo. To try another model, use an ID from [the table below](#choose-a-model). Inference uses your trial credits or prepaid balance.

```python
from tokedy import Tokedy

client = Tokedy()  # reads TOKEDY_API_KEY
resp = client.chat.completions.create(
    model="amazon-ergo-1.0",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

## Choose a model

All Tokedy accounts currently share the same model catalog. Use the same model ID for Python's `model` argument and the CLI's `--model` option.

| Model and pricing guide | Model ID | Input |
| --- | --- | --- |
| [Amazon Ergo](https://tokedy.ai/models/amazon-ergo) | `amazon-ergo-1.0` | Text |
| [DeepSeek V4.1 Flash](https://tokedy.ai/models/deepseek-v4-1-flash) | `deepseek-v4.1-flash` | Text and images |
| [GLM-5.3-Flash](https://tokedy.ai/models/glm-5-3-flash) | `glm-5.3-flash` | Text and images |

[Compare current token prices](https://tokedy.ai/#pricing). To list the models Tokedy currently serves, run the following code. It uses your API key to authenticate without sending an inference prompt.

```python
from tokedy import Tokedy

client = Tokedy()
for model in client.models.list().data:
    print(model.id)
```

See the [API quickstart](https://tokedy.ai/docs) for request parameters and the [Python SDK guide](https://tokedy.ai/developers) for setup help.

## Streaming

Pass `stream=True` to get the answer as it is written.

```python
from tokedy import Tokedy

client = Tokedy()
stream = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Write a haiku about tea."}],
    stream=True,
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
print()
```

## Async

`AsyncTokedy` has the same interface, with `await`.

```python
import asyncio

from tokedy import AsyncTokedy


async def main():
    client = AsyncTokedy()
    resp = await client.chat.completions.create(
        model="glm-5.3-flash",
        messages=[{"role": "user", "content": "Hello"}],
    )
    print(resp.choices[0].message.content)


asyncio.run(main())
```

Streaming works the same way: pass `stream=True` and iterate with `async for`.

## CLI

Installing the package adds a `tokedy` command.

```bash
# One prompt; the answer streams to stdout
tokedy chat "Say hello" --model amazon-ergo-1.0

# Interactive chat; type exit or press Ctrl+C to quit
tokedy chat --model deepseek-v4.1-flash

tokedy --version
```

`--model` falls back to the `TOKEDY_MODEL` environment variable. The CLI prints a one-line banner to stderr, so piping stdout (`tokedy chat "..." > answer.txt`) captures only the answer.

## Configuration

| Environment variable | Used for | Default |
|---|---|---|
| `TOKEDY_API_KEY` | Your API key (`api_key=`) | none, required |
| `TOKEDY_BASE_URL` | API base URL (`base_url=`) | `https://api.tokedy.ai/v1` |
| `TOKEDY_MODEL` | Default model for the `tokedy` CLI | none |

Arguments passed to `Tokedy(...)` win over environment variables. Every other argument (`timeout`, `max_retries`, `default_headers`, `http_client`, …) is passed to the OpenAI client unchanged.

## Support

- Questions: support@tokedy.ai
- Bugs and feature requests: [GitHub issues](https://github.com/tokedy/tokedy-sdk-python/issues)
- Security reports: security@tokedy.ai (see [SECURITY.md](https://github.com/tokedy/tokedy-sdk-python/blob/main/SECURITY.md))

The library sends no telemetry and never logs or prints your API key.

---

TOKEDY™ is a trademark of Tokedy, Inc.
