# Research: sources/bpf-next/arch/arc/kernel/vmlinux.lds.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/vmlinux.lds.S`
This linker script defines ARC kernel layout: vector table placement, optional ICCM/DCCM sections, init sections, percpu area, text/rodata/rwdata/bss, optional `.eh_frame`, debug discards, and architecture-specific symbols like `_int_vec_base_lds`, `__start_unwind`, and `__arc_dccm_base`. It depends on generic linker macros and ARC cache/page/thread constants. Integration role is binary layout and section contract for early boot, exception vectors, unwind, and CCM placement. Risk: address/section alignment choices are hardware-visible and tightly coupled to boot assembly and memory-map assumptions.
