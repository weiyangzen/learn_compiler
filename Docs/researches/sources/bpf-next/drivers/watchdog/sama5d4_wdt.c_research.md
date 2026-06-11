# Research: sources/bpf-next/drivers/watchdog/sama5d4_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/sama5d4_wdt.c`
- Purpose/integration: watchdog-core driver for Atmel/Microchip watchdogs spanning classic SAMA5D4 style and SAM9X60/SAMA7G5 variants, with optional software-reset IRQ mode.
- Key symbols/config: `mr` and `ir` cache mode/interrupt configuration; writes to `WDT_CR`/`WDT_MR` are delayed by `WDT_DELAY` after each ping because hardware forbids rapid successive writes; DT properties `atmel,watchdog-type`, `atmel,idle-halt`, `atmel,dbg-halt` shape behavior.
- Risks/study notes: timeout updates on non-SAM9X60 require watchdog enabled because datasheet forbids editing `WDD/WDV` while disabled; resume path reinitializes MR and comments note that this implicitly pings the watchdog, which may be semantically undesirable.
