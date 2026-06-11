# Research: sources/bpf-next/arch/loongarch/include/asm/ptrace.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/ptrace.h`
- Purpose/keys: kernel `struct pt_regs`, register access helpers, user/kernel mode tests, stack inspection helpers, kernel argument extraction, and `current_pt_regs()`.
- Deps/role: shared by traps, syscall entry, kprobes/ftrace/perf, signal handling, and debugging.
- Risks/notes: comments explicitly require synchronization with `regoffset_table[]`; stack walking helpers assume standard pt_regs placement at stack top.
