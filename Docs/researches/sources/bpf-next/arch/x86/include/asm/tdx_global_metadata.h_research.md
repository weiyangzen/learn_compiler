# Research: sources/bpf-next/arch/x86/include/asm/tdx_global_metadata.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/tdx_global_metadata.h`
- Auto-generated TDX system metadata structs describing module/system capabilities (`tdx_sys_info*` family).
- Integration is host TDX initialization/introspection. Risk: generated ABI-like layout should be treated as externally defined metadata schema, not hand-edited kernel structure design.
