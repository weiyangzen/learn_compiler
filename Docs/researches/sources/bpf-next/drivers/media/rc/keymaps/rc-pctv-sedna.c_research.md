# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-pctv-sedna.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-pctv-sedna.c`
Purpose: legacy keymap for PCTV Sedna/Kozumi-style 28-key remotes, under `RC_MAP_PCTV_SEDNA`. The base mapping is extended by a few “additional codes for Kozumi's remote”, so one map intentionally spans close variants. Integration is standard rc-core registration. Risk: mixed-variant support can hide model-specific conflicts, but the file documents which entries are add-ons.
