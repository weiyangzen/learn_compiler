# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/vsgx.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vsgx.S`
- Purpose and key symbols: vDSO helper `__vdso_sgx_enter_enclave` for `EENTER`/`ERESUME`; validates `struct sgx_enclave_run`, issues `ENCLU`, records exit/exception state, and optionally calls a user-provided exit handler.
- Dependencies, integration, risks, study notes: uses the custom vDSO extable macro to turn enclave faults into structured exception returns; the code is ABI-critical because it hardcodes `sgx_enclave_run` offsets and user-callback stack alignment, and security-sensitive because it enters untrusted enclave/user handler transitions.
