# Research: sources/bpf-next/tools/testing/selftests/x86/ioperm.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/ioperm.c`
- Purpose: validates `ioperm(2)` permission granting, revocation, inheritance across fork, copy-on-write bitmap behavior, and privilege checks.
- Important symbols/config: `try_outb()` probes I/O access via `outb` wrapped in SIGSEGV longjmp; `expect_ok`/`expect_gp` assert access outcomes.
- Dependencies: x86 I/O privilege model, `sys/io.h`, root for enabling access, CPU affinity.
- Integration role: user-space ABI/regression test for per-thread I/O bitmap handling in the kernel.
- Risks: uses SIGSEGV as the fault signal assumption for denied port I/O; exits early on first failed expectation rather than continuing broad diagnostics.
- Study notes: one subtle check is that child bitmap changes must not affect the parent after fork.
