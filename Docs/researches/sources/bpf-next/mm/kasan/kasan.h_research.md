# Research: sources/bpf-next/mm/kasan/kasan.h

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/kasan.h`
Private KASAN runtime header defining mode-independent and mode-specific contracts. It centralizes granule constants, poison codes, compiler-ABI structs (`kasan_source_location`, `kasan_global`), alloc/free metadata structs for generic mode, stack-ring types for tag modes, tagging helpers, exported function declarations, and numerous config-gated inline behaviors.

Important configuration split points are `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_HW_TAGS`, `CONFIG_KASAN_VMALLOC`, `CONFIG_KASAN_STACK`, and `CONFIG_KASAN_KUNIT_TEST`. Integration role is critical ABI surface: compiler-emitted `__asan_*`/`__hwasan_*` calls, architecture tag hooks, metadata layout, and helper semantics all route through this header.

Risk is extremely high for incompatible edits: comments explicitly mark several layouts as compiler ABI and note mode-specific invariants. Study note: this is the best file for understanding how generic shadow mode and tag-based modes present a unified interface to allocators and compiler instrumentation.
