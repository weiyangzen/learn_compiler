# Research: sources/bpf-next/arch/loongarch/include/asm/mmu_context.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/mmu_context.h`
- Purpose/keys: implements ASID versioning/allocation and switch/drop paths with helpers like `asid_valid()`, `get_new_mmu_context()`, `atomic_update_pgd_asid()`, `switch_mm_irqs_off()`, and `drop_mmu_context()`.
- Deps/role: depends on `cpu_data`, CSR accessors, `init_mm`, `invalid_pg_dir`, TLB flush helpers, IRQ save/restore, and mm cpumasks; it is the core MMU context-switch path for scheduling and TLB lifetime management.
- Risks/notes: ASID rollover handling is critical; ordering around CSR writes and flushes must remain exact or stale translations persist. `atomic_update_pgd_asid()` only writes `PGDL`, so study surrounding paging setup to confirm high-half handling elsewhere.
