# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh770x.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh770x.c`
- Consolidated setup for SH7706/7707/7708/7709 with heavy `#if` specialization. It conditionally emits interrupt vectors, priority registers, and platform devices based on configured subtype.
- Integration role is subtype fan-out without separate source files. Risk/study point: build-time config changes materially alter both the interrupt controller descriptor and the device list, so this file is only understandable together with Kconfig/Makefile selection.
