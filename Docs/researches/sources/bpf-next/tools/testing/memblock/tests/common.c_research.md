# Research: sources/bpf-next/tools/testing/memblock/tests/common.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/common.c`
- Purpose: shared harness/state for memblock selftests: environment reset, dummy physical memory management, argument parsing, and verbose prefix/test reporting.
- Important symbols: `reset_memblock_regions()`, `reset_memblock_attributes()`, `setup_memblock()`, `setup_numa_memblock()`, `dummy_physical_memory_*()`, `parse_args()`, prefix stack helpers, and `movable_node_enabled` stub state.
- Dependencies: `tests/common.h`, libc (`string.h`, `getopt.h`), memblock globals from kernel headers, and `kselftest` result printers.
- Integration role: centralizes reusable setup/teardown so individual tests can focus on memblock semantics instead of allocation and logging boilerplate.
- Risks: `reset_memblock_regions()` zeroes only currently counted entries, so stale data outside `cnt` is tolerated by convention; `memory_block.base` ownership changes between `setup_memblock()` and dummy-memory flows; `verbose` gates nearly all output, so silent assertion aborts are expected in non-verbose runs.
- Study notes: `setup_numa_memblock()` deliberately toggles region flags based on `movable_node_is_enabled()`, which matters for hotplug/movable-node behavior in NUMA-sensitive tests.
