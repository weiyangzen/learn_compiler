# Research: sources/gcc/libcpp/include/line-map.h

## Purpose
`line-map.h` defines libcpp's source-location encoding system. It maps compact `location_t` integers to physical source files, lines, columns, macro-expansion provenance, packed source ranges, and ad hoc attached metadata used by diagnostics and front ends.

## Important APIs/Data Structures
- `location_t` is the fundamental location key; the large header comment explains the bit-level partitioning among ordinary locations, macro locations, and ad hoc locations.
- `source_range` is the basic closed range type with `from_location` and `from_locations` constructors.
- `line_map` is the abstract base for two concrete map kinds:
  - `line_map_ordinary` encodes physical file/line/column mappings.
  - `line_map_macro` encodes macro-expansion token provenance, expansion points, and definition/caller location pairs.
- `maps_info_ordinary` and `maps_info_macro` store grow-only arrays and lookup caches for each map kind.
- `location_adhoc_data` and `location_adhoc_data_map` attach arbitrary data plus richer ranges to synthetic ad hoc locations.
- `line_maps` is the owning container for all maps and global location state, including include depth, highest location, default range packing, and ad hoc tables.
- Public APIs cover initialization, line starts, adding ordinary maps, entering macro maps, module locations, lookup, range extraction, location resolution, comparison, unwinding, expansion to user-readable coordinates, statistics, and debugging dumps.

## Control Flow
- Clients initialize a `line_maps` instance with `linemap_init`, then monotonically allocate locations as lexing and preprocessing advance.
- Ordinary file transitions use `linemap_add` and `linemap_line_start` to establish file names, line numbers, include ancestry, and column packing.
- Macro expansion creates `line_map_macro` objects via `linemap_enter_macro`, with each expanded token mapped to caller and definition locations.
- Diagnostic consumers resolve locations according to intent:
  - `linemap_resolve_location` for expansion-point vs spelling vs definition views.
  - `linemap_unwind_toward_expansion` and `linemap_unwind_to_first_non_reserved_loc` for backing out of macro-generated locations.
  - `linemap_expand_location` and `linemap_client_expand_location_to_spelling_point` for user-facing file/line/column output.
- Packed short ranges stay inline in ordinary locations when possible; otherwise `line_maps::get_or_create_combined_loc` stores richer data in the ad hoc table.

## Dependencies
- Includes `<utility>` and relies on GCC support macros like `GTY`.
- Forward-declares `cpp_hashnode` because macro maps must point back to macro identifiers.
- The API expects allocator callbacks, hash tables for ad hoc location lookup, and client-provided location expansion hooks.

## Integration Points
- `cpplib.h` includes this header directly, making `location_t`, `source_range`, `expanded_location`, and `line_maps` visible throughout libcpp's public API.
- `files.cc` uses ordinary line-map operations to reflect include entry/exit, file renames, and command-line/header-unit transitions.
- `rich-location.h` builds structured diagnostics on top of `location_t`, `source_range`, and `expanded_location`.
- Front ends depend on the resolution and unwinding APIs to explain macro-heavy diagnostics accurately.

## Risks
- The encoding is compact and high performance, but it is correspondingly subtle. Bit allocation among rows, columns, and inline ranges constrains maximum fast-path column counts and makes boundary cases easy to mishandle.
- Ordinary maps and macro maps grow monotonically and can relocate underlying arrays, so cached raw pointers become invalid after allocation.
- Ad hoc locations multiplex extra data into the high bit of `location_t`; misuse would silently corrupt location interpretation.
- Macro provenance semantics are nuanced: a token can have caller, spelling, and definition locations simultaneously, and consumers must ask for the right one.

## Test/Build Signals
- The header contains many inline assertions and helper predicates, indicating that debug builds are expected to catch misuse early.
- It exposes dedicated dump/statistics APIs (`linemap_dump`, `line_table_dump`, `linemap_get_statistics`), which are strong maintenance signals for diagnosing regressions.
- There are no local tests here, but any parser, macro, or diagnostics regression that changes file/line/column rendering is likely exercising this interface.
