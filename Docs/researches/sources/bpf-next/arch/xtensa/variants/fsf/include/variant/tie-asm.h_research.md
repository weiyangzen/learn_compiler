# Research: sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie-asm.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/fsf/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for `fsf`.
- Important symbols/config: only `THREADPTR` is saved/restored; `XCHAL_NCP_NUM_ATMPS=1`.
- Integration role: optional architectural state is almost nonexistent, reflecting the core feature set.
- Study note: despite the core having `THREADPTR`, companion `tie.h` declares zero NCP save area, so this header is the noteworthy source of tension to verify elsewhere.
