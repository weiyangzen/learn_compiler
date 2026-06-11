# Research: sources/bpf-next/arch/powerpc/include/asm/exception-64e.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/exception-64e.h`
Purpose: low-level Book3E 64-bit exception/TLB-miss assembly definitions. It documents SPRG/PACA usage and provides reusable prolog/epilog macros for nested fault handling.
Key symbols/config: exception save offsets `EX_*`, TLB miss frame layout `EX_TLB_*`, `START_EXCEPTION`, `TLB_MISS_PROLOG`, `TLB_MISS_EPILOG_*`, `SET_IVOR`, `RFI_TO_KERNEL/USER`, `interrupt_base_book3e`.
Integration/risk/study: This is highly assembly/ABI sensitive. The comments about re-entrancy and limited SPRG availability are the main architectural rationale to understand.
