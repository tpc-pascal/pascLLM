# pascLLM

Free LLM APIs I actually use — one table to copy base URL and key from.

## Start in 30 seconds

1. Pick a provider below and open its **Get key** link. Most need only an email.
2. Set the two values it gives you:

```bash
export BASE_URL="https://api.groq.com/openai/v1"   # from the table
export API_KEY="gsk_..."                           # from Get key
```

3. Check the key is alive:

```bash
curl -s "$BASE_URL/models" -H "Authorization: Bearer $API_KEY" | head -c 300
```

Any tool that takes `baseURL` + `apiKey` works — only the base URL and key change.

## Setup & services in use

<!-- table:setup -->

| Component | Role | Config / Path | Port |
| --- | --- | --- | --- |

## BYOK (Bring Your Own Key)

<!-- table:byok -->

| Provider | Base URL | Free tier | Get key |
| --- | --- | --- | --- |
| UnoRouter | https://api.unorouter.com/v1 | Free, 1 RPM per model | [→](https://unorouter.com/register?aff=yosU) |
| NovitaAI | https://api.novita.ai/openai/v1 | Free, credit-based 60 RPM | [→](https://novita.ai/?ref=zgvjodl&utm_source=affiliate) |
| CentAI | https://api.cent-ai.dev/v1 | Free, $0 model no daily cap | [→](https://cent-ai.dev/r/2J35XQ) |
| GonkaBroker | https://proxy.gonkabroker.com/v1 | Free, 1M/month ~6 RPM | [→](https://gonkabroker.com/?ref=95VCQSUJ) |
| Plugsky | https://plugsky.com/v1 | Free, 500 req/day | [→](https://plugsky.com/?ref=PLEED6D75C) |
| Free.ai | https://api.free.ai | Free, 30K tokens/day | [→](https://free.ai/?ref=mxyXf59AY6I) |
| BlazeAPI | https://api.blazeapi.org/paid/v1 | Free, 200K tokens/day | [→](https://blazeapi.org/signup?ref=LJQHGRYA) |
| BeatAPI | https://api.beatapi.io/v1 | Free, 1 req/min | [→](https://beatapi.io/sign-up?aff=9c5L) |
| BazaarLink | https://bazaarlink.ai/api/v1 | Free, 10 RPM 50/day | [→](https://bazaarlink.ai/r/IU6VUcC-u4YxlzWL) |
| B.AI | https://api.b.ai/v1 | Free, 1M tokens promo | [→](https://chat.b.ai/chat?invite_code=47GVHF) |
| Api.Airforce | https://api.airforce/v1 | Free, 1 RPM 1K/day | [→](https://api.airforce/signup?ref=fPP4J9oJjnjJJyBM) |
| Agnes AI | https://apihub.agnes-ai.com/v1 | Free, free models ~20-30 RPM | [→](https://app.agnes-ai.com/referral/BPIX9M) |

## Sources

<!-- table:source -->

| Source | Use for | Link |
| --- | --- | --- |
| free-llm-api-hub | Dataset providers.json: card_required, free_limits | https://github.com/pacocartones/free-llm-api-hub |
| awesome-free-llm-apis | OpenAI-compatible base URLs and free models | https://github.com/mnfst/awesome-free-llm-apis |
| awesome-freellm-apis | Base URLs and free tier per provider | https://github.com/open-free-llm-api/awesome-freellm-apis |
| DEVKIT AI (YouTube) | Free LLM API walkthroughs and setup | https://www.youtube.com/@DEVKIT-AI |
