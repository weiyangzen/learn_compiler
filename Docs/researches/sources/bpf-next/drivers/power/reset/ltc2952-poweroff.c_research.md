# Research: sources/bpf-next/drivers/power/reset/ltc2952-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/ltc2952-poweroff.c`
Purpose: interface to an external LTC2952 PowerPath controller using GPIOs, IRQs, hrtimers, panic handling, and legacy `pm_power_off`.

Important symbols/config: `timer_trigger` delays orderly shutdown after trigger assertion; `timer_wde` toggles the watchdog GPIO to keep hardware alive during shutdown; `ltc2952_poweroff_kill()` asserts the kill GPIO on final poweroff. Optional `trigger-delay-ms` overrides the default 2.5s trigger timeout.

Dependencies/integration: gpiod, hrtimer, panic notifier chain, IRQ on trigger GPIO, and global `pm_power_off`.

Risks/study notes: global `ltc2952_data` is a transitional workaround noted in comments; mixing IRQ, timers, panic state, and global poweroff makes lifecycle subtle; `gpiod_to_irq(data->gpio_trigger)` is called even though the trigger GPIO is optional.
