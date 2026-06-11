## `sources/bpf-next/mm/kasan/report.c`
- Purpose: common KASAN report entrypoints and formatting shared across modes; owns report suppression, one-shot vs multi-shot behavior, panic policy, and high-level report assembly.
- Important symbols/config: `kasan_flags`, `KASAN_BIT_REPORTED`, `KASAN_BIT_MULTI_SHOT`, boot params `kasan.fault=` and `kasan_multi_shot`; KUnit hooks `kasan_save_enable_multi_shot()`, `kasan_kunit_test_suite_start/end()`.
- Dependencies: mode hooks from `kasan.h` such as `kasan_find_first_bad_addr()`, `kasan_get_alloc_size()`, `kasan_complete_mode_report_info()`, `kasan_metadata_fetch_row()`, `kasan_print_tags()`; slab internals via `../slab.h`; tracing via `trace_error_report_end`.
- Integration role: `kasan_report_invalid_free()`, `kasan_report()`, and `kasan_report_async()` are the externally used reporting entrypoints; `complete_report_info()` populates cache/object/alloc metadata before `print_report()`.
- Risks: report path deliberately disables tracing/lockdep and suppresses KASAN recursion; mode-specific behavior must match suppression rules (`report_suppressed_sw()` only applies to software modes). `kasan_non_canonical_hook()` is heuristic and only decodes probable original addresses.
- Study notes: follow `start_report()` -> fill `kasan_report_info` -> `complete_report_info()` -> `print_report()` -> `end_report()`. Address description mixes slab, stack, vmalloc, module/global, and physical page provenance.

## `sources/bpf-next/mm/kasan/report_generic.c`
- Purpose: generic shadow-byte KASAN report helpers and compiler ABI report shims for classic ASan-style instrumentation.
- Important symbols/config: `kasan_find_first_bad_addr()`, `kasan_get_alloc_size()`, `get_shadow_bug_type()`, `kasan_complete_mode_report_info()`, `kasan_metadata_fetch_row()`, `kasan_print_aux_stacks()`, `kasan_print_address_stack_frame()`.
- Dependencies: shadow mapping helpers (`kasan_mem_to_shadow()`), slab alloc/free metadata, stack depot, optional `CONFIG_KASAN_STACK`.
- Integration role: common reporter calls into this file to classify bug type from shadow bytes, recover alloc/free stack info, dump shadow rows, and decode current-task stack frame metadata. Also exports `__asan_report_load/store*_noabort` and `__asan_report_*_n_noabort`.
- Risks: bug classification is shadow-state driven and comments acknowledge races can surface ambiguous “out-of-bounds”; stack frame parsing trusts encoded frame description strings and logs internal errors on malformed data.
- Study notes: generic mode distinguishes slab/global/stack/vmalloc/use-after-free by exact shadow marker constants. The exported `__asan_*` functions are ABI-relevant compiler callbacks.

## `sources/bpf-next/mm/kasan/report_hw_tags.c`
- Purpose: hardware tag-based KASAN reporting primitives for first-bad-address resolution, alloc-size inference, metadata row fetch, and tag printing.
- Important symbols/config: `kasan_find_first_bad_addr()` returns the reset-tag access address directly; `kasan_get_alloc_size()` walks hardware memory tags; `kasan_print_tags()` prints pointer vs memory tag.
- Dependencies: hardware tag accessors like `hw_get_mem_tag()`, shared report constants such as `KASAN_TAG_INVALID`, `META_BYTES_PER_ROW`.
- Integration role: plugs into common `report.c` through the mode hook API; keeps generic shadow assumptions out of MTE/hardware-tag mode.
- Risks: alloc-size inference stops at first invalid tag and returns `0` for freed objects, so higher layers must fall back to cache object size. No bug-type classification logic lives here.
- Study notes: unlike generic/sw-tags, metadata rows are synthesized by sampling memory tags per granule, not by copying a contiguous shadow region.

