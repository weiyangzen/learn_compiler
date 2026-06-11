# Research: sources/bpf-next/arch/arm/kernel/vmlinux-xip.lds.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/vmlinux-xip.lds.S`
Linker script for XIP ARM kernels, splitting ROM-resident text/rodata from RAM-copied writable/init regions and handling ARM-specific exception, unwind, TCM, and vector sections. Important configuration-sensitive pieces are `RO_AFTER_INIT_DATA`, `ARM_UNWIND_SECTIONS`, `ARM_TCM`, XIP address math (`_xiprom`, `_exiprom`, `__data_loc`, `LOAD_OFFSET`), and multiple `ASSERT()` checks for CPU info presence, BSS size under deflated XIP, and MPU alignment. Integration role is ABI/binary layout definition; risk is high because small script changes affect runtime relocation, exception tables, and MPU/XIP correctness.
