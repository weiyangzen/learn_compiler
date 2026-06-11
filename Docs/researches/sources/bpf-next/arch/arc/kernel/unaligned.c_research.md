# Research: sources/bpf-next/arch/arc/kernel/unaligned.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/unaligned.c`
This is the software emulation path for user-mode unaligned memory accesses when `CONFIG_ARC_EMUL_UNALIGNED` is enabled. It provides bytewise load/store fixup macros with exception tables, decodes the faulting instruction via `disasm_instr()`, emulates load/store semantics including writeback modes, updates PC including delay-slot and loop behavior, and reports `PERF_COUNT_SW_ALIGNMENT_FAULTS`. Integration role is architectural compatibility/performance fallback. Risks: only user-mode is handled, decode coverage is partial by design, and any bug can silently corrupt data or control flow.
