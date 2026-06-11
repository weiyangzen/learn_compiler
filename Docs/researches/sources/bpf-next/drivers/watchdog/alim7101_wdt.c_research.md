# Research: sources/bpf-next/drivers/watchdog/alim7101_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/alim7101_wdt.c`
- Purpose: ALi M7101 watchdog driver for hardware with a very short native timeout, so the kernel self-pings it on a timer and userspace only extends a higher-level heartbeat deadline.
- Important symbols/config: module params `timeout`, `use_gpio`, `nowayout`; `WDT_INTERVAL` schedules kernel refresh roughly every 250 ms; `next_heartbeat` is the userspace liveness deadline.
- Hardware operations: `wdt_timer_ping` periodically disarm/arms bit `ALI_WDT_ARM` in PCI config byte `0x92`, optionally toggling a GPIO bit for old cobalt boards. `wdt_change`, `wdt_startup`, and `wdt_turnoff` manage this loop.
- Dependencies/integration: miscdevice API, reboot notifier, restart handler, and manual PCI device lookup. The restart handler intentionally enables the watchdog then spins forever so hardware reset performs reboot.
- Risks: correctness depends on the kernel timer continuing to run; if it stops, hardware expires quickly. `fop_close` intentionally leaves the timer active on unexpected close. The driver mutates `nowayout` to `1` on old revisions with `use_gpio`, which changes runtime semantics.
- Study notes: this file is structurally different from most watchdog drivers because the hardware timeout is too short for direct userspace servicing.
