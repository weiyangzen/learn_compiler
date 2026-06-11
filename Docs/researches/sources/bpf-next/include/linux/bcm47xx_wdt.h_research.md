# Research: sources/bpf-next/include/linux/bcm47xx_wdt.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcm47xx_wdt.h`
- Purpose: shared watchdog descriptor for BCM47xx watchdog drivers.
- Important symbols: `struct bcm47xx_wdt` embeds function pointers for timer programming in ticks and milliseconds, max timeout, opaque `driver_data`, embedded `watchdog_device`, and a software timer/tick counter; helper `bcm47xx_wdt_get_drvdata`.
- Dependencies: timer API, watchdog core, atomics.
- Integration role: platform watchdog implementations can share a common shape for hardware-specific operations while exposing the standard watchdog device.
- Risks: the interface expects both hard timer programming and soft fallback timer behavior to coexist; correctness depends on consistent use of `soft_timer` and `soft_ticks` in implementation.
- Study notes: mostly a struct contract; the embedded `watchdog_device` makes this a bridge between platform-specific hardware control and the generic watchdog subsystem.
