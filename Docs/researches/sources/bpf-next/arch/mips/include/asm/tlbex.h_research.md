# Research: sources/bpf-next/arch/mips/include/asm/tlbex.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/tlbex.h`
- Interface for runtime construction of TLB refill/exception handlers using the MIPS micro-assembler (`uasm`).
- Important symbols: `enum tlb_write_entry`, builder functions such as `build_get_ptep`, `build_update_entries`, `build_tlb_write_entry`, `build_tlb_refill_handler`, plus exported handler bounds like `handle_tlbl_end[]`.
- Risks/study notes: generated exception code is instruction-encoding sensitive; this header sits at the boundary between MM code and dynamic trap-handler synthesis.
