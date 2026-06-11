# Research: sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.c`
Purpose: implements individual shadow-stack behavior tests: fork inheritance, `map_shadow_stack`, write protection, GUP via `/proc/self/mem`, and signal delivery.

Important symbols/configuration: `shstk_tests[]` is the test registry; `SHADOW_STACK_ALLOC_SIZE=4096`; helper call chains `foo/bar/zar` are used to exercise push/pop behavior and print `CSR_SSP`. `execute_shadow_stack_tests()` sets the plan and emits per-test results.

Dependencies/integration: depends on raw syscalls from `cfi_rv_test.h`, `shadowstack.h`, and `kselftest.h`. Called from `cfitests.c` after global setup.

Risks: some checks rely on child exit codes/signals instead of stronger state inspection. `gup_tests()` uses `lseek` on `/proc/self/mem` without checking return values carefully beyond read/write result.

Study notes: this file is the behavioral half of the CFI suite, complementing the ptrace/status checks in `cfitests.c`.
