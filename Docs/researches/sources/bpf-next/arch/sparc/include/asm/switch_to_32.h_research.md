# Research: sources/bpf-next/arch/sparc/include/asm/switch_to_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/switch_to_32.h`
Purpose: sparc32 context-switch machinery. It defines FPU save/lazy-FPU policy (`SWITCH_ENTER`, `SWITCH_DO_LAZY_FPU`), `prepare_arch_switch()` window-flush patch area, and a fully inlined `switch_to()` asm sequence that swaps thread-info state (`ksp/kpsr/kwim`), updates current task storage, restores windows, and returns `last`. Integration is central scheduler ABI plus FPU/window state; risk is extreme because this is hand-written register-window choreography with SMP and LEON-specific delay assumptions.
