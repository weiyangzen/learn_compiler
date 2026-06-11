# Research: sources/bpf-next/arch/x86/kvm/vmx/sgx.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/sgx.h`
- Purpose: SGX KVM interface plus `CONFIG_X86_SGX_KVM` stubs.
- Important symbols: `enable_sgx`, `handle_encls()`, SGX launch-key setup helpers, `vmx_write_encls_bitmap()`.
- Dependencies/config: compile-time split between full SGX virtualization support and stubbed no-op behavior; stub still traps all ENCLS if hardware supports ENCLS-VMEXIT.
- Integration role: keeps callers simple by providing a uniform SGX hook surface regardless of kernel config.
- Risks: the stub path still changes VMCS behavior via `ENCLS_EXITING_BITMAP`, so “disabled” does not mean “no effect”.
- Study notes: useful to understand which runtime paths are conditional on kernel config versus module parameter.
