# Research: sources/bpf-next/arch/arm/mm/proc-mohawk.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-mohawk.S`
- Purpose: Marvell PJ1/Mohawk MMU backend, blending ARM926-like flow with L2-cached page-table handling and extended suspend state.
- Key symbols/config: `cpu_mohawk_switch_mm` ORs `0x18` into TTBR to cache page tables in L2, `cpu_mohawk_do_suspend/resume` saves six CP registers, and `__mohawk_setup` writes CP access control.
- Dependencies/integration: Uses standard ARMv3 PTE encoding, `v4wbi_tlb_fns`, `v4wb_user_fns`, `mohawk_cache_fns`, and `legacy_pabort`.
- Risks/study notes: The L2-cached TTBR convention is architecture-specific and central to correctness/performance. Unlike many siblings, this file assumes MMU paths unconditionally in `switch_mm`.
