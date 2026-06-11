# Research: sources/bpf-next/arch/x86/kvm/vmx/nested.c

Source group: `group-000942-5cc2cd8109a5`
Grouped report: `Docs/researches/groups/group-000942-5cc2cd8109a5_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/nested.c`

Purpose: core Intel VMX nested-virtualization implementation for KVM on x86. It emulates L1’s VMX instructions and state (`VMXON`, `VMPTRLD`, `VMLAUNCH`, `VMRESUME`, `VMREAD`, `VMWRITE`, `INVEPT`, `INVVPID`, `VMFUNC`), validates/merges L1’s `vmcs12` into hardware-facing `vmcs02`, reflects L2 VM-Exits back to L1, and supports migration/state save-restore of nested VMX state.

Important symbols/configuration:
- Module knobs: `enable_shadow_vmcs`, `warn_on_missed_cc`.
- Shadow VMCS support: `shadow_read_only_fields`, `shadow_read_write_fields`, `init_vmcs_shadow_fields()`, `copy_shadow_to_vmcs12()`, `copy_vmcs12_to_shadow()`, `nested_sync_vmcs12_to_shadow()`.
- Enlightened VMCS / Hyper-V path under `CONFIG_KVM_HYPERV`: `nested_vmx_handle_enlightened_vmptrld()`, `copy_enlightened_to_vmcs12()`, `copy_vmcs12_to_enlightened()`, `nested_release_evmcs()`.
- Nested entry/exit core: `nested_vmx_enter_non_root_mode()`, `prepare_vmcs02_early()`, `prepare_vmcs02()`, `__nested_vmx_vmexit()`, `prepare_vmcs12()`, `load_vmcs12_host_state()`, `nested_vmx_restore_host_state()`.
- Control/state validation: `nested_vmx_check_controls*()`, `nested_vmx_check_guest_state()`, `nested_vmx_check_host_state()`, `nested_vmx_check_eptp()`.
- Nested EPT/MMU: `nested_ept_init_mmu_context()`, `nested_ept_inject_page_fault()`, `nested_ept_new_eptp()`, `nested_ept_invalidate_addr()`.
- MSR handling: `nested_vmx_prepare_msr_bitmap()`, `nested_vmx_load_msr()`, `nested_vmx_store_msr()`, `vmx_set_vmx_msr()`, `vmx_get_vmx_msr()`.
- Event/exit routing: `vmx_check_nested_events()`, `nested_vmx_l0_wants_exit()`, `nested_vmx_l1_wants_exit()`, `nested_vmx_reflect_vmexit()`.
- Lifecycle/setup: `enter_vmx_operation()`, `free_nested()`, `nested_vmx_hardware_setup()`, `nested_vmx_hardware_unsetup()`, exported `vmx_nested_ops`.

Dependencies and integration role:
- Pulls in VMX/KVM internals from `x86.h`, `vmx.h`, `mmu.h`, `pmu.h`, `posted_intr.h`, `hyperv.h`, `sgx.h`, `smm.h`, `x86_ops.h`.
- Relies on VMCS helpers/macros (`vmcs_write*`, `vmcs_read*`, control bit helpers), KVM MMU APIs, vCPU register helpers, PMU/MSR emulation, LAPIC/APICv paths, Hyper-V eVMCS, and tracepoints.
- `nested_vmx_hardware_setup()` registers handlers into the shared VMX exit-dispatch table; `vmx_nested_ops` plugs the file into KVM’s generic nested-virtualization interface.

Risks:
- Very stateful code: correctness depends on keeping `vmcs01`, `vmcs02`, cached `vmcs12`, shadow VMCS, and optional eVMCS synchronized.
- Many architecture-specific corner cases: failed VM-entry, CR0/CR4 masks/shadows, PDPTR reloads, TLB/VPID/EPT interactions, APICv/posted interrupts, CET/BNDCFGS/EFER/PAT/MSR list semantics.
- Several paths intentionally defer or approximate hardware behavior (`warn_on_missed_cc`, software-emulated PML/preemption timer/VMFUNC/EPTP switching), so regressions can be subtle.
- Restore/migration flow is especially sensitive: `vmx_get_nested_state()`, `vmx_set_nested_state()`, `nested_vmx_check_restored_vmcs12()` must preserve an architecturally believable nested state across hosts.

Study notes:
- Read this file in phases: instruction emulation, validation, VMCS02 preparation, nested VM-Exit reflection, state save/restore.
- Track the three main state objects: L1 host VMCS (`vmcs01`), merged run-time VMCS (`vmcs02`), and L1-owned guest memory image (`vmcs12`), plus optional shadow/eVMCS mirrors.
- The split between “fail VM instruction now” vs. “allow apparent success then synthesize invalid-state VM-Exit” is fundamental and repeated throughout the file.
- Exit routing is two-tiered: first decide whether L0 must keep the exit, then whether L1 requested it.
