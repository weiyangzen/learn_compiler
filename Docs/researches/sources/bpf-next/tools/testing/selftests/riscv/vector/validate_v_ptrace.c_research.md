# Research: sources/bpf-next/tools/testing/selftests/riscv/vector/validate_v_ptrace.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/vector/validate_v_ptrace.c`
Purpose: extensive ptrace validation for RISC-V vector state: absence before enablement, early debug visibility, syscall clobbering rules, and `SETREGSET` acceptance/rejection for valid/invalid CSR combinations.

Important symbols/configuration: global `chld_lock` coordinates parent/child; tests use `NT_RISCV_VECTOR` and `NT_PRSTATUS`. Two fixture families enumerate invalid and valid CSR variants with parameters for `vstart`, `vl`, `vtype`, `vcsr`, and `vlenb` constraints.

Dependencies/integration: depends on `v_helpers.h`, ptrace regset ABI structs, and kselftest harness fixtures. It exercises both standard vector and XTheadVector-specific encodings.

Risks: highly ABI-sensitive and architecture-specific; many checks assume exact kernel validation rules for vector CSR legality. Several child code paths use inline `ebreak` sequences and busy-wait globals, so ptrace timing must be stable.

Study notes: this is the most detailed ABI-conformance test in the visible vector subset. The fixture tables themselves are important study material because they encode what kernel accepts or rejects.
