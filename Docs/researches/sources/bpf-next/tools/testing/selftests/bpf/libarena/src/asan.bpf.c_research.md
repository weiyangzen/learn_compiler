# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/src/asan.bpf.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/src/asan.bpf.c`
Implements arena ASAN runtime for BPF, including LLVM hook stubs, shadow memory checks, reporting, poisoning/unpoisoning, and initialization. Important symbols are the poison-check helpers (`memory_is_poisoned_*`), `check_region_inline()`, `asan_report()`, all `__asan_{load,store}*` entrypoints, `asan_poison()/asan_unpoison()`, and syscall `asan_init()`. It depends on libarena common state, shadow-address translation from `asan.h`, `bpf_arena_alloc_pages()`, and may-goto loops. Main risks are address-wraparound handling near 4 GiB arena limits, shadow encoding constraints that forbid arbitrary unaligned poison regions, and intentionally unimplemented `memcpy/memmove/memset` sanitizer hooks.
