# Research: sources/bpf-next/arch/xtensa/include/asm/core.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/core.h`
Purpose: normalizes variant-provided core capability macros and derives shared ABI/layout constants.
Key pieces: defaulting absent `XCHAL_*` flags to zero; `USER_SUPPORT_WINDOWED`/`SUPPORT_WINDOWED`; `XTENSA_STACK_ALIGNMENT`; synthesized `XCHAL_HW_MIN_VERSION`.
Integration/risk/study: this header is foundational for configuration portability across generated variants.
