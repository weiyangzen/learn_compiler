# Research: sources/bpf-next/mm/kasan/generic.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/generic.c`
Implements the classic shadow-memory KASAN mode. It initializes generic mode with `kasan_init_generic()`, performs fine-grained poison checks through `memory_is_poisoned_*()` and `check_region_inline()`, exports compiler ABI entry points like `__asan_load*`/`__asan_store*`, and manages generic-mode metadata sizing and access.

Important pieces are `kasan_check_range()`, `kasan_byte_accessible()`, `__asan_alloca_poison()/__asan_allocas_unpoison()`, `kasan_cache_create()`, and alloc/free metadata helpers like `kasan_get_alloc_meta()` and `kasan_save_free_info()`. Dependencies are shadow translation macros from `kasan.h`, slab internals, quarantine, and compiler-emitted ABI symbols.

Integration role is both runtime checker and compiler ABI target for generic KASAN instrumentation. Risks are ABI rigidity and metadata layout correctness: several structs/functions are explicitly compiler ABI and must not change, and cache sizing logic must account for slub debug, constructors, and RCU-safe caches without overflowing `KMALLOC_MAX_SIZE`.
