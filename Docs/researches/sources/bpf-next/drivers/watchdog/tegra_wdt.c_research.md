# Research: sources/bpf-next/drivers/watchdog/tegra_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/tegra_wdt.c`
Tegra watchdog driver pairing watchdog 0 with timer 5, where a 1 MHz timer expires four times before actual reset so requested watchdog time is divided across those subperiods. Key items are the fixed register offsets from a shared timer block, `tegra_wdt_start()` programming both timer and watchdog config, `tegra_wdt_get_timeleft()` reconstructing remaining seconds from `WDT_STS` count and expiration fields, and module params `heartbeat`/`nowayout`. Integration is a DT-matched platform driver with PM suspend/resume and watchdog core registration; study risks are the hardcoded timer pairing assumption and the non-obvious 4x timing model.
