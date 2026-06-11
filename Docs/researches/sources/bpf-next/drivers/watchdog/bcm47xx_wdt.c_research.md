# Research: sources/bpf-next/drivers/watchdog/bcm47xx_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/bcm47xx_wdt.c`
- Purpose: Broadcom BCM47xx watchdog driver that chooses between direct hardware servicing and a software-timer shim depending on hardware maximum timeout.
- Important symbols/config: module params `timeout`, `nowayout`; `WDT_SOFTTIMER_THRESHOLD` decides whether to emulate longer timeouts with a 1 Hz kernel timer and per-second hardware rearming.
- Hardware/software split: “hard” ops write requested timeout directly using platform-provided callbacks; “soft” ops use `soft_ticks` and `soft_timer` to keep a shorter hardware watchdog alive until the userspace deadline is reached.
- Dependencies/integration: relies on platform data `struct bcm47xx_wdt` from `<linux/bcm47xx_wdt.h>` for `timer_set`, `timer_set_ms`, `max_timer_ms`, and embedded `watchdog_device`. Uses watchdog core registration and restart priority 64.
- Risks: soft mode adds scheduler/timer dependence; if the kernel cannot run the 1 Hz timer, the machine resets earlier than userspace expects. Actual low-level hardware access is not visible here, so correctness depends on platform data callbacks.
- Study notes: probe-time selection of hard vs soft mode is the key architectural decision; the same userspace API maps to materially different servicing strategies.
