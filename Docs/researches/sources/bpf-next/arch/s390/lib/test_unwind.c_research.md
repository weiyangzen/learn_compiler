# Research: sources/bpf-next/arch/s390/lib/test_unwind.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_unwind.c`
- Purpose: extensive KUnit test suite for `unwind_for_each_frame()` across many execution contexts on s390.
- Important symbols: core verifier `test_unwind()`; state carrier `struct unwindme`; many execution modes via `UWM_*` flags; coverage for current task, parked thread, IRQ/timer context, switched stack, kprobe, kprobe-on-ftrace, ftrace, kretprobe, and kretprobe handler paths; parameterized KUnit generation with `KUNIT_ARRAY_PARAM`.
- Dependencies: unwinder API, KUnit, kthreads/completions/timers, kallsyms, ftrace, kprobes, IRQ helpers, and arch-specific fake-regs/ftrace register access.
- Integration role: stress-tests unwinder correctness and reliability across ordinary and instrumentation-heavy stack shapes, including ensuring `unwindme_func2` is followed by `unwindme_func1` and excluding `arch_rethook_trampoline`.
- Risks: test complexity is high. It conditionally skips based on config, uses global mutable state (`unwindme`, `current_test`), and depends on symbol names in kallsyms output.
- Study notes: the parameter matrix is the key artifact; it systematically varies `regs`, explicit `sp`, caller-start mode, alternate stack, and instrumentation context.
