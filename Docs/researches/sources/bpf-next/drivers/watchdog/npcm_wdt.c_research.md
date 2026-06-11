# Research: sources/bpf-next/drivers/watchdog/npcm_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/npcm_wdt.c`
Nuvoton NPCM watchdog driver with discrete timeout buckets encoded into `NPCM_WTCR` and an interrupt path that reports pretimeout events via `watchdog_notify_pretimeout()`. Important details are the timeout-to-register mapping in `npcm_wdt_start()/set_timeout()`, restart support, optional clock acquisition, and detection of a running watchdog via `NPCM_WTE`. Risks: `clk_prepare_enable()` return values are ignored in start/restart, the driver always enables `NPCM_WTIE` even though the public watchdog capabilities do not advertise configurable pretimeout, and probe makes the IRQ mandatory.
