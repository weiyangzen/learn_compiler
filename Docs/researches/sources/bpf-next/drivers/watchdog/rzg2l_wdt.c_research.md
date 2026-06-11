# Research: sources/bpf-next/drivers/watchdog/rzg2l_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/rzg2l_wdt.c`
- Purpose/integration: watchdog-core driver for Renesas RZ/G2L and RZ/V2M families, combining runtime PM, reset control, and SoC-specific restart behavior.
- Key symbols/config: writes are synchronized to watchdog/peripheral clocks via computed nanosecond delay; timeout programming stores half-time because reset needs two consecutive overflow cycles; RZ/G2L restart forces a parity error via `PECR/PEEN`, while RZ/V2M restart uses reset + zero-timeout watchdog overflow.
- Risks/study notes: active timeout changes perform stop/start because `WDTSET` can only be updated after module reset; suspend/resume hooks stop and restart only active watchdogs; correct delay math depends on both `oscclk` and `pclk`.
