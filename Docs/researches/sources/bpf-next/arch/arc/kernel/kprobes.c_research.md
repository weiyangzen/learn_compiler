# Research: sources/bpf-next/arch/arc/kernel/kprobes.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/kprobes.c`
This file implements ARC kprobes and kretprobes using instruction replacement with `UNIMP_S_INSTRUCTION` and temporary `TRAP_S_2_INSTRUCTION` single-step traps. It tracks active probes per CPU, supports reentry bookkeeping, computes next execution points with `disasm_next_pc()`, and installs a kretprobe trampoline. Integration role is dynamic instrumentation atop the trap/exception layer. Risks: self-modifying code, cache flush dependence, branch/delay-slot corner cases, and probe reentrancy all make this path fragile.
