# Research: sources/gcc/gcc/diagnostics/file-cache.cc

## Purpose
`file-cache.cc` implements the diagnostics subsystem's source-file cache. It provides the runtime behavior behind `diagnostics::file_cache`, including file opening, charset/BOM handling, incremental reads, line lookup, full-buffer retrieval, and eviction. The code is optimized for repeated diagnostic source lookups where the same files and nearby lines are requested many times.

## Important APIs/Data Structures
- `diagnostics::file_cache::initialize_input_context` stores the charset callback and BOM policy used for subsequent cache population.
- `diagnostics::file_cache::lookup_or_add_file`, `get_source_line`, `get_source_file_content`, `missing_trailing_newline_p`, and `add_buffered_content` are the externally visible operations.
- The internal `file_cache_slot` owns one cached file and tracks `m_file_path`, `m_fp`, `m_data`, byte counts, current scan position, newline state, and two line caches.
- `file_cache_slot::line_info` records `(line_num, start_pos, end_pos)` anchors. `m_line_record` stores sparse anchors for older regions; `m_line_recent` is a ring buffer for fast lookup of recently traversed lines.
- Static tuning knobs `buffer_size`, `line_record_size`, and `recent_cached_lines_shift` shape memory/performance tradeoffs.

## Control Flow
Construction creates a default array of 16 `file_cache_slot` instances and a default input context. `get_source_line` validates arguments, resolves a slot through `lookup_or_add_file`, and delegates to `file_cache_slot::read_line_num`. On a cache miss, `add_file` opens the file, selects an eviction candidate via `evicted_cache_tab_entry`, and calls `file_cache_slot::create`.

`file_cache_slot::create` resets prior state, adopts the file path/handle, and then chooses one of three ingestion paths: full libcpp charset conversion via `cpp_get_converted_source`, early BOM skipping after a first read, or plain lazy file reads. `read_line_num` first checks the recent ring buffer, then sparse anchors, and only falls back to scanning forward with `goto_next_line`/`get_next_line` when necessary. `get_next_line` expands the backing buffer on demand, reads more bytes, detects `
`, `
`, and `` endings, updates trailing-newline state, emits new `line_info` entries, and advances the current cursor. `get_full_file_content` forces full consumption by repeatedly calling `get_next_line` until EOF.

## Dependencies
- GCC runtime support from `system.h`, `coretypes.h`, allocation helpers, and `vec`.
- libcpp facilities from `cpplib.h` for charset conversion and UTF-8 BOM checks.
- `diagnostics/dumping.h` for debug dumps.
- `selftest.h` for in-file regression tests.

## Integration Points
This file underpins source display across diagnostics sinks. Text and HTML locus rendering, fix-it diff generation, and any path/source replay logic rely on `file_cache` returning stable borrowed spans until the next cache mutation. `add_buffered_content` is explicitly used for non-filesystem inputs such as replayed source buffers. The BOM/charset hooks align this cache with higher-level diagnostic input encoding policy.

## Risks
- Returned `char_span` objects borrow slot storage; callers must not expect persistence across later cache operations or eviction.
- Eviction is usage-count based rather than true LRU, so pathological access patterns can still churn.
- `set_content` overwrites `m_data` without freeing an existing buffer first; correctness depends on the intended call pattern not reusing an already populated slot for another in-memory payload.
- Backward line lookups rely on sparse anchors plus rescans; worst-case performance still grows for large files with far jumps.
- Charset-converted buffers and BOM-shifted buffers require careful offset bookkeeping; memory ownership bugs here would surface as leaks or invalid frees.

## Test/Build Signals
The file contains `CHECKING_P` selftests covering line retrieval from temp files, buffered-content reads, and cache replacement behavior across many look-behind accesses. Successful builds also require libcpp charset APIs and the diagnostics dumping/test infrastructure to stay ABI-compatible with this implementation.
