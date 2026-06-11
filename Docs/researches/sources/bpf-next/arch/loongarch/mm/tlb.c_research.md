# Research: sources/bpf-next/arch/loongarch/mm/tlb.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/tlb.c`
- Purpose: software TLB management, page/range flushes, huge-page updates, page-table-walker CSR setup, and exception vector installation.
- Important symbols: `local_flush_tlb_*()` family, `__update_tlb()`, `setup_ptwalker()`, `setup_tlb_handler()`, and `tlb_init()`.
- Dependencies/integration: depends on MMU context/ASID helpers, huge-page encoding via `pmd_to_entrylo()`, exception vectors from `tlbex.S`, and CPU feature `cpu_has_ptw`.
- Risks: range-flush heuristics choose between per-entry invalidation and ASID/context drop; `__update_tlb()` skips work entirely when PTW is available; NUMA secondary-CPU exception-vector setup allocates per-CPU handler copies conditionally.
- Study notes: this file is the high-level control plane, while `tlbex.S` is the trap-path data plane.
