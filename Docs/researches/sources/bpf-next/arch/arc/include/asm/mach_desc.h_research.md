# Research: sources/bpf-next/arch/arc/include/asm/mach_desc.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/mach_desc.h`
Defines `struct machine_desc`, boot-time machine descriptor arrays, and `MACHINE_START`/`MACHINE_END` macros. Integration role is board/SoC-specific callback registration driven by DT compatibility matching. Study note: comments say only the first `dt_compat` entry is currently consulted.
