# Research: sources/bpf-next/arch/sh/mm/tlb-pteaex.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/tlb-pteaex.c`
- Purpose: TLB load/flush backend for SH-X3 with PTE ASID extension register.
- Important symbols: `__update_tlb()` writes `MMU_PTEH`, `MMU_PTEAEX`, optional `MMU_PTEA`, then `MMU_PTEL`; `local_flush_tlb_one/all()` target split address arrays.
- Dependencies/integration: selected by `CONFIG_CPU_HAS_PTEAEX`; integrates with extended TLB mode.
- Risks/study notes: ASID handling differs materially from SH3/SH4 backends; code assumes direct register programming is done uncached for flush paths.
