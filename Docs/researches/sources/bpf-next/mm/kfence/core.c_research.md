# Research: sources/bpf-next/mm/kfence/core.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kfence/core.c`
- Purpose: KFENCE guarded allocator implementation, metadata/pool initialization, allocation sampling gate, free path, fault handling, debugfs stats, panic-time canary checking, and runtime enable/disable controls.
- Important symbols/config: globals `kfence_enabled`, `kfence_sample_interval`, `__kfence_pool`, `kfence_metadata`; module params `sample_interval`, `skip_covered_thresh`, `burst`, `deferrable`, `check_on_panic`; counters enum; static key `kfence_allocation_key`.
- Dependencies: arch hooks (`kfence_protect_page`, `arch_kfence_init_pool`), slab internals, memblock/page allocators, KCSAN/KASAN integration flags, debugfs, notifier chains, delayed work/timers, RCU.
- Integration role: allocator slow path `__kfence_alloc()` samples normal slab allocations into guarded objects; `__kfence_free()` transitions them to protected freed state; `kfence_handle_page_fault()` turns guard-page/user-after-free faults into reports via `kfence_report_error()`.
- Risks: concurrency is subtle. Metadata is protected per-object with raw spinlocks, freelist separately, and some checks are intentionally racy/best-effort. Page protection and unprotection must align with canary checks and report recursion concerns. Runtime late enablement/reboot/static-key toggling adds additional statefulness.
- Study notes: read in phases: pool/metadata init, guarded alloc/free mechanics, allocation gate timer, public API. `alloc_covered` is a counting Bloom filter that throttles repeatedly sampled identical allocation sites.
