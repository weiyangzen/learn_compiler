# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/ptrace.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/ptrace.c`
Purpose: tests ptrace regset access for arm64 TLS and hardware debug registers. Important symbols are `test_tpidr()`, `test_hw_debug()`, child setup with `PTRACE_TRACEME`/`SIGSTOP`, and parent-side wait/`PTRACE_GETSIGINFO` control flow. Integration role: validates NT_ARM_TLS semantics, optional TPIDR2 visibility, and read access to watchpoint/breakpoint regsets. Study note: the parent explicitly distinguishes signal-stop from group-stop before running the tests.
