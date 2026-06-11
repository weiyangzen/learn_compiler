# Research: sources/bpf-next/arch/microblaze/include/asm/mmu.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/mmu.h`
Purpose: low-level MicroBlaze MMU/TLB structure and bitfield definitions plus context type. It defines hardware `PTE` and `SEGREG` layouts, PP permission encodings, TLB entry masks/fields, `_tlbie/_tlbia`, and constants like `MICROBLAZE_TLB_SIZE` and `MICROBLAZE_LMB_TLB_ID`. ABI/tooling relevance is high because these bit definitions drive fault handlers and page-table encoding elsewhere.
