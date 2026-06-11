# Research: sources/bpf-next/drivers/watchdog/marvell_gti_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/marvell_gti_wdt.c`
- Purpose/integration: Marvell GTI watchdog driver using a multi-timeout hardware model where first expiry is treated as pretimeout and final expiry resets the core domain.
- Key symbols/dependencies: `GTI_CWD_WDOG`, `GTI_CWD_INT*`, and `GTI_CWD_POKE` registers control timer mode, interrupt enable, and keepalive; `gti_wdt_settimeout()` forces `pretimeout = timeout / 3` and programs hardware counter fields in 1024-cycle units.
- Risks/study notes: Driver requires pretimeout to be nonzero and rejects start otherwise; `set_pretimeout()` is not independent, it recomputes total timeout as `pretimeout * 3`; maximum timeout is derived from register field width and clock rate, not a fixed constant.
