# Research: sources/gcc/gcc/analyzer/access-diagram.cc

## Purpose
`access-diagram.cc` builds the `-fanalyzer` text-art diagrams used to explain spatial memory-access diagnostics, especially out-of-bounds reads and writes. It translates analyzer region/svalue state into a shared-column widget layout that visually compares the valid region, the actual access, and the transferred value.

## Important APIs/Data Structures
- Formatting helpers:
  - `fmt_styled_string`
  - `pp_bit_size_t`
  - `get_access_size_str`
- Size/range modeling:
  - `bit_size_expr`
  - `access_range`
  - `access_operation`
- Geometry and layout:
  - `boundaries`
  - `bit_to_table_map`
  - `x_aligned_table_widget`
  - `direction_widget`
  - `x_aligned_x_ruler_widget`
  - `access_diagram_impl`
- Spatial content model:
  - abstract `spatial_item`
  - `valid_region_spatial_item`
  - `accessed_region_spatial_item`
  - `written_svalue_spatial_item`
  - `compound_svalue_spatial_item`
  - `string_literal_spatial_item`

## Control Flow
- The constructor of `access_diagram_impl` is the main pipeline:
  - logs invalid-before/after ranges and any `sval_hint`,
  - registers valid/invalid paint styles,
  - optionally builds a `written_svalue_spatial_item`,
  - gathers all spatial boundaries through `find_boundaries()`,
  - populates `bit_to_table_map` from sorted boundaries,
  - rejects malformed symbolic layouts by marking the object invalid,
  - creates aligned child tables, a direction widget, the valid-region table with invalid overlays, and a final ruler.
- `bit_size_expr` converts symbolic or concrete bit counts into user-facing byte/bit labels, preferring exact byte interpretations when divisible by `BITS_PER_UNIT`.
- `access_operation` computes the valid capacity range, the actual accessed range, and the invalid prefix/suffix subranges.
- `valid_region_spatial_item` adds boundaries for the valid object and any existing stored value; for arrays it also exposes first/last element boundaries and index labels.
- `string_literal_spatial_item` has specialized rendering modes for full strings, ellipsized long strings, and UTF-8 decoded displays.
- `calc_req_size()` performs two-pass table sizing, then `adjust_to_scale()` incrementally distributes spare width to table columns so the visualization is closer to proportional scale.

## Dependencies
- Analyzer state/model types from `analyzer/region-model.h`, `analyzer/access-diagram.h`, and related common headers.
- Text-art framework from `text-art/ruler.h`, `canvas.h`, `widget.h`, and theme/style abstractions.
- Pretty-printing and translation support from `fold-const.h` and `intl.h`.
- Selftest hooks from `analyzer/analyzer-selftests.h`.

## Integration Points
- Exposed to users through the public `access_diagram` wrapper class in the header.
- Consumes `access_operation`, which ties the diagram directly to analyzer region-model semantics.
- Uses `diagnostics::paths::event_id_t` to mention allocation/creation events in heap/stack buffer labels.
- Depends on global analyzer params such as `param_analyzer_text_art_*` and `flag_analyzer_debug_text_art`.
- Emits widgets that fit into GCC's general diagnostics/text-art infrastructure rather than a one-off printer.

## Risks
- Symbolic offsets are only partially supported; awkward orderings can cause `m_invalid` and suppress diagram rendering.
- The layout logic assumes complete boundary population; missing boundary insertion triggers assertions in table lookups.
- The scaling heuristic is incremental and width-budget based, so it may remain approximate for extreme size disparities.
- String visualization handles UTF-8 and emoji-aware themes, which increases presentation complexity and cross-terminal variability.
- The file mixes semantic analysis, geometry generation, and rendering concerns, so changes can easily affect both correctness and appearance.

## Test/Build Signals
- Entire file is gated by `#if ENABLE_ANALYZER`.
- Contains `CHECKING_P` selftests:
  - `test_bit_size_expr_to_bytes`
  - `analyzer_access_diagram_cc_tests`
- Uses abundant `gcc_assert` and logger scopes for invariant checking and debug tracing.
- Behavior is configurable by analyzer debug flags and params, which act as practical test seams for manual inspection.
