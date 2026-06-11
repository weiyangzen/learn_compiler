# Research: sources/bpf-next/arch/riscv/kernel/vmlinux-xip.lds.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vmlinux-xip.lds.S`
Linker script for execute-in-place kernels. It separates ROM-resident text/rodata from RAM-copied writable sections, defines kernel segment boundaries, places SoC init tables, trap sections, percpu data, relocation sections, and copied-data markers.

Key symbols include `_xiprom`, `_exiprom`, `__data_loc`, `_edata_loc`, and the adjusted `LOAD_OFFSET` after transitioning from ROM to RAM placement. Integration role is binary layout and boot/runtime relocation for XIP builds. Risk is very high for boot correctness; section ordering and LMA/VMA calculations are fundamental.
