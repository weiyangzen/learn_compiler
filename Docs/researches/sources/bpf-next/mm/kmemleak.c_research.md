# Research: sources/bpf-next/mm/kmemleak.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmemleak.c`
Purpose: kernel memory leak detector runtime. It tracks allocations as `kmemleak_object` metadata, scans reachable memory for pointers, and reports older still-unreferenced objects through debugfs and kernel logs.

Important symbols/configuration:
- `struct kmemleak_object`: core metadata, including `flags`, `use_count`, `pointer`, `size`, `min_count`, `count`, `checksum`, stack depot handle, optional scan subranges, creator task info.
- Global stores: `object_list`, `gray_list`, three RB trees (`object_tree_root`, `_phys_`, `_percpu_`), `mem_pool`, `object_cache`, `scan_area_cache`.
- Locking model is central and documented at top: `scan_mutex`, global `kmemleak_lock`, per-object `object->lock`, plus RCU for traversal/lifetime.
- Tuning constants: `MSECS_MIN_AGE`, `SECS_FIRST_SCAN`, `SECS_SCAN_WAIT`, `MAX_SCAN_SIZE`, `MAX_TRACE`.
- User-visible controls: module param `verbose`; debugfs file `/sys/kernel/debug/kmemleak` accepts `off`, `stack=on/off`, `scan`, `scan=on/off/N`, `clear`, `dump=ADDR`.

Dependencies:
- Heavy use of core kernel infra: RCU, raw spinlocks, kthreads, debugfs/seq_file, stack depot, CRC32, KASAN/KCSAN helpers, percpu, page/zone iteration, task stack walking, memblock.
- Exported APIs integrate with allocators and subsystems: `kmemleak_alloc/free`, `_percpu`, `_phys`, `_vmalloc`, `ignore`, `not_leak`, `scan_area`, `no_scan`, `update_trace`.

Integration role:
- Allocation/free hooks create/remove metadata in RB trees and the master list.
- `kmemleak_scan()` drives mark-and-scan style reachability: whiten/reset counts, seed gray objects, scan percpu/struct page/task stacks, transitively scan reachable objects, checksum modified white objects, then report unreached white objects.
- `kmemleak_init()` pre-registers core data/BSS/ro_after_init sections as roots; `late_initcall` creates debugfs interface and optional scan thread.
- Disable path is irreversible and can defer cleanup via workqueue to avoid unsafe teardown.

Risks:
- Concurrency is subtle: object lifetime relies on `use_count` + RCU + deletion states; misuse would cause use-after-free or missed deletes.
- Scanning is explicitly racy in some phases for performance; false negatives/positives are possible and deferred to later scans.
- Alias handling logs warnings for pointers into object interiors; overlapping inserts are fatal and disable kmemleak.
- Partial-free splitting assumes early boot constraints and may be fragile outside intended bootmem cases.
- Physical/percpu handling has special address ranges and scan paths; bugs there would skew leak reachability.

Study notes:
- Read the lifecycle in order: `__alloc_object` -> `__link_object` -> `__delete_object`/`put_object`.
- The color model is encoded through `count` and `min_count`, not an enum.
- `kmemleak_cond_resched()` is worth studying: it preserves object safety across reschedule points during RCU iteration.
- Reporting gates on age (`jiffies_min_age`) and one-time `OBJECT_REPORTED`; `clear` repaints reported leaks gray rather than black to keep future scans useful.
