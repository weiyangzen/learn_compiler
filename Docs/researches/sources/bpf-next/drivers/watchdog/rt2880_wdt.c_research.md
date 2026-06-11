# Research: sources/bpf-next/drivers/watchdog/rt2880_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rt2880_wdt.c`
- Purpose/integration: watchdog-core driver for Ralink/MediaTek timer block using timer1 in watchdog mode.
- Key symbols/config: timeout is `w->timeout * freq`, where `freq = clk_rate / 65536`; boot cause comes from SoC reset-status register `SYSC_RSTSTAT`; optional reset controller is deasserted at probe.
- Risks/study notes: max timeout is bounded by a 16-bit load register (`0xffff / freq`); stop path pings before clearing enable; driver assumes timer1 ownership and direct access to SoC-specific `rt_sysc_r32()` helpers.
