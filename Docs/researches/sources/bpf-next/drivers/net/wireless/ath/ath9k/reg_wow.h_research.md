# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_wow.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/reg_wow.h`
Purpose: WoWLAN register and bitfield definitions for ath9k sleep/wake pattern matching and keepalive. Important symbols: WoW control/status registers (`AR_WOW_PATTERN`, `AR_WOW_COUNT`, `AR_WOW_KEEP_ALIVE*`, `AR_SW_WOW_CONTROL`), pattern-length packing macros, and event extraction/clear helpers (`AR_WOW_STATUS`, `AR_WOW_CLEAR_EVENTS`). Dependencies/integration: paired with `wow.c` and lower-level `ath9k_hw_wow_*` helpers; encodes both legacy 8-pattern and newer 16-pattern layouts. Risks/study notes: multiple length-register packing schemes (`LEN1..LEN4`) and status-clear macros hide non-obvious bit layouts, so off-by-one pattern indexing is a likely review target.
