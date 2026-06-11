# Research: sources/bpf-next/drivers/watchdog/at91sam9_wdt.h

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/at91sam9_wdt.h`
- Purpose: register and bitfield definitions for AT91SAM9/SAM9X60 watchdog blocks.
- Important symbols: control register `AT91_WDT_CR` with restart key, mode register fields (`AT91_WDT_WDV`, `AT91_WDT_WDD`, `AT91_WDT_WDRSTEN`, `AT91_WDT_WDRPROC`, halt bits), status bits (`AT91_WDT_WDUNF`, `AT91_WDT_WDERR`), and SAM9X60-specific period/window/interrupt definitions.
- Dependencies/integration: included by `at91sam9_wdt.c`; macros such as `AT91_WDT_SET_WDV/WDD` and `AT91_SAM9X60_SET_COUNTER` are ABI-to-register helpers.
- Risks: this header mixes common and SAM9X60-specific fields in the same namespace; callers must know which SoC variant actually implements which bits/registers.
- Study notes: comments indicate it is derived from multiple datasheets, which explains the coexistence of legacy and newer register definitions.
