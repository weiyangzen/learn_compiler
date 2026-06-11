# Research: sources/bpf-next/arch/x86/kvm/vmx/vmcs12.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs12.h`
- Purpose: defines KVM’s emulated nested-VMX control structure `struct vmcs12`, plus helpers to locate/read/write fields generically.
- Important symbols: `struct vmcs12`, `VMCS12_REVISION`, `VMCS12_SIZE`, `vmx_check_vmcs12_offsets()`, `get_vmcs12_field_offset()`, `vmcs12_read_any()`, `vmcs12_write_any()`.
- Dependencies/config: depends on `vmcs.h` for field-width decoding and uses compile-time offset assertions for migration ABI stability.
- Integration role: stable userspace/live-migration ABI for nested VMX state and the in-memory model that L1 manipulates via virtual VMREAD/VMWRITE.
- Risks: comments explicitly forbid changing existing field layout; this is migration-sensitive ABI. Generic read/write helpers trust the field-width metadata and computed offsets.
- Study notes: the offset checker is a key signal that layout compatibility is a hard constraint, not just an implementation detail.
