# Research: sources/bpf-next/lib/tests/fortify_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/fortify_kunit.c`
- Purpose: runtime KUnit harness for `CONFIG_FORTIFY_SOURCE`, including string/memory API overflow detection and object-size builtin behavior.
- Important symbols/config: the file redefines `fortify_panic()` and `fortify_warn_once()` before including string headers so overflows increment counters instead of only warning. Resources `fortify_read_overflows` and `fortify_write_overflows` track per-test events.
- Dependencies: KUnit core/device APIs, string/alloc/vmalloc/devm allocators, compiler builtins like `__builtin_object_size` and optionally `__builtin_dynamic_object_size`, plus `CONFIG_FORTIFY_SOURCE`.
- Integration role: validates compile-time and runtime fortify coverage over allocators, `strlen`/`str*` APIs, `mem*` APIs, and object-size propagation through allocator annotations.
- Risks: highly compiler-dependent; many expectations differ when dynamic object size support is absent; behavior also changes under `DEBUG` because reporting macros become noisy. The test intentionally overrides fortify internals, so include order matters.
- Study notes: the allocator/object-size macros (`check_const`, `check_dynamic`, `DEFINE_ALLOC_SIZE_TEST_PAIR`) are the core scaffolding. This file doubles as documentation for what FORTIFY is expected to catch and what safe truncation should still allow.
