# Research: sources/bpf-next/arch/x86/kvm/vmx/nested.h

Source group: `group-000942-5cc2cd8109a5`
Grouped report: `Docs/researches/groups/group-000942-5cc2cd8109a5_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/nested.h`

Purpose: nested-VMX public/private header for the VMX backend. It defines the nested-entry status enum, exports nested VMX entry/exit/state APIs, and centralizes many inline helpers for reading nested capabilities and interpreting `vmcs12` control bits.

Important symbols/configuration:
- `enum nvmx_vmentry_status`: distinguishes successful nested entry from VMFail, synthetic VM-Exit, and internal KVM error.
- Exported interfaces: `nested_vmx_enter_non_root_mode()`, `nested_vmx_reflect_vmexit()`, `__nested_vmx_vmexit()`, `vmx_leave_nested()`, `vmx_set_vmx_msr()`, `vmx_get_vmx_msr()`, `nested_vmx_check_restored_vmcs12()`, `nested_vmx_hardware_setup()`, `nested_vmx_hardware_unsetup()`, `nested_vmx_set_vmcs_shadowing_bitmap()`.
- Cached-state accessors: `get_vmcs12()`, `get_shadow_vmcs12()`, `vmx_has_valid_vmcs12()`.
- Capability/control helpers: `nested_cpu_has*()` family for primary/secondary exec controls, EPT/VPID/PML/APICv/shadow VMCS/VMFUNC/preemption timer.
- Guest/host state helpers: `nested_read_cr0()`, `nested_read_cr4()`, `nested_guest_cr0_valid()`, `nested_host_cr0_valid()`, `nested_cr4_valid()`, `fixed_bits_valid()`.
- Wrapper `nested_vmx_vmexit()` computes `VM_EXIT_INSTRUCTION_LEN` only when architecturally valid before delegating to `__nested_vmx_vmexit()`.

Dependencies and integration role:
- Depends on `hyperv.h`, `vmcs12.h`, `vmx.h`, and register-cache helpers.
- Acts as the contract between `nested.c` and the wider VMX/KVM code: other VMX code can query nested state/capabilities without duplicating control-bit decoding.

Risks:
- Many helpers encode architectural policy in compact inline form; misuse can silently produce wrong control validation or exit routing.
- `get_vmcs12()` / `get_shadow_vmcs12()` assume cached structures are authoritative and assert locking/refcount conditions, so callers must respect vCPU/KVM lifetime and locking.
- `vmx_has_valid_vmcs12()` treats eVMCS state as equivalent to a loaded `vmcs12`; callers must handle both backing models correctly.

Study notes:
- This header is the quickest map of nested VMX semantics in the subsystem: capability predicates, CR validation rules, and the top-level exported operations are all here.
- The `nested_cpu_has*()` helpers encode the distinction between primary and secondary controls, which is central to reading `nested.c` correctly.
- `nested_read_cr0()` / `nested_read_cr4()` are key to understanding why VMCS02 fields cannot always be treated as the value L2 “sees.”
