# Research: sources/bpf-next/arch/arm/mach-rpc/include/mach/hardware.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/include/mach/hardware.h`
Defines the RiscPC physical/virtual memory map, device windows, podslot address regions, and top-level “HAS_IOMD/HAS_VIDC20” markers. It is foundational for every RPC source file and highly ABI-relevant because many assembly/C files hard-code these constants.
