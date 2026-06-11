# Research: sources/bpf-next/arch/parisc/include/asm/hardware.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/hardware.h`
Provides PA hardware taxonomy: `hp_hardware`, CPU type enum, MMIO register-block structs, and parisc device/driver bus prototypes. It is the semantic bridge between firmware-discovered hardware and the Linux device model; study the MMIO structs and CPU-version mapping because they are hardware contracts.
