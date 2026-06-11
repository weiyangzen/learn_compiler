# Research: sources/bpf-next/drivers/watchdog/gxp-wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/gxp-wdt.c`
- Purpose: HPE GXP watchdog driver using a child device created by the timer driver, with register base passed through `platform_data`.
- Key symbols/config: count/control offsets `0x10/0x16`, tick conversion macros using `100` ticks per second, `MASK_WDGCS_ENABLE/RELOAD`, max heartbeat `655350 ms`.
- Dependencies/integration: no DT/MMIO resource mapping here; probe trusts `dev->platform_data` as base address from parent timer driver; registers watchdog ops including restart and timeleft.
- Risks/study notes: `set_timeout()` clamps written hardware count to `max_hw_heartbeat_ms / 10` but still stores requested `wdd->timeout`, so core auto-ping may be needed for longer logical timeouts; no `watchdog_init_timeout()` means runtime configuration comes only from defaults or userspace changes.
