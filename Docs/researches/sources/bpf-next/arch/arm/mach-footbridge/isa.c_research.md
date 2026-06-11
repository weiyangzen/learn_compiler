# Research: sources/bpf-next/arch/arm/mach-footbridge/isa.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/isa.c`
- Purpose: registers ISA RTC and 8250 serial platform devices for FootBridge machines.
- Important symbols: `rtc_device`, `serial_device`, `serial_platform_data`, `footbridge_isa_init()`.
- Dependencies/integration/risk: assumes standard IO port locations/IRQs and calls `isa_rtc_init()` before device registration; serial resources are declared without explicit IRQ resources, relying on platform data.
