# Research: sources/bpf-next/arch/arm64/include/asm/asm-extable.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm-extable.h`
- Purpose: Assembly/C macros for populating arm64 exception tables with typed fixup metadata.
- Important symbols/config: exception types `EX_TYPE_*`, `EX_DATA_*` field encodings, `__ASM_EXTABLE_RAW`, `_ASM_EXTABLE_UACCESS*`, `_ASM_EXTABLE_LOAD_UNALIGNED_ZEROPAD`, and assembler helper macros. Dependencies include GPR-number encoding support and `__ex_table` section format. Study note: arm64 extable entries carry richer typed data than plain `(fault,fixup)` pairs, which downstream fault handlers interpret.
