# Research: sources/bpf-next/arch/mips/mm/tlb-funcs.S

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/tlb-funcs.S`
- Purpose: reserves executable space for synthesized TLB handlers and exports boundaries for runtime patching.
- Important symbols/config: `tlbmiss_handler_setup_pgd` starts as an infinite loop placeholder; `handle_tlbm`, `handle_tlbs`, and `handle_tlbl` are just `.space FASTPATH_SIZE * 4`.
- Dependencies/integration: `tlbex.c` fills these code regions at runtime and uses the exported end labels for bounds checking.
- Risks/study notes: this file is intentionally inert until `build_tlb_refill_handler()` runs. ABI-wise, symbol placement and reserved size are what matter.
