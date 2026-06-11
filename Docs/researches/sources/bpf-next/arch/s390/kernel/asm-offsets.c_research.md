# Research: sources/bpf-next/arch/s390/kernel/asm-offsets.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/asm-offsets.c`
- Code generator that emits structure offsets and sizes for assembly consumers, covering `task_struct`, `thread_struct`, `pt_regs`, stack frames, lowcore, SIE blocks, kexec data, parmarea, and ftrace register wrappers.
- Integration role is ABI synchronization between C and assembly, especially `entry.S`, lowcore handling, and kdump; any drift here silently corrupts low-level paths, so this file is study-critical for register-save layouts and lowcore offsets.
