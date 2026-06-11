# Research: sources/bpf-next/arch/xtensa/include/asm/coprocessor.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/coprocessor.h`
Purpose: coprocessor/save-area metadata and save/load macros for optional Xtensa coprocessor/register files.
Key pieces: assembly macros `save_xtregs_*`/`load_xtregs_*`; generated struct types `xtregs_opt_t`, `xtregs_user_t`, `xtregs_cp0..7_t`; feature macros based on `XCHAL_CP_MASK`.
Integration/risk/study: heavily driven by variant-generated TIE metadata; this is a hardware-ABI bridge more than ordinary kernel logic.
