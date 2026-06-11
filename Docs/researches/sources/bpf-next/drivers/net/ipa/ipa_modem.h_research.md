# Research: sources/bpf-next/drivers/net/ipa/ipa_modem.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_modem.h`
- Public modem/netdev interface for the rest of the IPA driver.
- Important symbols: modem lifecycle (`ipa_modem_start/stop`), RX injection helper (`ipa_modem_skb_rx`), suspend/resume hooks called from power management, and SSR notifier registration helpers (`ipa_modem_config/deconfig`).
- Study notes: intentionally narrow API; most policy lives in `ipa_modem.c`.
