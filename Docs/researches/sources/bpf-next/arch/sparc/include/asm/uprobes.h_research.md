# Research: sources/bpf-next/arch/sparc/include/asm/uprobes.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/uprobes.h`
Purpose: SPARC user-probe ABI and entry points. It defines breakpoint instruction constants (`ta 0x73/0x74`), slot sizes, `arch_uprobe` and per-task saved PC state, and declares arch uprobe analysis/execution/abort hooks. Integration is with generic uprobes and trap handling; risk is instruction-encoding and annul-bit semantics when single-stepping displaced instructions.
