# Research: sources/binutils-gdb/gdb/arch/aarch64-scalable-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-scalable-linux.h`
- Purpose: Linux-side constants for AArch64 scalable extensions and declaration of `sve_state_is_empty`.
- Important symbols: `SVCR_SM_BIT`, `SVCR_ZA_BIT`, `SVCR_BIT_MASK`, dummy SVE core-note size/VL constants.
- Dependencies/integration: used when interpreting core-file notes and SME/SVE mode bits.
- Risks: dummy core constants are format-sensitive; misuse would mis-detect empty state blobs.
- Study notes: header documents the convention that one of SVE/SSVE core dumps may be empty under SME.
