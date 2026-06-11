# Research: sources/bpf-next/arch/sparc/include/asm/syscall.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/syscall.h`
Purpose: arch syscall inspection/mutation helpers for tracing, seccomp, ptrace, and audit. It exposes syscall number retrieval via `%g1`, error-flag manipulation through PSR or TSTATE carry bits, argument get/set over `%i0..%i5`, return value helpers, and audit arch selection including compat mode. Integration is with generic syscall tracing and seccomp layers; risk is ABI-specific register usage and the explicit note that rollback of original `%o0` is not implemented generically.
