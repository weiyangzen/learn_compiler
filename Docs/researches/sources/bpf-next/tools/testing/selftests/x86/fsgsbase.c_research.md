# Research: sources/bpf-next/tools/testing/selftests/x86/fsgsbase.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/fsgsbase.c`
- Purpose: large regression suite for FS/GS base semantics across `arch_prctl`, raw FSGSBASE instructions, context switches, ptrace, LDT/GDT selectors, and multithreading.
- Important symbols/config: fault-based `read_base()` infers FS/GS base without FSGSBASE; `HARD_ZERO` forces selector-zero cases; helper thread plus futex `ftx` coordinate remote-base perturbations; ptrace tests examine `struct user_regs_struct`.
- Dependencies: x86_64, `helpers.h`, `arch_prctl`, `modify_ldt`/`set_thread_area` fallback paths, futexes, ptrace, signals.
- Integration role: validates kernel bookkeeping of selector/base pairs, especially where architectural state and kernel cached state can diverge.
- Risks: many tests depend on CPU-specific quirks noted in comments; some behavior is kernel-version dependent and logged as notes rather than strict failures; signal-based base probing is delicate.
- Study notes: this file mixes ABI validation and historical-regression coverage, so several subtests exist to catch old selector/base desynchronization bugs.
