# Research: sources/bpf-next/arch/s390/include/asm/trace/diag.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/trace/diag.h`
Defines `TRACE_EVENT(s390_diagnose)` plus a `trace_s390_diagnose_norecursion()` helper that compiles to a stub without tracepoints. The important detail is that it isolates diagnose tracing from recursion concerns while keeping a simple U16 diagnose-number payload.
