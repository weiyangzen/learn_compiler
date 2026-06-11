# Research: sources/bpf-next/mm/kasan/report_generic.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/report_generic.c`
- Purpose: generic shadow-byte KASAN report helpers and compiler ABI report shims for classic ASan-style instrumentation.
- Important symbols/config: `kasan_find_first_bad_addr()`, `kasan_get_alloc_size()`, `get_shadow_bug_type()`, `kasan_complete_mode_report_info()`, `kasan_metadata_fetch_row()`, `kasan_print_aux_stacks()`, `kasan_print_address_stack_frame()`.
- Dependencies: shadow mapping helpers (`kasan_mem_to_shadow()`), slab alloc/free metadata, stack depot, optional `CONFIG_KASAN_STACK`.
- Integration role: common reporter calls into this file to classify bug type from shadow bytes, recover alloc/free stack info, dump shadow rows, and decode current-task stack frame metadata. Also exports `__asan_report_load/store*_noabort` and `__asan_report_*_n_noabort`.
- Risks: bug classification is shadow-state driven and comments acknowledge races can surface ambiguous “out-of-bounds”; stack frame parsing trusts encoded frame description strings and logs internal errors on malformed data.
- Study notes: generic mode distinguishes slab/global/stack/vmalloc/use-after-free by exact shadow marker constants. The exported `__asan_*` functions are ABI-relevant compiler callbacks.
