# Research: sources/bpf-next/arch/x86/include/uapi/asm/kvm.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm.h`
Purpose: main x86 KVM UAPI header, spanning register state, interrupt chips, CPUID/MSR interfaces, debug/fpu/xsave state, nested virtualization, Xen-on-KVM, SEV/SNP, TDX, and many x86-specific capabilities. Important symbols: `struct kvm_regs/sregs/xsave/vcpu_events`, `KVM_XEN_*`, `enum sev_cmd_id`, `struct kvm_nested_state`, `enum kvm_tdx_cmd_id`, numerous quirk/feature flags. Dependencies/integration: definitive ioctl ABI for userspace VMMs on x86, interfacing with both generic KVM core and vendor-specific virtualization/encryption extensions. Risks/study notes: high ABI surface with many flexible arrays and config-style flags; pay attention to reserved fields, size negotiation, and capability-gated subsets.
