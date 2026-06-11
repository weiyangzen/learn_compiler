# Research: sources/bpf-next/arch/s390/include/asm/cpu.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpu.h`
Purpose/role: exposes a packed `struct cpuid` layout and a static key for the BEAR feature. It is a minimal CPU-identification header.

Dependencies/integration: consumers can inspect version/ident/machine fields and branch cheaply on `cpu_has_bear`. Study note: the bitfield packing is ABI-relevant if values are copied directly from hardware-defined layouts.
