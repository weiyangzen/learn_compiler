# Research: sources/gcc/gcc/analyzer/access-diagram.h

## Purpose
`access-diagram.h` declares the public analyzer-side types needed to describe a memory access and render it as a text-art diagnostic diagram.

## Important APIs/Data Structures
- `bit_size_expr`
  - wraps an `svalue` representing a bit count
  - can format itself for users, print to a `pretty_printer`, or attempt exact byte conversion
- `access_range`
  - stores `[start, next)` region offsets relative to a base region
  - supports concrete/symbolic conversion, size derivation, containment checks, and debug dumping
- `access_operation`
  - bundles `region_model`, access direction, accessed region, optional written-value hint, and base region
  - provides `get_valid_bits`, `get_actual_bits`, and invalid-before/after queries
- `access_diagram`
  - public widget wrapper used to construct the final visualization

## Control Flow
- The header defines the semantic front-end used by `access-diagram.cc`:
  - `access_operation` describes what happened,
  - `access_range` and `bit_size_expr` provide normalization and formatting primitives,
  - `access_diagram` delegates the real rendering to the hidden implementation class.
- Inline methods mainly expose cheap predicates such as `concrete_p`, `get_size_in_bits`, and `as_concrete_*_range`.

## Dependencies
- Text-art UI abstractions from `text-art/canvas.h`, `theme.h`, `widget.h`.
- Analyzer storage/model types from `analyzer/store.h`.
- Ambient GCC types such as `pretty_printer`, `region`, `region_model`, `region_model_manager`, `bit_range`, and `byte_range`.

## Integration Points
- Consumed by analyzer diagnostics code that wants to visualize buffer accesses.
- The `access_diagram` constructor takes `diagnostics::paths::event_id_t`, linking it to path diagnostics and event-tracking infrastructure.
- `access_operation` is a compact integration point between region-model semantics and UI generation.

## Risks
- `access_range` supports symbolic endpoints, so callers need to handle cases where concrete conversions fail.
- `access_operation` caches `m_base_region` from `reg.get_base_region()`, so correctness depends on the accessed region already being normalized to the intended base object.
- The API is light on validation in the header; misuse is largely caught later in implementation assertions.

## Test/Build Signals
- Standard guarded header under `GCC_ANALYZER_ACCESS_DIAGRAM_H`.
- No tests in the header itself, but the exposed types are directly exercised by selftests in `access-diagram.cc`.
- Wrapper-based public API suggests the implementation is intentionally hidden to reduce compile-time and coupling.
