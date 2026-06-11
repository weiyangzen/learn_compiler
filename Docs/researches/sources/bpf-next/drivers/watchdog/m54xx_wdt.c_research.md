# Research: sources/bpf-next/drivers/watchdog/m54xx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/m54xx_wdt.c`
- Purpose/integration: ColdFire M54xx legacy miscdevice watchdog that manipulates GPT registers directly and exposes the old `/dev/watchdog` ioctl model.
- Key symbols/dependencies: `wdt_enable()/disable()/keepalive()` program `MCF_GPT_GMS0` and `MCF_GPT_GCIR0`; state bits `WDT_IN_USE/WDT_OK_TO_CLOSE` guard single-open and magic-close behavior.
- Risks/study notes: Timeout range is hard-limited to 30 seconds in ioctl; unexpected close leaves the watchdog running and only pings it once; module init reserves only the GCIR register area and then registers a miscdevice, without watchdog-core registration.
