# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_exec_nolibc.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/vstate_exec_nolibc.c`
Purpose: nolibc helper that checks `PR_RISCV_V_*_CONTROL` inheritance and current/next-state behavior across fork/exec, including illegal instruction behavior when vector is off.

Important symbols/configuration: `THIS_PROGRAM "./vstate_exec_nolibc"`; `test_inherit` and `xtheadvector` are derived from argv markers. It compares parent `PR_RISCV_V_GET_CONTROL` values with child outcomes and uses child exit codes or `SIGILL` to infer kernel behavior.

Dependencies/integration: launched by `vstate_prctl.c` and uses `prctl`, `fork`, and `execve` directly under nolibc.

Risks: argument parsing again uses the `"x"` sentinel convention and non-obvious `strcmp` tests. The logic mixes current-state and next-state fields and is sensitive to exact bit layout constants from the kernel ABI.

Study notes: this helper is where the actual inheritance semantics are observed; `vstate_prctl.c` mainly drives it.
