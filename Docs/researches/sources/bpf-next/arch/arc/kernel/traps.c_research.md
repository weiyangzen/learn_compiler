# Research: sources/bpf-next/arch/arc/kernel/traps.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/traps.c`
`traps.c` is the C-side exception/trap policy layer. It implements generic `unhandled_exception()`, specific fault wrappers via `DO_ERROR_INFO`, misaligned-access emulation dispatch, machine-check termination, non-SWI trap classification for breakpoints/kprobes/kgdb, and instruction-error differentiation for kprobes. Integration role is turning low-level exception vectors into Linux signals, fixups, or fatal kernel dies. Risk: fault provenance must be classified correctly or user faults can panic the kernel, and kprobe/kgdb trap multiplexing shares the same vector family.
