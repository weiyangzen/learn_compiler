# Research: sources/bpf-next/drivers/gpio/gpio-aggregator.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-aggregator.c`
- Purpose: virtual GPIO forwarder/aggregator framework plus userspace control planes (configfs and legacy sysfs) for creating synthetic gpiochips that proxy operations to existing GPIO descriptors.
- Important symbols/config: `struct gpiochip_fwd` is the reusable forwarding engine with descriptor array, valid mask, optional delay timings, and exported helper API under namespace `GPIO_FORWARDER`; `struct gpio_aggregator`/`gpio_aggregator_line` implement configfs objects, lookup table construction, software-node line naming, and platform-device activation for driver `gpio-aggregator`.
- Dependencies/integration/risk/study notes: spans configfs, gpiod lookup tables, software nodes, platform devices, and GPIO array APIs; locking is careful because configfs callbacks, module refcounting, and device activation can deadlock if ordered badly; this is the largest file in the subset and the main study hotspots are activation/deactivation lifecycle, legacy sysfs parsing, and the exported forwarder API surface.