## `sources/bpf-next/mm/kasan/report_sw_tags.c`
- Purpose: software tag-based KASAN reporting helpers for tag mismatch localization, alloc-size inference, metadata row fetch, and minimal stack ownership reporting.
- Important symbols/config: `kasan_find_first_bad_addr()` walks granules until shadow tag differs from pointer tag; `kasan_get_alloc_size()` treats `KASAN_TAG_INVALID` as end-of-object/freed marker.
- Dependencies: tag helpers `get_tag()`, `kasan_reset_tag()`, `kasan_mem_to_shadow()`, slab metadata, optional `CONFIG_KASAN_STACK`.
- Integration role: mode backend for common report code; exposes `kasan_print_tags()` and a reduced `kasan_print_address_stack_frame()` compared with generic mode.
- Risks: stack reporting is intentionally shallow in this mode, so diagnosis is less rich than generic KASAN. Freed-object size inference has the same zero/fallback pattern as other modes.
- Study notes: this file is small because more complex tag-mode classification happens in `report_tags.c`, not here.

## `sources/bpf-next/mm/kasan/report_tags.c`
- Purpose: common reporting logic for tag-based KASAN modes, mainly reconstructing probable alloc/free history from the tag-mode stack ring.
- Important symbols/config: external `stack_ring`, `get_common_bug_type()`, `kasan_complete_mode_report_info()`.
- Dependencies: `stack_ring` lifecycle from `tags.c`, atomic position counter, rwlock coordination, tag helpers `kasan_reset_tag()`/`get_tag()`.
- Integration role: fills `alloc_track`, `free_track`, and default `bug_type` for software/hardware tag modes when common report assembly calls mode completion.
- Risks: explicitly best-effort. Ring entries can be overwritten, reused object slots can alias by tag and size, and the first relevant free/alloc found biases classification toward UAF vs OOB.
- Study notes: matching key is untagged object pointer + access tag + cache object size. If no ring evidence is found, reporting falls back to generic “invalid-access” or overflow detection.

## `sources/bpf-next/mm/kasan/shadow.c`
- Purpose: common runtime for generic and software-tag KASAN shadow management, instrumented memcpy/memmove/memset wrappers, poisoning/unpoisoning, and vmalloc/module shadow population.
- Important symbols/config: exported checks `__kasan_check_read/write`, compiler ABI shims `__asan_mem*`, optional `__hwasan_mem*` aliases for SW tags, `kasan_poison()`, `kasan_unpoison()`, memory hotplug notifier, `CONFIG_KASAN_VMALLOC` split paths.
- Dependencies: `kasan_check_range()`, tag helpers, page-table manipulation (`apply_to_page_range`, `pte` install/clear), vmalloc, memblock/NUMA, cache/TLB flush APIs.
- Integration role: central shadow-memory mutator used by allocators and vmalloc/module management; also participates in runtime safety by wrapping raw memory intrinsics when compiler support/config requires it.
- Risks: many alignment assumptions are guarded by `WARN_ON`; vmalloc shadow population/release has nontrivial concurrency and ordering requirements, especially around visibility of unpoisoned shadow before published mappings.
- Study notes: split the file mentally into three areas: checked memory intrinsics, poison/unpoison primitives, and shadow mapping for hotplug/vmalloc/modules. `CONFIG_UML` and `CONFIG_KASAN_VMALLOC` substantially change behavior.

## `sources/bpf-next/mm/kasan/sw_tags.c`
- Purpose: core software tag-based KASAN runtime: tag generation, range checking, byte accessibility tests, compiler ABI hooks, and tag-mismatch escalation.
- Important symbols/config: per-CPU `prng_state`, `kasan_init_sw_tags()`, `kasan_random_tag()`, `kasan_check_range()`, `kasan_byte_accessible()`, exported `__hwasan_load/store*`, `__hwasan_tag_memory()`, `kasan_tag_mismatch()`.
- Dependencies: tag helpers and shadow access, shared reporting via `kasan_report()`, stack-collection initialization via `kasan_init_tags()`.
- Integration role: this is the enforcement side for software tag mode; compiler-inserted HWASan-style callbacks land here, then delegate to shared reporting on mismatch.
- Risks: tag RNG is intentionally weak/non-atomic; comments frame this as acceptable probabilistic detection, not hard security. `KASAN_TAG_KERNEL` accesses are exempt to avoid false positives from `kmap`-style pointer tag loss.
- Study notes: overflow is detected both by pointer wrap (`addr + size < addr`) and by per-granule shadow tag mismatch. The return contract is inverted around reporting: failed checks return `!kasan_report(...)`.

