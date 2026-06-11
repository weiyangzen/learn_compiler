# Research: sources/bpf-next/arch/x86/include/asm/extable_fixup_types.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/extable_fixup_types.h`
Defines the packed bit layout for x86 exception-table fixup metadata: low bits encode fixup `EX_TYPE_*`, mid bits encode register/flag selectors, high 16 bits hold a signed immediate. It integrates with asm extable annotations such as `EX_TYPE_EFAULT_REG`; the main risk is that sign extension and field placement are subtle, especially `EX_DATA_IMM_MASK`/`EX_DATA_IMM()` and composite constants like `EX_TYPE_UCOPY_LEN*`.
