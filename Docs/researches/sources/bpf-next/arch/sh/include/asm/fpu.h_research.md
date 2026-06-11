# Research: sources/bpf-next/arch/sh/include/asm/fpu.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/fpu.h`
- Purpose/key symbols: FPU state management surface with config-gated no-op fallbacks. Key helpers are `release_fpu()`, `grab_fpu()`, lazy-save control (`__unlazy_fpu`, `unlazy_fpu`, `clear_fpu`), and external save/restore hooks.
- Dependencies/integration/risks: Integrates `pt_regs`, `task_thread_info()->status`, preemption control, and thread `fpu_counter`; used by traps/context-switch paths. Risk centers on lazy-FPU bookkeeping correctness and the compile-time split between real FPU hardware and empty stubs.
