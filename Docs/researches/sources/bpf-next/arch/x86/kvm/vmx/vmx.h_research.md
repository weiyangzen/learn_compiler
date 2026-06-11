# Research: sources/bpf-next/arch/x86/kvm/vmx/vmx.h

Source group: `group-000945-16707e0207b0`
Grouped report: `Docs/researches/groups/group-000945-16707e0207b0_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmx.h`
Purpose: primary VMX/KVM internal header for x86. It defines per-vCPU/per-VM state containers, nested-VMX bookkeeping, VMX control bit requirements, MSR-bitmap helpers, VMCS control-shadow helpers, and a large portion of the VMX-facing function surface used by the rest of KVM.

Important symbols/configuration:
- `struct vcpu_vmx`: main VMX private extension of `struct kvm_vcpu`; carries VMCS state (`vmcs01`, `loaded_vmcs`), MSR autoload/store state, real-mode cache, segment cache, nested VMX state, PML page, PT/LBR descriptors, and feature MSR mirrors.
- `struct nested_vmx`: dense nested-virtualization state, including `vmxon`, `current_vmptr`, cached `vmcs12`/shadow VMCS, GPA->HVA caches, `vmcs02`, pinned maps for APIC/PI pages, nested preemption timer, MSR snapshots for nested entry, VPIDs, SMM snapshot, and optional Hyper-V enlightened VMCS pointers under `CONFIG_KVM_HYPERV`.
- `struct kvm_vmx`: per-VM container with TSS address, EPT identity-map state, and posted-interrupt descriptor table.
- Control-bit policy macros: `KVM_REQUIRED_*` and `KVM_OPTIONAL_*` encode what VM-entry, VM-exit, pin-based, primary/secondary/tertiary exec controls KVM expects or may use. `CONFIG_X86_64` changes required entry/exit/primary controls.
- `BUILD_CONTROLS_SHADOW(...)`: generates cached setters/getters for VMCS control fields, writing hardware only on change.
- MSR bitmap helpers from `BUILD_VMX_MSR_BITMAP_HELPERS(...)` centralize layout knowledge for low/high MSR read/write interception ranges.
- Lazy cache mask `VMX_REGS_LAZY_LOAD_SET` documents which vCPU registers/exit info are fetched on demand rather than immediately after VM-Exit.

Dependencies/integration:
- Pulls in core KVM types plus VMX-specific headers: `capabilities.h`, `vmcs.h`, `vmx_ops.h`, `pmu_intel.h`, `run_flags.h`, `common.h`, MMU/CPUID/cache-reg support, Intel PT/LBR, posted interrupts.
- Inline helpers depend heavily on VMCS accessors from `vmx_ops.h` and on KVM register-availability tracking (`kvm_register_test_and_mark_available`).
- Exposes prototypes consumed by execution, MMU, PMU, nested VMX, APICv, and TDX-adjacent code.

Risks:
- Nested state is large and partially lazy (`need_vmcs12_to_shadow_sync`, `dirty_vmcs12`, `need_sync_vmcs02_to_vmcs12_rare`), so correctness depends on disciplined sync points.
- Feature gating is split across global booleans (`enable_ept`, `enable_unrestricted_guest`, `enable_ipiv`) and control shadows; mismatches can create subtle guest-state validity or intercept bugs.
- MSR bitmap helpers intentionally default unsupported MSRs to “intercept”; changing layout assumptions would be high risk.
- Host-owned debugctl bits are masked/merged manually; misuse can corrupt host/guest debug state separation.

Study notes:
- Read this as the VMX data model first: `vcpu_vmx` + `nested_vmx` explain most runtime state.
- The required/optional control macros are the clearest summary of which VMX features KVM depends on versus opportunistically uses.
- `vmx_get_exit_qual()` and `vmx_get_intr_info()` are good examples of the lazy register-cache pattern.