## `sources/bpf-next/mm/kasan/tags.c`
- Purpose: common tag-mode infrastructure for optional alloc/free stack collection and stack-ring storage.
- Important symbols/config: boot params `kasan.stacktrace=` and `kasan.stack_ring_size=`, static key `kasan_flag_stacktrace`, global `stack_ring`, `kasan_init_tags()`, `kasan_save_alloc_info()`, `kasan_save_free_info()`.
- Dependencies: static branches, memblock allocation, stack depot, atomic ring index, rwlock synchronization with report-side walkers.
- Integration role: producers of tag-mode history used later by `report_tags.c`; also controls whether stack collection is enabled at all.
- Risks: ring insertion is lock-coordinated but still lossy by design; entries can be overwritten, and `STACK_RING_BUSY_PTR` is used as an in-place busy marker, so correctness depends on careful cmpxchg sequencing.
- Study notes: `save_stack_info()` stores size, stack handle, free/alloc bit, and pointer/tag identity into a circular buffer. If memblock allocation of the ring fails, stack collection is disabled.

## `sources/bpf-next/mm/kfence/Makefile`
- Purpose: build rules for KFENCE core, report path, and optional KUnit tests.
- Important symbols/config: `obj-y := core.o report.o`; `obj-$(CONFIG_KFENCE_KUNIT_TEST) += kfence_test.o`; `CFLAGS_kfence_test.o := -fno-omit-frame-pointer -fno-optimize-sibling-calls`.
- Dependencies: KUnit test stack traces need preserved frame chains and call sites, hence custom CFLAGS.
- Integration role: ensures only core/report are always built, while tests are config-gated.
- Risks: test expectations depend on symbolized stack traces, so removing these CFLAGS would likely break report-matching logic.
- Study notes: `CONTEXT_ANALYSIS := y` appears repository/build-system specific; visible effect in this snippet is just metadata, not kernel logic.

## `sources/bpf-next/mm/kfence/core.c`
- Purpose: KFENCE guarded allocator implementation, metadata/pool initialization, allocation sampling gate, free path, fault handling, debugfs stats, panic-time canary checking, and runtime enable/disable controls.
- Important symbols/config: globals `kfence_enabled`, `kfence_sample_interval`, `__kfence_pool`, `kfence_metadata`; module params `sample_interval`, `skip_covered_thresh`, `burst`, `deferrable`, `check_on_panic`; counters enum; static key `kfence_allocation_key`.
- Dependencies: arch hooks (`kfence_protect_page`, `arch_kfence_init_pool`), slab internals, memblock/page allocators, KCSAN/KASAN integration flags, debugfs, notifier chains, delayed work/timers, RCU.
- Integration role: allocator slow path `__kfence_alloc()` samples normal slab allocations into guarded objects; `__kfence_free()` transitions them to protected freed state; `kfence_handle_page_fault()` turns guard-page/user-after-free faults into reports via `kfence_report_error()`.
- Risks: concurrency is subtle. Metadata is protected per-object with raw spinlocks, freelist separately, and some checks are intentionally racy/best-effort. Page protection and unprotection must align with canary checks and report recursion concerns. Runtime late enablement/reboot/static-key toggling adds additional statefulness.
- Study notes: read in phases: pool/metadata init, guarded alloc/free mechanics, allocation gate timer, public API. `alloc_covered` is a counting Bloom filter that throttles repeatedly sampled identical allocation sites.

## `sources/bpf-next/mm/kfence/kfence.h`
- Purpose: internal KFENCE interface and metadata definitions shared by core, report, and tests.
- Important symbols/config: canary macros `KFENCE_CANARY_PATTERN_U8/U64`, `KFENCE_STACK_DEPTH`, `enum kfence_object_state`, `struct kfence_track`, `struct kfence_metadata`, `KFENCE_METADATA_SIZE`, `addr_to_metadata()`, error/fault enums.
- Dependencies: slab definitions from `../slab.h`, `struct seq_file`, RCU/list/spinlock types through kernel headers.
- Integration role: defines the canonical metadata layout that maps one object per guarded page pair and underpins reporting, debugfs, and fault lookup.
- Risks: `addr_to_metadata()` depends on exact pool layout `(PAGE_SIZE * 2)` stepping; any layout change must be synchronized with pool initialization logic. Comments describe invariants around `addr`.
- Study notes: useful anchor file before reading `core.c` and `report.c`; most runtime state names referenced there are declared here.

