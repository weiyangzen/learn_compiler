# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.c

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/wa.c`
- Purpose: legacy PHY workaround layer for non-N Broadcom PHYs, mainly G-PHY; it programs register/table tweaks for gains, RSSI, AGC, CRS thresholds, analog settings, noise/rotor/retard tables, and board-specific fixes.
- Important symbols: public entry points are `b43_wa_initgains()` and `b43_wa_all()`; internal helpers like `b43_wa_altagc()`, `b43_wa_nft()`, `b43_wa_nst()`, `b43_wa_boards_g()`, and `b43_wa_cpll_nonpilot()` apply revision-specific workarounds using OFDM/G tables from `tables.h`.
- Dependencies/integration: depends on `main.h`, `tables.h`, `phy_common.h`, and low-level PHY/radio/ofdm/gtab accessors; `b43_wa_all()` dispatches only for `B43_PHYTYPE_G`, then always applies the nonpilot CPLL workaround.
- Risks/study notes: this code is heavily revision- and board-gated with many unexplained magic values and stale comments (`FIXME`, `XXX review`, “No N PHY support so far”); unsupported revisions/types hit `B43_WARN_ON`, so behavior outside the encoded cases is intentionally incomplete; it is separate from the N/HT/LCN table code despite living in the same driver area.
