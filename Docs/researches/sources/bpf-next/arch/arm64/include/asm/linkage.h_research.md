# Research: sources/bpf-next/arch/arm64/include/asm/linkage.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/linkage.h`
- Purpose: arm64 assembly linkage policy, especially function alignment and BTI landing-pad insertion.
- Key symbols/config: `__ALIGN`, `__ALIGN_STR`, and overrides of `SYM_FUNC_START*` / `SYM_TYPED_FUNC_START` to prepend `bti c`.
- Integration/risk/study: depends on `assembler.h` in assembly mode; this is security/toolchain glue, and it assumes all PCS-conformant entry points should expose a BTI-compatible landing pad.
