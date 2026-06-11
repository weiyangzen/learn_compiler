# Research: sources/bpf-next/mm/kasan/kasan_test_c.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/kasan/kasan_test_c.c`
Large KUnit suite exercising KASAN detection behavior across slab, page alloc, vmalloc, mempool, strings/memintrinsics, atomics, bitops, globals/stack/alloca, usercopy, RCU/workqueue, and config-specific edge cases. It uses console trace probing plus `KUNIT_EXPECT_KASAN_*` macros to assert whether an expression should emit a KASAN report.

Important mechanics are suite init/exit hooks, temporary multi-shot enablement, re-enabling HW tag checks after synchronous faults, and many config guards such as `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_VMALLOC`, `CONFIG_SLUB_RCU_DEBUG`, `CONFIG_RUST`, and `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`. Dependencies include KUnit, tracepoints, allocators, vmalloc, usercopy, and KASAN test helpers.

Integration role is regression coverage for sanitizer semantics and for compiler/runtime integration. Risks are test fragility by mode and architecture: many cases intentionally skip on unsupported configs or known compiler/platform limitations, and some tests rely on quarantine or exact granule behavior.
