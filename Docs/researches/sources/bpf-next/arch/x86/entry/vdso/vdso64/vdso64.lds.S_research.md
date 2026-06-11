# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/vdso64.lds.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vdso64.lds.S`
- Purpose and key symbols: 64-bit vDSO linker/version script; includes the shared layout and exports public `clock_gettime`, `gettimeofday`, `getcpu`, `time`, `clock_getres`, optional `__vdso_sgx_enter_enclave`, and `getrandom`.
- Dependencies, integration, risks, study notes: symbol exports define the primary x86_64 vDSO ABI; SGX export is conditional on `CONFIG_X86_SGX`, and local visibility hides everything else.
