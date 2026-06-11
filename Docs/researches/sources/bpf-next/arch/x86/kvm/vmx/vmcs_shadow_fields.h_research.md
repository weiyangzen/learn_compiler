# Research: sources/bpf-next/arch/x86/kvm/vmx/vmcs_shadow_fields.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmcs_shadow_fields.h`
- Purpose: declarative list of VMCS12 fields that are shadowed between L0 and L1, with RW/RO classification driven by macro inclusion.
- Important symbols: `SHADOW_FIELD_RW(...)` and `SHADOW_FIELD_RO(...)` invocations grouped by field width; comments explain why some VMX-instruction-result fields are intentionally not shadowed.
- Dependencies/config: intended for multiple inclusion under different macro definitions.
- Integration role: central source of truth for shadowed nested VMCS fields, likely consumed by code generators/macros elsewhere in VMX nested code.
- Risks: adding/removing fields has behavioral consequences beyond the list itself because sync logic assumes these sets; comments call this out explicitly.
- Study notes: the file is policy, not code flow. The comments are the main value: shadowing excludes fields touched by L0 VMX instruction emulation.
