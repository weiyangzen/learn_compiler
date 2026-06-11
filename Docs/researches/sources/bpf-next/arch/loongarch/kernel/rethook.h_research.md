# Research: sources/bpf-next/arch/loongarch/kernel/rethook.h

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/rethook.h`
Purpose: local declarations for rethook trampoline callback and preparation helpers. Dependencies are implicit on `struct pt_regs` and `struct rethook_node`. Integration role: shared header between C glue and assembly trampoline. Study note: minimal header, no inline logic.
