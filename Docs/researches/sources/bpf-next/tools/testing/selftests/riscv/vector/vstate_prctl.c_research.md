# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_prctl.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_prctl.c`
Purpose: validates `PR_RISCV_V_SET_CONTROL` / `GET_CONTROL` semantics, including unsupported-hardware behavior, on/off states, inheritance, and invalid argument rejection.

Important symbols/configuration: helper `test_and_compare_child()` sets control bits then launches `vstate_exec_nolibc`; local definitions for `PR_RISCV_V_VSTATE_CTRL_CUR_SHIFT/NEXT_SHIFT` clarify field layout. Tests cover current state, next state, inherit flag, and several `EINVAL` cases.

Dependencies/integration: depends on `v_helpers.h` and the nolibc exec helper binary. Uses kselftest harness macros.

Risks: assumes vector or XTheadVector support gates both prctl interface and child execution expectations. Some tests compare exact `errno` after failed `prctl`, so stale errno would matter if a call unexpectedly succeeded.

Study notes: this is the control-plane test; execution/data-plane checks live in the exec and ptrace helpers.
