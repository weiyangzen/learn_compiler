# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.h`
- Purpose: RTL8192DU TX-path constants, a few descriptor bit setters, and TRX function declarations.
- Important symbols/config: queue-select bitmasks (`TX_SELE_*`), page-allocation constants for normal/WMM/dual-MAC layouts, and inline setters for `bmc`, `agg_break`, and descriptor checksum fields.
- Dependencies: uses kernel bit helpers and `__le32`.
- Integration role: small local companion to `trx.c`; keeps RTL8192DU-specific TX descriptor quirks near the TX implementation.
- Risks: only a tiny subset of descriptor fields are defined locally, so most TX format knowledge is dispersed across common headers and this file.
- Study notes: the page-count constants are configuration data for higher-level TX queue setup; the inline setters show which descriptor fields this driver customizes locally.
