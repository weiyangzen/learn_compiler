# Research: sources/bpf-next/tools/testing/selftests/sgx/call.S

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/call.S`
Purpose: thin x86_64 assembly wrapper `sgx_enter_enclave` around the vDSO SGX entry function, preserving callee-saved registers and stack layout expectations. Important symbols: exported `sgx_enter_enclave`, indirect call through `vdso_sgx_enter_enclave(%rip)`, and `.cfi_*` unwind metadata. Dependencies/integration: `main.c` uses this when it wants an “unclobbered” path distinct from calling the vDSO function directly. Risks/study notes: hard-wired to x86_64 calling convention and to the exact argument shuffle expected by `__vdso_sgx_enter_enclave`; changes here can silently corrupt enclave entry/return state.
