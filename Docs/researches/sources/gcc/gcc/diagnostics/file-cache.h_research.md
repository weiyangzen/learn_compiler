# Research: sources/gcc/gcc/diagnostics/file-cache.h

## Purpose
`file-cache.h` declares the public interface for diagnostics source caching. It exposes lightweight span access, source-line and full-file retrieval, buffered-content injection, and input-charset configuration without exposing the internal cache-slot implementation.

## Important APIs/Data Structures
- `diagnostics::char_span` is a bounds-aware borrowed buffer view with `length`, `get_buffer`, `subspan`, `xstrdup`, and checked indexing.
- `diagnostics::file_cache` is the main API surface.
- `file_cache::input_context` packages `diagnostic_input_charset_callback` and BOM-skipping policy.
- Public methods include `initialize_input_context`, `lookup_or_add_file`, `forcibly_evict_file`, `get_source_line`, `get_source_file_content`, `missing_trailing_newline_p`, `add_buffered_content`, and `tune`.
- `file_cache_slot` is forward-declared so callers depend only on the cache abstraction.

## Control Flow
Clients construct `file_cache`, optionally configure the input context, and then call line/content lookup methods. The header documents an important lifetime rule: results remain valid only until the next cache call because slots may be evicted or repurposed. Tuning can replace the slot array and adjust per-file anchor density before subsequent lookups.

## Dependencies
The header relies on GCC assertion/allocation helpers visible through surrounding GCC includes and on the externally declared `diagnostic_input_charset_callback` type. It intentionally avoids pulling in the concrete slot definition.

## Integration Points
`file_cache` is shared infrastructure for any diagnostics sink or transformation that needs original source text. `char_span` is the common return type consumed by locus printers and diff/fix-it generators. The input-context hook bridges this component to front-end encoding policy.

## Risks
- `char_span` is non-owning and easy to misuse if consumers stash it beyond the next cache mutation.
- The API stores filenames by pointer identity/lifetime contract, so callers must ensure file-path storage outlives the cache usage pattern.
- Forward-declaring `file_cache_slot` keeps compile-time dependencies low, but it also hides performance and invalidation details from users.

## Test/Build Signals
There are no direct tests in the header, but its contract is exercised by `file-cache.cc` selftests and by downstream sinks that depend on borrowed `char_span` behavior. Build compatibility depends on matching the callback and GCC utility declarations provided elsewhere in the diagnostics subsystem.
