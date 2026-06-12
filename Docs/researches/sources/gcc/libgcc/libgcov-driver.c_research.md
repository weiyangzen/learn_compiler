# Research: sources/gcc/libgcc/libgcov-driver.c

## Purpose
Implements the main gcov runtime driver responsible for registering instrumented modules, merging existing `.gcda` contents, serializing current counters back to disk, and exposing freestanding conversion helpers for gcda/gcfn streams.

## Important APIs/data structures
- Registration and teardown: `__gcov_init`, `__gcov_exit`, `__gcov_dump_one`.
- Serialization helpers: `dump_unsigned`, `dump_counter`, `dump_string`, `write_one_data`, `write_topn_counters`.
- Merge path: `merge_one_data`, `buffer_fn_data`, `free_fn_data`, `gcov_version`.
- Global runtime state: `__gcov_root`, `__gcov_master`, `__gcov_kvp_dynamic_pool`, and `fn_buffer`.
- Freestanding helpers: `__gcov_info_to_gcda`, `__gcov_filename_to_gcfn`.

## Control flow
At program startup, instrumented objects call `__gcov_init`, which validates versions and chains `gcov_info` records into the current root and master list. At dump time, `gcov_do_dump` computes `run_max`, initializes filename relocation state, then for each module opens the gcda file, optionally merges prior contents, rewrites the file, updates summary counts, and streams current function/counter records. Buffered foreign function data preserves unmatched functions during file rewrite. `__gcov_exit` dumps once, unlinks the root from the master list, and closes the error stream.

## Dependencies
- `libgcov.h`, `gcov-io.h`, and the inlined `gcov-io.cc`.
- OS support injected through `libgcov-driver-system.c`.
- Locking and top-N memory helpers declared in `libgcov.h`.

## Integration points
- Central runtime backend for compiler-instrumented profiling.
- Consumes `struct gcov_info`/`gcov_fn_info` emitted into instrumented objects.
- Used indirectly by `libgcov-interface.c` wrappers and by freestanding consumers wanting stream conversion.

## Risks
- Merge logic is checksum- and tag-sensitive; mismatches intentionally overwrite or reject existing profiles.
- Top-N counters have special on-disk/in-memory representations and require custom serialization.
- Global state must behave correctly across DSOs, repeated dumps, and partial runtime compatibility with a master copy.

## Test/build signals
- Build signal is successful compilation with `L_gcov` or `L_gcov_info_to_gcda` feature selections.
- Runtime signals include valid `.gcda` regeneration, proper profile merge behavior, correct one-shot dumping, and version/checksum diagnostics on mismatched data.
