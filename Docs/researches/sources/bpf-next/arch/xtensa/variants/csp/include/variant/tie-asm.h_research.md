# Research: sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie-asm.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/csp/include/variant/tie-asm.h`
- Purpose: assembler save/restore macros for non-coprocessor optional/TIE state on `csp`.
- Important symbols/config: `xchal_ncp_store`/`xchal_ncp_load` cover `THREADPTR`, `ACCLO/ACCHI`, `BR`, `SCOMPARE1`, `M0..M3`; selection masks support option/TIE, compiler-use, and ABI categories; `XCHAL_NCP_NUM_ATMPS=1`.
- Dependencies: requires surrounding Xtensa HAL save-area macros (`xchal_sa_start`, `xchal_sa_align`) and assembler support for `rur/wur`, `rsr/wsr`.
- Integration role: part of context-switch, exception, or signal-save machinery that must preserve variant-specific architectural state.
- Study note: the macro ordering matches `tie.h` save-area metadata and reflects this variant’s boolean/threadptr/MAC16 features.
