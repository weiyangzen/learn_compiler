# Research: sources/bpf-next/tools/testing/memblock/tests/basic_api.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/basic_api.c`
- Purpose: exhaustive selftest coverage for core `memblock` APIs: add/reserve/remove/free, bottom-up mode, trim, overlap queries, and NUMA node tagging.
- Important symbols: `memblock_basic_checks()` is the suite entrypoint; per-API aggregators like `memblock_add_checks()` and many focused `*_check()` cases encode expected merge/split/truncation behavior. `FUNC_ADD` / `FUNC_RESERVE` / `FUNC_REMOVE` / `FUNC_FREE` / `FUNC_TRIM` drive verbose prefixes.
- Dependencies: `basic_api.h`, `common.h` helpers/macros, `linux/memblock.h`, `CONFIG_NUMA`, and dummy-memory helpers such as `dummy_physical_memory_init()` for resize / double-array cases.
- Integration role: validates semantic contracts of the in-kernel memblock implementation from userspace-style test code, especially region coalescing, boundary handling near `PHYS_ADDR_MAX`, and array growth via `memblock_allow_resize()`.
- Risks: heavy reliance on global `memblock` state; resize tests temporarily replace `memblock.{memory,reserved}.regions` and must restore pointers/counters correctly to avoid cross-test corruption; NUMA-specific coverage disappears when `CONFIG_NUMA` is off.
- Study notes: the most valuable cases are the “many” / “all_locations” / “may_conflict” reserve tests, which are regression-style checks for `memblock_double_array()` allocation correctness under pressure.
