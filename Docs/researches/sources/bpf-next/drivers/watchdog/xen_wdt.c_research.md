# Research: sources/bpf-next/drivers/watchdog/xen_wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/xen_wdt.c`
- Purpose: Xen hypervisor-backed watchdog driver that exposes a watchdog device by wrapping `SCHEDOP_watchdog`.
- Important symbols/config: global `struct sched_watchdog wdt`, module params `timeout` and `nowayout`, ops `xen_wdt_start/stop/kick/get_timeleft`, platform self-registration in module init.
- Dependencies/integration: depends on Xen guest detection, hypercalls, and watchdog core registration; probe validates hypervisor support by issuing a test watchdog op.
- Risks: global `wdt.id` is the sole active-instance state; `xen_wdt_start()` treats positive hypercall return as newly assigned watchdog id and `BUG_ON(!err)` on zero/negative unexpected cases; suspend/resume preserves id manually.
- Study notes: unlike hardware drivers, time-left is based on local `wdt_expires`, not a hypervisor query.
