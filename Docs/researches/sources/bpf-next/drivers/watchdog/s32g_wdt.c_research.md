# Research: sources/bpf-next/drivers/watchdog/s32g_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/s32g_wdt.c`
- Purpose/integration: watchdog-core driver for NXP S32G SWT block with optional early enable at probe and support for reading remaining time by briefly disabling the watchdog.
- Key symbols/config: module params `timeout_param`, `nowayout`, `early_enable`; ping uses fixed service sequence `0xA602/0xB480`; `s32g_wdt_init()` sets debug-freeze enabled and stop-mode disabled.
- Risks/study notes: `get_timeleft()` temporarily stops and restarts hardware because counter output is only readable when disabled; `watchdog_info.options` unusually includes ioctl constants `WDIOC_GETTIMEOUT/GETTIMELEFT` rather than only `WDIOF_*` flags.
