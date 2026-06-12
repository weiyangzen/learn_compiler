# Research: sources/gcc/gcc/diagnostic-context-rich-location.h

## Purpose
`diagnostic-context-rich-location.h` declares a lazily populated diagnostic path class and a `gcc_rich_location` subclass that can attach CFG-derived context details to diagnostics involving GIMPLE statements.

## Important APIs/data structures
- `class lazy_diagnostic_context_path : public diagnostics::paths::lazy_path`
  - constructor stores a logical-location manager, final warning location, and optional `gimple *`.
  - `make_inner_path() const override` is the lazy materialization hook implemented in the `.cc` file.
- `class rich_location_with_details : public gcc_rich_location`
  - constructor overload taking `(location_t, gimple *)` attaches the lazy path via `set_path`.
  - constructor overload taking `(location_t, tree)` currently builds the object without attaching a path-producing statement.
- Stored members:
  - `tree_logical_location_manager`
  - `lazy_diagnostic_context_path`
  - `location_t`
  - `gimple *`

## Control flow
- Construction of `rich_location_with_details` wires the lazy path into the rich location immediately, but actual path generation is deferred until the diagnostics subsystem asks the lazy path to materialize itself.
- The header-level design separates plain location ownership (`gcc_rich_location`) from optional statement-aware path reconstruction (`lazy_diagnostic_context_path`).

## Dependencies
- Includes `gcc-rich-location.h`, `diagnostics/lazy-paths.h`, and `tree-logical-location.h`.
- Assumes `gimple` and `tree` types are available through the broader GCC inclusion environment.

## Integration points
- This header provides a reusable rich-location wrapper for warning producers that want richer context without building paths eagerly.
- It couples front-end/middle-end warning sites to the generic diagnostics path interface rather than to a specific sink or output format.

## Risks
- The `tree` constructor does not call `set_path`, so callers using that overload get a plain rich location rather than statement-derived context; that asymmetry is easy to miss.
- The lazy path stores a raw `gimple *`, so its validity depends on the statement remaining alive until emission.
- The class stores its own `tree_logical_location_manager` by value, which is simple but could become heavier if that manager grows.

## Test/build signals
- No local tests or assertions are present in the header.
- The main build signal is successful interaction with the diagnostics lazy-path framework and with the `.cc` implementation of `make_inner_path`.
