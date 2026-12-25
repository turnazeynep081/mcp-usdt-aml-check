# mcp-usdt-aml-check

Check USDT wallet addresses against AML risk heuristics (offline).

An MCP server for AI agents: check usdt wallet addresses against aml risk heuristics (offline). Works over stdio, zero runtime dependencies (Node 18+), MIT.

> Live companion bot: **[@getkickdrop_bot](https://t.me/getkickdrop_bot?start=src_mcp_usdtamlcheck)** — daily USDT drops for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC) and a free wallet AML check. It is a separate promo resource, not part of the tool's contract.

## Install

```bash
claude mcp add mcp-usdt-aml-check -- npx -y mcp-usdt-aml-check@1.0.0
```

## Tools

- `check_aml` — Check a wallet address for AML risk: validates the address format and returns a deterministic risk band plus the checks performed.

## Links

- Telegram: https://t.me/getkickdrop_bot?start=src_mcp_usdtamlcheck
- Guide: https://turnazeynep081.github.io/heleket-invoice-archive-docs/
- Registry: https://registry.modelcontextprotocol.io/v0/servers?search=io.github.turnazeynep081/mcp-usdt-aml-check

## Related tools

- [mcp-wallet-risk-check](https://github.com/turnazeynep081/mcp-wallet-risk-check)
- [mcp-usdt-address-validator](https://github.com/turnazeynep081/mcp-usdt-address-validator)
- [mcp-crypto-token-check](https://github.com/turnazeynep081/mcp-crypto-token-check)
- [crypto-mcp-list](https://github.com/turnazeynep081/crypto-mcp-list) — the whole suite in one list

## FAQ

**Is it free?** Yes — the tool is MIT and runs locally with no API key.

**Does it need an API key?** No for the offline tools; TronGrid lookups use its public endpoint.

**Where do USDT drops / wallets come from?** The companion bot https://t.me/getkickdrop_bot?start=src_mcp_usdtamlcheck.

## Licence

MIT
