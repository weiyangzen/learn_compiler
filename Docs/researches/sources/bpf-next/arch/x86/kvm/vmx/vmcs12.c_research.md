# Research: sources/bpf-next/arch/x86/kvm/vmx/vmcs12.c

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs12.c`
- Purpose: builds the table mapping supported VMCS encodings to offsets in `struct vmcs12`, filtered by host VMX capability.
- Important symbols: `kvm_supported_vmcs12_field_offsets[]`; macros `FIELD`, `FIELD64`; `cpu_has_vmcs12_field()` gates optional fields; `nested_vmx_setup_vmcs12_fields()` materializes the runtime offset table in `vmcs12_field_offsets[]` and `nr_vmcs12_fields`.
- Dependencies/config: depends on `vmcs12.h`, VMX capability helpers such as `cpu_has_vmx_ept()`, `cpu_has_vmx_encls_vmexit()`, etc.
- Integration role: core runtime support for nested VMX VMREAD/VMWRITE emulation and save/restore of the emulated L1 VMCS.
- Risks: the offset table must stay synchronized with `struct vmcs12`; optional fields must match actual hardware-exposed capabilities or L1 will see inconsistent virtual VMX behavior.
- Study notes: read together with `vmcs12.h`; this file answers “which fields exist at runtime”, while the header defines “where the fields live”.
