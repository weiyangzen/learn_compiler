# Research: sources/bpf-next/arch/powerpc/mm/book3s64/hash_native.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/hash_native.c`
Provides the native backend for hash-page-table operations used by `mmu_hash_ops`. It covers TLB invalidation encoding (`___tlbie`, `__tlbie`, `__tlbiel`, `fixup_tlbie_vpn`, `tlbie`), HPTE locking (`native_lock_hpte`), HPTE lifecycle (`native_hpte_insert/remove/updatepp/invalidate/find`), bolted mapping updates/removal, THP invalidation, full-table clearing for kexec, and batched flushes in `native_flush_hash_range()`. Integration is direct with `hash_utils.c` via `hpte_init_native()`; biggest risks are concurrency and ordering, especially around lockless hardware reads, architecture-version-specific TLBIE forms, and the requirement to invalidate TLBs even when hash buckets are “evicted” rather than strictly unmapped.
