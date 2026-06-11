# Research: sources/bpf-next/arch/s390/kernel/trace.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/trace.c`
- Minimal tracepoint plumbing for diagnose instruction tracing.
- Defines `CREATE_TRACE_POINTS` for `asm/trace/diag.h`, exports `s390_diagnose`, and provides `trace_s390_diagnose_norecursion()` with per-CPU depth tracking to avoid recursive trace emission.
- Lockdep is explicitly skipped because tracing under lockdep recursion would be unsafe.
- Integration role: low-level DIAG instrumentation hook for other s390 code paths.
- Risks/study notes: intentionally tiny but very sensitive to recursion/IRQ state; only safe because it saves/restores local IRQ state and uses per-CPU depth.
