# Research: sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie-asm.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/dc232b/include/variant/tie-asm.h`
- Purpose: assembler save/restore for `dc232b` optional state.
- Important symbols/config: stores `ACCLO/ACCHI`, `M0..M3`, `SCOMPARE1`, and `THREADPTR`; uses classic `rsr/wsr` syntax and needs `2` scratch temporaries.
- Dependencies: Xtensa HAL save-area macros plus special/user register access instructions.
- Integration role: preserves variant-specific MAC16 and thread pointer state during low-level context transitions.
- Study note: no boolean register handling, matching the core header.
