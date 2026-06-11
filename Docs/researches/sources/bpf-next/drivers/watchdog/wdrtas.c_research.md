# Research: sources/bpf-next/drivers/watchdog/wdrtas.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wdrtas.c`
- Purpose: PowerPC RTAS-based watchdog using firmware services plus an optional misc temperature device.
- Important symbols/config: raw RTAS tokens (`wdrtas_token_*`), `wdrtas_set_interval()/get_interval()`, `wdrtas_timer_keepalive()` via repeated `event-scan`, miscdevices `watchdog` and `temperature`, reboot notifier, `wdrtas_nowayout`.
- Dependencies/integration: does not use the generic watchdog core registration model; instead exposes legacy miscdevice ABI directly and talks to firmware with `rtas_call()`/`rtas_get_sensor()`.
- Risks: `wdrtas_get_status()` and `wdrtas_get_boot_status()` are TODO stubs returning `0`; interval is rounded to minutes; keepalive path dumps firmware events synchronously; temperature read copies only one byte of an `int`, matching legacy behavior but truncating values.
- Study notes: token discovery in `wdrtas_get_tokens()` determines feature availability; watch the fallback path when `ibm,get-system-parameter` is absent.
