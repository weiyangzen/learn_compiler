# Research: sources/bpf-next/mm/kasan/report.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/report.c`
- Purpose: common KASAN report entrypoints and formatting shared across modes; owns report suppression, one-shot vs multi-shot behavior, panic policy, and high-level report assembly.
- Important symbols/config: `kasan_flags`, `KASAN_BIT_REPORTED`, `KASAN_BIT_MULTI_SHOT`, boot params `kasan.fault=` and `kasan_multi_shot`; KUnit hooks `kasan_save_enable_multi_shot()`, `kasan_kunit_test_suite_start/end()`.
- Dependencies: mode hooks from `kasan.h` such as `kasan_find_first_bad_addr()`, `kasan_get_alloc_size()`, `kasan_complete_mode_report_info()`, `kasan_metadata_fetch_row()`, `kasan_print_tags()`; slab internals via `../slab.h`; tracing via `trace_error_report_end`.
- Integration role: `kasan_report_invalid_free()`, `kasan_report()`, and `kasan_report_async()` are the externally used reporting entrypoints; `complete_report_info()` populates cache/object/alloc metadata before `print_report()`.
- Risks: report path deliberately disables tracing/lockdep and suppresses KASAN recursion; mode-specific behavior must match suppression rules (`report_suppressed_sw()` only applies to software modes). `kasan_non_canonical_hook()` is heuristic and only decodes probable original addresses.
- Study notes: follow `start_report()` -> fill `kasan_report_info` -> `complete_report_info()` -> `print_report()` -> `end_report()`. Address description mixes slab, stack, vmalloc, module/global, and physical page provenance.