## `sources/bpf-next/mm/kfence/kfence_test.c`
- Purpose: KUnit suite that validates KFENCE reports by capturing console output and matching expected report fragments for OOB, UAF, corruption, invalid free/access, constructors, bulk free, RCU semantics, `krealloc`, and memcache behavior.
- Important symbols/config: `probe_console()`, `observed` line buffer, `report_matches()`, `test_alloc()`, `allocation_policy`, `KFENCE_KUNIT_CASE` macro generating default and `-memcache` variants.
- Dependencies: KUnit, tracepoint `console`, slab/kmalloc helpers, `is_kfence_address()`, `__kfence_pool`, arch override `arch_kfence_test_address`.
- Integration role: black-box validation of reporting and allocator semantics rather than internal unit tests; depends on console trace text remaining stable enough for substring matching.
- Risks: tests are timing-sensitive because they wait for sampled KFENCE allocations; they may skip or loop depending on `kfence_sample_interval`. Report matching is intentionally fuzzy but still coupled to message phrasing and symbolization.
- Study notes: `test_alloc()` is a good guide to expected external behavior of guarded allocations. `report_matches()` shows which report fields are considered contractually important.

## `sources/bpf-next/mm/kfence/report.c`
- Purpose: KFENCE error formatting, fault-policy selection, object/stack dumping, and optional object-info export for printk/slab diagnostics.
- Important symbols/config: boot param `kfence.fault=report/oops/panic`, `seq_con_printf()`, `get_stack_skipnr()`, `kfence_print_stack()`, `kfence_print_object()`, `kfence_report_error()`, `kfence_handle_fault()`, optional `__kfence_obj_info()`.
- Dependencies: stack trace capture, seq_file/printk dual output, lockdep, panic/warn/taint handling, `trace_error_report_end`, arch function prefix filtering.
- Integration role: all KFENCE-detected bugs funnel through `kfence_report_error()`, which prints header, access details, object history, and stack trace, then returns the configured action consumed by `kfence_handle_fault()`.
- Risks: stack frame filtering is heuristic and symbol-name based; compiler tail calls/arch prefixes are handled but still fragile. Reporting may happen in printk-unfriendly contexts, so the code disables lockdep and accepts some risk to get diagnostics out.
- Study notes: compare this flow with KASAN’s `report.c`: both taint and honor panic-on-warn style behavior, but KFENCE reports object lifecycle from its own metadata rather than shadow/tags.

## `sources/bpf-next/mm/khugepaged.c`
- Purpose: khugepaged daemon and forced-collapse implementation for anonymous and file-backed THP collapse, plus sysfs tunables, MM registration, background scanning, and collapse result taxonomy.
- Important symbols/config: large `enum scan_result`; tunables `khugepaged_pages_to_scan`, `*_sleep_millisecs`, `khugepaged_max_ptes_none/swap/shared`; `struct collapse_control`; `struct khugepaged_scan`; sysfs attributes under `khugepaged`; thread lifecycle in `start_stop_khugepaged()`.
- Dependencies: deep MM stack: VMAs, PMDs/PTEs, anon/file/shmem collapse, MMU notifiers, swapin, rmap, LRU isolation, memcg charging, page-table allocation/free, userfaultfd, KSM/shmem/filemap helpers, tracepoints.
- Integration role: background daemon scans registered `mm`s and opportunistically collapses PMD-sized regions; same machinery also powers `madvise_collapse()` for explicit user-triggered collapse. Handles anon collapse, file/shmem collapse, and pte-mapped-THP promotion/retraction.
- Risks: highly concurrent and stateful. Many paths deliberately drop/reacquire `mmap_lock`, revalidate VMAs/PMDs, and manage notifier windows; errors are encoded in `scan_result` and often indicate transient races or policy constraints. File collapse has especially intricate rollback logic around XArray, holes, writeback, and page-table retraction.
- Study notes: useful reading order is: tunables/registration -> scan loop (`collapse_scan_mm_slot`) -> anon collapse (`collapse_scan_pmd`/`collapse_huge_page`) -> file collapse (`collapse_scan_file`/`collapse_file`) -> explicit API `madvise_collapse()`. The `scan_result` enum is the key to understanding control flow and user-visible errno mapping.
