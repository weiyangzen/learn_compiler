# Research: sources/bpf-next/drivers/watchdog/ebc-c384_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/ebc-c384_wdt.c`
- Purpose: ISA-style watchdog for WinSystems EBC-C384 SBC using fixed I/O ports and DMI platform gating.
- Key symbols/config: ports `BASE_ADDR 0x564`, `CFG_ADDR`, `PET_ADDR`; module params `nowayout`, `timeout`; timeouts over `255s` switch to minute resolution with max `15300s`.
- Dependencies/integration: ISA driver only loads if `DMI_BOARD_NAME` matches `"EBC-C384 SBC"`; probe requests I/O region, allocates a watchdog device, and registers it.
- Risks/study notes: there is no explicit ping op; start writes current timeout to `PET_ADDR`, stop writes `0`; `set_timeout()` also changes resolution mode via `CFG_ADDR`, so timeout rounding above 255 seconds is expected and visible in `wdev->timeout`.
