# Research: sources/bpf-next/arch/x86/kvm/vmx/tdx.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/tdx.h`
- Purpose: TDX VMX header exposing state structs, inline metadata/TDVPS accessors, and config-dependent stubs.
- Important symbols: `enum kvm_tdx_state`, `enum vcpu_tdx_state`, `struct kvm_tdx`, `struct vcpu_tdx`; `td_tdcs_exec_read64()`; macro-generated `td_vmcs_read/write*`, `td_management_*`, `td_state_non_arch_*` accessors from `TDX_BUILD_TDVPS_ACCESSORS`.
- Dependencies/config: depends on `tdx_arch.h`, `tdx_errno.h`, and `common.h` when `CONFIG_KVM_INTEL_TDX` is enabled; otherwise provides minimal dummy types/functions.
- Integration role: defines the private VM/vCPU extension objects stored behind generic `struct kvm` / `struct kvm_vcpu` and centralizes SEAMCALL field access idioms.
- Risks: accessors warn but mostly return zero on read failure, so callers must already treat failures as exceptional; macro-generated APIs are tightly coupled to TDX metadata encoding.
- Study notes: read this before `tdx.c`; it establishes the object model and the TDVPS/VMCS accessor pattern used everywhere.
