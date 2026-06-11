# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/asan.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/asan.h`
Declares the arena ASAN runtime interface shared by BPF and userspace. Important symbols are `asan_init_args`, global runtime state (`__asan_shadow_memory_dynamic_address`, `asan_reported`, `asan_inited`, `asan_report_once`), `mem_to_shadow()`, `asan_poison()/asan_unpoison()/asan_shadow_set()`, and the LLVM hook declarations/anchors used to force BTF emission. It is conditional on `__BPF__` and `BPF_ARENA_ASAN`; non-ASAN builds stub everything out. Key study point is that this header carries both API and toolchain glue, especially the BTF anchor array that exists only to keep separately built runtime objects linkable/introspectable.
