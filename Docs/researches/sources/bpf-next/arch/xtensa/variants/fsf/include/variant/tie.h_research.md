# Research: sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie.h`
- Purpose: optional/TIE save-area metadata for `fsf`.
- Important symbols/config: no coprocessors, `XCHAL_NCP_SA_SIZE=0`, `XCHAL_TOTAL_SA_SIZE=0`, and all save-area list macros empty.
- Integration role: tells tooling there is no preserved optional/TIE state.
- Risks/study notes: this conflicts with `tie-asm.h`, which does save `THREADPTR`; that mismatch is the main issue worth investigating if this variant is actively used.
