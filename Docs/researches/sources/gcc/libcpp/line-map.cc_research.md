# Research: sources/gcc/libcpp/line-map.cc

## Purpose

`line-map.cc` implements libcpp's location system: it maps compact `location_t` integers to source file, line, column, macro-expansion provenance, and optional ad hoc metadata. It serves two distinct but coupled jobs. First, it allocates and maintains ordinary line maps for real source files, include transitions, renames, and module imports. Second, it allocates macro maps that preserve where expanded tokens came from, so later diagnostics can choose spelling, definition, or expansion locations. The same subsystem also supports packed source ranges, richer diagnostic ranges, and fix-it hint coordinates.

## Important APIs And Data Structures

- `class line_maps`
  Owns all ordinary and macro maps, allocation hooks, caches, the high-water marks for emitted locations, counters for optimized/unoptimized packed ranges, and the ad hoc location side table.
- `location_adhoc_data`
  Side-table payload used when a `location_t` cannot directly encode the requested source range, client data pointer, or discriminator. The hash helpers `location_adhoc_data_hash`, `location_adhoc_data_eq`, `location_adhoc_data_update`, and `rebuild_location_adhoc_htab` keep deduplicated entries stable across reallocations and PCH reloads.
- `line_map_ordinary` / `line_map_macro`
  Ordinary maps describe file/line intervals; macro maps describe replacement-list tokens plus both "spelling/unwound" and "definition parameter replacement" locations for each token.
- Allocation and setup entry points
  `linemap_init`, `line_map_new_raw`, `linemap_add`, `linemap_enter_macro`, `linemap_add_macro_token`, `linemap_line_start`, `linemap_position_for_column`, `linemap_position_for_line_and_column`, `linemap_position_for_loc_and_offset`.
- Lookup and resolution entry points
  `linemap_lookup`, `linemap_ordinary_map_lookup`, `linemap_macro_map_lookup`, `linemap_lookup_macro_index`, `linemap_resolve_location`, `linemap_unwind_toward_expansion`, `linemap_unwind_to_first_non_reserved_loc`.
- Extraction/query helpers
  `get_range_from_loc`, `get_pure_location`, `pure_location_p`, `linemap_get_expansion_line`, `linemap_get_expansion_filename`, `linemap_location_in_system_header_p`, `linemap_location_from_macro_expansion_p`, `linemap_location_from_macro_definition_p`, `linemap_location_from_module_p`, `linemap_compare_locations`.
- Diagnostic-facing structures
  `expanded_location`, `rich_location`, `fixit_hint`. `rich_location` layers highlight ranges and fix-it edits on top of the raw line-map machinery.

## Control Flow

The ordinary-file path starts in `linemap_init`, then grows through `linemap_add` and `linemap_line_start`. `linemap_add` decides which kind of file transition is happening (`LC_ENTER`, `LC_LEAVE`, `LC_RENAME`, `LC_MODULE`), assigns a fresh aligned `start_location`, links include ancestry through `included_from`, updates depth, and optionally traces includes. `linemap_line_start` then emits per-line base locations while dynamically deciding whether the current map can keep representing the requested line and column space or whether a fresh map is needed. `linemap_position_for_column` and related helpers derive token-level locations inside the current line.

The macro path starts when clients call `linemap_enter_macro`, which allocates a descending interval from the top of the `location_t` space. Each produced token is attached with `linemap_add_macro_token`, storing both unwound spelling-side location and definition-side parameter replacement location. Later, `linemap_lookup` decides whether a location belongs to the ordinary or macro region and dispatches to binary search over the appropriate map array.

Location normalization happens in layers. `get_or_create_combined_loc` first tries to encode source ranges compactly into spare low bits of ordinary locations; if that fails, it interns a `location_adhoc_data` record and returns an ad hoc location. `get_range_from_loc`, `get_pure_location`, and `pure_location_p` reverse those encodings. For macro-origin locations, `linemap_resolve_location` selects one of three unwind modes: spelling (`linemap_macro_loc_to_spelling_point`), definition (`linemap_macro_loc_to_def_point`), or topmost expansion point (`linemap_macro_loc_to_exp_point`).

Diagnostics build on those resolved locations. `linemap_expand_location` produces file/line/column tuples for presentation. `rich_location` caches and aggregates ranges, converts inclusive ranges into half-open edit spans, and disables fix-its when locations are awkward, cross-file, multi-line, macro-only, or otherwise unsafe to apply automatically.

## Dependencies

- Internal headers: `line-map.h`, `cpplib.h`, `internal.h` define the public structs, macros, and preprocessor-facing contracts this file implements.
- Runtime support: `config.h`, `system.h`, `hashtab.h`, `xrealloc`, `htab_*`, `filename_cmp`, `gcc_assert`, and `linemap_assert`.
- Cross-file coupling: it imports `num_expanded_macros_counter` and `num_macro_tokens_counter` from `macro.cc` when reporting statistics.

## Integration Points

- The lexer and macro expander in `macro.cc` allocate macro maps and virtual token locations through `linemap_enter_macro` and `linemap_add_macro_token`.
- Diagnostics consume `expanded_location`, `rich_location`, and `fixit_hint` to render primary carets, secondary ranges, and auto-fix suggestions.
- Include handling and module support depend on `linemap_add`, `linemap_module_loc`, `linemap_module_reparent`, and `linemap_module_restore` to preserve provenance through non-linear file transitions.
- Clients that need file/line answers rather than raw `location_t` values use `linemap_resolve_location`, `linemap_get_expansion_line`, and `linemap_get_expansion_filename`.
- PCH reload paths use `rebuild_location_adhoc_htab` because the hash table is not directly GGC-managed.

## Risks

- The file is space-sensitive and uses several encodings in one integer namespace: reserved locations, ordinary maps, packed ranges, ad hoc handles, and descending macro-map intervals. Off-by-one errors or overflow handling mistakes would silently corrupt diagnostics.
- `linemap_line_start` and column/range bit management deliberately degrade fidelity when the location space gets tight or lines/columns grow too large. Callers must tolerate fallback to column-zero or map rollover behavior.
- Macro resolution semantics are subtle: spelling, definition, and expansion point are different answers, and misuse will produce misleading diagnostics in nested macro cases.
- Fix-it generation is intentionally conservative; any caller assuming edits always remain enabled will be wrong for macro locations, cross-line ranges, or locations beyond column-tracking limits.
- The file mutates caches inside lookup functions for speed. Thread-safe use is not implied.

## Test/Build Signals

- `location-example.txt` documents the expected `-fdump-internal-locations` output shape, which directly exercises ordinary maps, include transitions, and macro maps produced by this implementation.
- The source contains multiple assertions (`linemap_assert`, `gcc_assert`) around map monotonicity, range packing, and lookup correctness, indicating this file is expected to fail fast under checking builds if invariants break.
- Statistics hooks (`linemap_get_statistics`) and dump helpers (`linemap_dump`, `linemap_dump_location`, `line_table_dump`) provide observability for tests and debugging of memory use and map structure.
