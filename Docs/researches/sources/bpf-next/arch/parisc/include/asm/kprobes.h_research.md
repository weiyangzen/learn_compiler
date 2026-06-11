# Research: sources/bpf-next/arch/parisc/include/asm/kprobes.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/kprobes.h`
Declares PA kprobe constants, instruction slot size (`MAX_INSN_SIZE`), per-probe arch state, and handler entry points. It integrates with kprobes and instruction-cache flushing; risks are limited slot width and the dependence on out-of-line single-step handlers.
