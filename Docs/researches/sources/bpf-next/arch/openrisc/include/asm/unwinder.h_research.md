# Research: sources/bpf-next/arch/openrisc/include/asm/unwinder.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/unwinder.h`
- Purpose: arch stack unwinder interface.
- Important symbols: `unwind_stack(void *data, unsigned long *stack, void (*trace)(...))`.
- Dependencies/integration: used by traps and stacktrace code; implemented in `kernel/unwinder.c`.
- Risks/study notes: reliability semantics are delegated through callback’s `reliable` flag.
