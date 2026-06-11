# Research: sources/bpf-next/arch/sparc/include/asm/perf_event.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/perf_event.h`
Purpose: sparc perf helper for capturing caller register state into `struct pt_regs`. `perf_arch_fetch_caller_regs` reads `%pstate`, `%asi`, `%pil`, `%i7`, and `%i6`, then synthesizes `tstate`, `tpc`, `tnpc`, and frame/link registers. Integration is with `CONFIG_PERF_EVENTS` and stack sampling on sparc64-style `pt_regs`; risk is inline-asm/ABI sensitivity, especially if register-save conventions change.
