# Research: sources/bpf-next/mm/failslab.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/failslab.c`
Purpose: slab-allocation fault injection, parallel to page-allocation fault injection but targeted at `kmem_cache` users.

Important symbols/configuration:
- Static `failslab` state: `fault_attr`, `ignore_gfp_reclaim`, `cache_filter`.
- `should_failslab(struct kmem_cache *s, gfp_t gfpflags)` returns `-ENOMEM` or `0`, and is registered with `ALLOW_ERROR_INJECTION(..., ERRNO)`.
- Boot param: `failslab=...`.
- Debugfs knobs: `ignore-gfp-wait`, `cache-filter`.

Dependencies/integration:
- Uses `SLAB_FAILSLAB` cache flag when `cache_filter` is enabled.
- Skips bootstrap cache `kmem_cache` itself.
- Integrates with fault-injection framework and debugfs like `fail_page_alloc.c`.

Risks:
- Like page fault injection, it exempts `__GFP_NOFAIL` and optionally direct-reclaim allocations, so naive tests may not trigger failures where expected.
- Filter-by-cache behavior depends on caches opting into `SLAB_FAILSLAB`.

Study notes:
- Error semantics differ from `should_fail_alloc_page()`: returns errno-style `-ENOMEM`, not boolean.
- Small file, good entry point for kernel fault-injection conventions.
