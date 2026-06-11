# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/src/common.bpf.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/src/common.bpf.c`
Provides shared runtime objects and simple syscall helpers for libarena. It defines `zero`, the global `buddy` allocator instance, `arena_fls()`, syscall entrypoints `arena_get_info`, `arena_alloc_reserve`, `arena_buddy_reset`, and thin malloc/free wrappers around buddy allocation. Integration role is the glue between generic arena consumers, userspace helpers, and the buddy allocator backend. Study note: `arena_malloc_internal()` is hardwired to `buddy`, so allocator substitution is not abstracted here.
