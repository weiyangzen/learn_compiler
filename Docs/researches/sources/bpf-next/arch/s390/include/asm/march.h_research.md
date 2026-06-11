# Research: sources/bpf-next/arch/s390/include/asm/march.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/march.h`
Compile-time ISA feature exposure based on Kconfig: always `MARCH_HAS_Z10_FEATURES`, with optional `Z196`..`Z17` macros when enabled and not building the decompressor. This header gates inline asm choices elsewhere, especially percpu atomics. Study note: it is purely compile-time capability, distinct from runtime `machine.h`.
