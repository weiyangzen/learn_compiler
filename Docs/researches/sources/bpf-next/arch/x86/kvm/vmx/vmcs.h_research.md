# Research: sources/bpf-next/arch/x86/kvm/vmx/vmcs.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs.h`
- Purpose: common VMCS utility/header for VMX code. Defines per-CPU current VMCS, cached host-state/control structures, and helpers for decoding interruption and VMCS field metadata.
- Important symbols: `struct vmcs_host_state`, `struct vmcs_controls_shadow`, `struct loaded_vmcs`; intr-info predicates like `is_nmi()`, `is_page_fault()`, `is_exception_with_error_code()`; VMCS field decoding helpers `vmcs_field_width()`, `vmcs_field_readonly()`, `vmcs_field_index()`.
- Dependencies/config: depends on VMX architectural encodings from `<asm/vmx.h>` and KVM capabilities.
- Integration role: shared substrate for both normal VMX execution and nested VMX emulation, especially for exit decoding and VMCS field introspection.
- Risks: these helpers are low-level and widely reused; incorrect field-width/index logic would corrupt generic VMREAD/VMWRITE emulation.
- Study notes: this is the common vocabulary used by `vmcs12.h`, nested VMX, and parts of TDX/VMX exit handling.
