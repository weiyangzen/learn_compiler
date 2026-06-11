# Research: sources/bpf-next/arch/powerpc/platforms/ps3/htab.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/htab.c`
Purpose: PS3 hash-page-table backend over LV1 hypercalls, installing `mmu_hash_ops` for insert/update/invalidate/clear. Important functions are `ps3_hpte_insert()`, `ps3_hpte_updatepp()`, `ps3_hpte_invalidate()`, `ps3_hpte_clear()`, and `ps3_hpte_init()`.

Dependencies/integration: depends on LV1 HTAB primitives, PS3 physical-to-LPAR translation, and kexec shutdown hooks in `mm.c`. Risks are explicit: `ps3_hpte_remove()` and bolted-PP updates are unimplemented, and permission updates degrade to invalidate-and-reinsert because the firmware read path omits enough state.
