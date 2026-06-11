# Research: sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie-asm.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/de212/include/variant/tie-asm.h`
- Purpose: assembler save/restore for `de212` optional non-CP state.
- Important symbols/config: only MAC16 accumulators plus `SCOMPARE1` and `M0..M3` are handled; no threadptr/boolean logic; one scratch temporary required.
- Integration role: context-preservation glue for a minimal optional-state set.
- Study note: ordering stores `SCOMPARE1` before `M0..M3`, which matches `tie.h` metadata.
