# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/vmx.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/vmx.c`
- Purpose: nested VMX support layer for EPT initialization, VMXON/VMCS setup, optional enlightened VMCS enablement, and per-vCPU VMX scratch-page allocation.
- Important symbols/config: `vm_enable_ept()`, `vcpu_alloc_vmx()`, `prepare_for_vmx_operation()`, `load_vmcs()`, `prepare_vmcs()`, `ept_1g_pages_supported()`, `kvm_cpu_has_ept()`, `prepare_virtualize_apic_accesses()`, globals `enable_evmcs`, `current_evmcs`, `current_vp_assist`.
- Dependencies/integration/risk/study notes: depends on x86 processor helpers, Hyper-V assist structures, and direct VMX MSR/VMCS operations. Risks include strict MSR/control-bit legality, only 4-level EPT support, and heavy dependence on the current host execution state when cloning host fields into guest/host VMCS state. Study control-field initialization and EPTP composition first.
