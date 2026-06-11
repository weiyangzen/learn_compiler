# Research: sources/bpf-next/tools/testing/selftests/riscv/cfi/cfi_rv_test.h

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/cfi_rv_test.h`
Purpose: shared low-level support for RISC-V CFI tests, especially raw syscalls and CSR access.

Important symbols/configuration: `my_syscall3`/`my_syscall5` inline asm wrappers, syscall numbers `__NR_prctl` and `__NR_map_shadow_stack`, CSR id `CSR_SSP`, and `csr_read`/`csr_write` helpers. Also defines child exit codes used by shadow-stack tests.

Dependencies/integration: included by `cfitests.c` and `shadowstack.c`; depends on `shadowstack.h` and RISC-V calling convention register names.

Risks: raw syscall wrappers bypass libc errno handling and require exact calling convention correctness. CSR helpers are architecture-specific and must only run on supporting hardware/kernel contexts.

Study notes: this header is the ABI-focused core of the CFI suite.
