# Research: sources/bpf-next/arch/arm/mach-pxa/sharpsl_pm.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/sharpsl_pm.c`
Implements the generic SharpSL battery/charger/APM platform driver: delayed-work polling (`sharpsl_bat`, `toggle_charger`), debounce timers (`ac_timer`, `chrg_full_timer`), sysfs battery attributes, IRQ handlers, and optional suspend/offline-charging flows under `CONFIG_PM`. It depends on per-machine callbacks in `struct sharpsl_charger_machinfo`, PXA RTC/PM registers, APM emulation, GPIO IRQs, and the external `max1111_read_channel()` ADC path; main risks are blocking `mdelay()` loops in power paths, global mutable state in `sharpsl_pm`, and hardware-specific threshold tables/charge sequencing that are easy to regress.
