# Research: sources/bpf-next/arch/arm/mach-s3c/s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/s3c64xx.c`
- Purpose: common S3C64XX legacy machine support: static IO mappings, CPU table, timer/PWM clocksource setup, IRQ/VIC init, external-EINT IRQ chip + chained demux, and subsystem registration.
- Dependencies/integration: central glue for board files, using `map.h`, `irqs.h`, GPIO config APIs, Samsung clock init, and ARM VIC. Risks: EINT setup is disabled under DT because pinctrl takes over; IRQ chip stores bitmasks in `irq_data->chip_data` as cast pointers, and the file is explicitly deprecated via `#pragma message`.
