# Research: sources/bpf-next/virt/kvm/pfncache.c

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/pfncache.c`
Implements `gfn_to_pfn_cache`, a cache for GPA/HVA to PFN plus optional kernel mapping, with MMU notifier-driven invalidation. Core operations are invalidate-start scanning (`gfn_to_pfn_cache_invalidate_start()`), validation (`kvm_gpc_check()`), refresh/activation (`kvm_gpc_refresh()`, `kvm_gpc_activate()`, `kvm_gpc_activate_hva()`), and teardown (`kvm_gpc_deactivate()`).

The design tracks both address translation state (`gpa`, `uhva`, `generation`, `memslot`) and resolved PFN/mapping state (`pfn`, `khva`, `valid`, `active`), protected by `gpc->lock` plus a higher-level `refresh_lock`. It integrates directly with `kvm_main.c` MMU invalidation sequencing through `mn_active_invalidate_count` and `mmu_invalidate_seq`.

Risk/study notes: refresh intentionally drops locks while doing GUP/kmap/memremap and must then detect notifier races with `mmu_notifier_retry_cache()`; only single-page spans are valid; activation order matters because the cache must be on `kvm->gpc_list` before a PFN mapping becomes valid.
