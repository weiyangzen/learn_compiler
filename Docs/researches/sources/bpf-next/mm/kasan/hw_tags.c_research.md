# Research: sources/bpf-next/mm/kasan/hw_tags.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/hw_tags.c`
Implements hardware tag-based KASAN runtime policy, mainly for architectures with MTE-like support. It parses early boot params (`kasan=`, `kasan.mode=`, `kasan.vmalloc=`, `kasan.write_only=`, page-alloc sampling knobs), initializes per-CPU and boot-CPU tag checking, manages vmalloc tagging, and exposes KUnit-only helpers.

Important symbols are global mode/config state (`kasan_mode`, `kasan_flag_vmalloc`, sampling globals), `kasan_init_hw_tags()`, `kasan_init_hw_tags_cpu()`, `__kasan_unpoison_vmalloc()`, and `kasan_enable_hw_tags()`. Dependencies are architecture tag-check enable/disable hooks abstracted in `kasan.h`, static keys, vmalloc/page metadata, and `system_supports_mte()`.

Integration role is policy/configuration around the hardware-tag engine rather than generic checking logic. Risks are platform-feature sensitivity and partial coverage: non-`VM_ALLOC` or executable vmalloc mappings are intentionally not tagged, write-only mode may be unsupported and is disabled lazily, and page-alloc sampling deliberately skips some poison/unpoison work.
