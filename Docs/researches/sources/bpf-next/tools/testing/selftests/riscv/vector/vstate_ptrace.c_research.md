# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_ptrace.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_ptrace.c`
Purpose: focused ptrace smoke test for reading and modifying vector register state in a tracee.

Important symbols/configuration: `do_ptrace()` wraps `PTRACE_{GET,SET}REGSET` with `struct iovec`; child loads `v31` with `child_set_val`, traps, then verifies parent rewrote it to `parent_set_val`. The test plan is fixed at 2 (`GETREGSET` and `SETREGSET`).

Dependencies/integration: depends on `v_helpers.h`, vector support detection, and `NT_RISCV_VECTOR`/`NT_PRSTATUS` regsets.

Risks: the child uses standard vector inline asm only; unlike other vector files, there is no XTheadVector-specific instruction sequence in the child body. That could limit coverage on vendor-only implementations even though the initial support gate allows them.

Study notes: compared with `validate_v_ptrace.c`, this is a simpler end-to-end “can ptrace see and change vector state?” test.
