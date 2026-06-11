# Research: sources/bpf-next/arch/x86/include/asm/kvm_para.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/kvm_para.h`
- Purpose: guest-side x86 KVM paravirtualization interface, especially hypercall entry helpers and async page-fault hooks.
- Key symbols/config: `KVM_HYPERCALL`, `kvm_hypercall0..4`, `kvm_sev_hypercall3`, guest-only APIs like `kvmclock_init()`, `kvm_para_available()`, `kvm_handle_async_pf()`, `kvm_spinlock_init()`. TDX guests route hypercalls through `tdx_kvm_hypercall()`.
- Dependencies/integration: uses `ALTERNATIVE()` to choose `vmcall` vs `vmmcall`; integrates with TDX, async PF static keying, paravirt spinlocks, and UAPI `asm/kvm_para.h`.
- Risks: calling convention is register-specific and architecture-sensitive; TDX path differs from normal VM{,M}CALL path; most facilities compile to stubs when `CONFIG_KVM_GUEST` is off.
- Study notes: this is consumer-side plumbing, not host KVM internals. The hypercall helpers encode the exact register ABI and are the most important part.
