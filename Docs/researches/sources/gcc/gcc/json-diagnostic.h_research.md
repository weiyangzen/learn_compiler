# Research: sources/gcc/gcc/json-diagnostic.h

## Purpose

`json-diagnostic.h` declares the small public-facing interface for emitting GCC diagnostics that are anchored to parsed JSON values. It introduces a GCC-specific JSON location context and exposes helper functions for JSON-aware errors, warnings, and notes.

## Important APIs/Data Structures

- `gcc_json_context : public json::simple_location_map`
  - stores the input filename
  - inherits storage/mapping behavior from `json::simple_location_map`
  - declares `make_location_for_point` and `make_location_for_range` for translation into GCC `location_t` values
- Public diagnostic helpers:
  - `json_error(gcc_json_context &, const json::value &, const char *gmsgid, ...)`
  - `json_warning(gcc_json_context &, const json::value &, diagnostics::option_id, const char *gmsgid, ...)`
  - `json_note(gcc_json_context &, const json::value &, const char *gmsgid, ...)`
- The header’s main nontrivial data member is `gcc_json_context::m_filename`, which ties generated locations back to a physical file name.

## Control Flow

- Intended usage is straightforward:
  1. Construct a `gcc_json_context` with the JSON file name.
  2. Parse JSON while populating location-map information through the inherited `json::simple_location_map` mechanisms.
  3. Call `json_error`, `json_warning`, or `json_note` against a particular `json::value`.
  4. The implementation side translates the stored JSON ranges into GCC diagnostic locations and emits through `global_dc`.
- The header deliberately separates declaration from implementation details; it exposes just enough structure for callers to maintain parse-location state and issue diagnostics later.

## Dependencies

- The sole direct include is `json-parsing.h`, which supplies:
  - `json::simple_location_map`
  - `json::location_map::point`
  - `json::location_map::range`
  - `json::value`
- The declared functions also depend on GCC diagnostic types such as `location_t` and `diagnostics::option_id`, which must be visible through broader GCC compilation context.

## Integration Points

- This header is the declaration boundary between JSON parsing code and GCC’s diagnostics subsystem.
- `gcc_json_context` integrates parser-side location tracking with compiler-side `location_t` production.
- `json_warning` integrates with GCC warning-option machinery by accepting an explicit `diagnostics::option_id`.
- The functions are meant to report through GCC’s shared diagnostic context rather than through a standalone JSON-specific reporter.

## Risks

- The header is intentionally minimal, so correct use depends on callers understanding the inherited `json::simple_location_map` contract from `json-parsing.h`.
- The filename is stored as `const char *`; callers must ensure its lifetime is appropriate for any later location generation.
- Because this interface is thin, most behavioral guarantees live in the implementation; consumers cannot infer thread-safety or hook-scoping properties from the header alone.

## Test/Build Signals

- The existence of separate `error`, `warning`, and `note` entrypoints suggests straightforward API-level tests for category-specific behavior.
- `json_warning` returning `bool` is a visible signal that warning enable/disable policy propagates back to callers.
- The explicit `make_location_for_point` and `make_location_for_range` declarations indicate a natural unit-test seam for line/column and range translation.
