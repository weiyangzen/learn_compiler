# Research: sources/bpf-next/include/linux/kasan.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kasan.h`
- Purpose: main public KASAN integration header spanning shadow memory, slab/page poisoning, vmalloc tagging/shadowing, mempool reuse checks, reporting, and mode-specific stubs.
- Important symbols/config:
  - vmalloc flags/types: `kasan_vmalloc_flags_t`, `KASAN_VMALLOC_*`.
  - Shadow-memory helpers for software KASAN: `kasan_mem_to_shadow()`, early shadow tables, `kasan_add_zero_shadow()`.
  - Core allocation hooks: `kasan_slab_alloc/free`, `kasan_kmalloc*`, `kasan_krealloc`, `kasan_poison/unpoison_*`.
  - Mempool and byte checks: `kasan_mempool_poison_*`, `kasan_check_byte()`.
  - Reporting/init: `kasan_report()`, `kasan_init_generic/sw_tags/hw_tags()`.
- Dependencies: deep ties to MM/slab/page/vmalloc internals, architecture KASAN hooks, static keys, task stacks, and build-time mode configs.
- Integration role: this is the sanitizer API consumed by allocators and low-level MM code to maintain poisoning/tagging invariants and produce reports.
- Risks:
  - many helpers are only meaningful for specific modes; calling code must understand whether tags, shadow bytes, quarantine, or integrated init are active.
  - comments distinguish allocator-internal temporary unpoisoning from externally visible allocation state; misuse can create false negatives.
- Study notes: the header is heavily layered with inline gates on `kasan_enabled()`, so fast paths compile away when unsupported or disabled.
