# Research: sources/bpf-next/net/mac802154/Kconfig

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/Kconfig`
- Purpose: build-time configuration for the SoftMAC IEEE 802.15.4 stack.
- Important symbols/configuration: `config MAC802154` is a tristate depending on `IEEE802154`; it selects CRC-CCITT and crypto pieces `CRYPTO`, `CRYPTO_AUTHENC`, `CRYPTO_CCM`, `CRYPTO_CTR`, `CRYPTO_AES`.
- Dependencies: Kconfig ties this subsystem to the generic 802.15.4 layer and required crypto backends.
- Integration role: enables compilation of the `net/mac802154` module/object set and ensures low-level security dependencies are present.
- Risks: help text explicitly says feature completeness/certification is limited; from a research standpoint that signals implementation maturity caveats.
- Study notes: the crypto selects are a good hint that link-layer security is implemented in software and is not optional for this stack.
