# Research: sources/gcc/libgcc/libgcov.h

## Purpose
Defines the shared data model and inline helpers used by both the target-side gcov runtime and the host-side `gcov-tool`. It is the central ABI description for coverage counters, modules, merge functions, locks, and top-N memory management.

## Important APIs/data structures
- Core structs: `gcov_ctr_info`, `gcov_fn_info`, `gcov_info`, `gcov_root`, `gcov_master`, `indirect_call_tuple`.
- Runtime entry points: `__gcov_init`, `__gcov_exit`, `__gcov_dump_one`, `__gcov_reset_int`, `__gcov_dump_int`, `__gcov_lock`, `__gcov_unlock`.
- Merge and profiler declarations for all gcov counter kinds.
- Inline helpers: `gcov_get_counter*`, `gcov_counter_add`, `allocate_gcov_kvp`, `gcov_topn_add_value`, and `malloc_mmap`.
- Global state for dynamic top-N pool allocation: `__gcov_kvp_dynamic_pool*`.

## Control flow
The header splits behavior between target runtime and host tool with `IN_GCOV_TOOL`. It chooses integer counter types from target or host settings, exposes hidden symbol aliases for gcov I/O in the runtime case, and then declares the common structs embedded into instrumented programs. Inline helpers abstract whether counters come from file I/O or an in-memory merge buffer, whether operations should be atomic, and whether top-N nodes should come from an mmap-backed pool or heap allocation.

## Dependencies
- Target build path: `tconfig.h`, `auto-target.h`, `tsystem.h`, `coretypes.h`, `tm.h`, `libgcc_tm.h`, `gcov.h`.
- Host tool path: `config.h`, `system.h`, `coretypes.h`, `tm.h`.
- `gcov-io.h` for on-disk tags and summary formats.

## Integration points
- Included by all `libgcov-*.c` sources and by host-side `gcov-tool` utility code.
- The `gcov_info` layout must match what GCC embeds into instrumented objects.

## Risks
- This header is a layout contract; even small incompatible changes would break runtime/tool interop.
- Atomic-support, mmap-support, and counter-width decisions are target-sensitive and can affect correctness under concurrency or very large counts.

## Test/build signals
- Build signal is identical struct/layout expectations across runtime and tool builds.
- Runtime signals include valid counter reading, correct top-N behavior, and stable cross-version checks via `GCOV_VERSION`.
