# Research: sources/bpf-next/mm/kasan/shadow.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kasan/shadow.c`
- Purpose: common runtime for generic and software-tag KASAN shadow management, instrumented memcpy/memmove/memset wrappers, poisoning/unpoisoning, and vmalloc/module shadow population.
- Important symbols/config: exported checks `__kasan_check_read/write`, compiler ABI shims `__asan_mem*`, optional `__hwasan_mem*` aliases for SW tags, `kasan_poison()`, `kasan_unpoison()`, memory hotplug notifier, `CONFIG_KASAN_VMALLOC` split paths.
- Dependencies: `kasan_check_range()`, tag helpers, page-table manipulation (`apply_to_page_range`, `pte` install/clear), vmalloc, memblock/NUMA, cache/TLB flush APIs.
- Integration role: central shadow-memory mutator used by allocators and vmalloc/module management; also participates in runtime safety by wrapping raw memory intrinsics when compiler support/config requires it.
- Risks: many alignment assumptions are guarded by `WARN_ON`; vmalloc shadow population/release has nontrivial concurrency and ordering requirements, especially around visibility of unpoisoned shadow before published mappings.
- Study notes: split the file mentally into three areas: checked memory intrinsics, poison/unpoison primitives, and shadow mapping for hotplug/vmalloc/modules. `CONFIG_UML` and `CONFIG_KASAN_VMALLOC` substantially change behavior.
