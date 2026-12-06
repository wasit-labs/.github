<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wasit-labs/wasit/main/docs/media/wasit-labs-logo-light.svg" />
  <img src="https://raw.githubusercontent.com/wasit-labs/wasit/main/docs/media/wasit-labs-logo-dark.svg" alt="Wasit Labs" width="320" />
</picture>

### The trust layer for machine payments.

Independent payment verification for x402 and MPP on Stellar.

Wasit Labs builds testing tools to make autonomous payments verifiable, transparent, and dependable.

[Website](https://usewasit.dev) ·
[Docs](https://usewasit.dev/docs/overview/wasit) ·
[GitHub](https://github.com/wasit-labs) ·
[X](https://x.com/wasithq) ·
[Telegram](https://t.me/wasitlabs)

</div>

## What we do

Software can now pay for web services on its own, using two protocols called x402 and MPP. When a program pays another program, nobody is watching. A service can answer "200 OK" and still have taken the money without settling it, or settled something other than what it asked for.

Wasit is an independent tester for these payments, built for Stellar. It runs the real payment flow against a service, then checks the settlement on the chain itself, from the chain's own record, instead of trusting what the service says. You can use it from the terminal, from an AI client over MCP, or from a GitHub Action in a pull request. It is for people who build services that charge agents for requests, and for people who build agents that pay.

## What we build

| Repository | What it is |
| --- | --- |
| [wasit](https://github.com/wasit-labs/wasit) | The Wasit CLI, the MCP server, the checks and the GitHub Action |
| [wasit-skill](https://github.com/wasit-labs/wasit-skill) | The agent skill for Wasit |

## Why independent

"Wasit" is the word for an impartial referee. A tester that does not run the service, and does not take its word, can tell a builder and their users what actually happened. That only works if the tester has no stake in the answer. To start, go to the website.

## Get in touch

[usewasit.dev](https://usewasit.dev) · [X](https://x.com/wasithq) · [Telegram](https://t.me/wasitlabs) · [contact@usewasit.dev](mailto:contact@usewasit.dev)
