# Research: sources/bpf-next/arch/nios2/kernel/asm-offsets.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/asm-offsets.c`
Purpose: generates C-to-assembly structure offsets. It emits offsets for `task_struct.thread`, `thread_struct`, `pt_regs`, `switch_stack`, and `thread_info`; it depends on `linux/kbuild.h` macros. Integration role: keeps handwritten assembly in `entry.S/head.S` aligned with C layouts; risk: any struct drift requires regeneration.
