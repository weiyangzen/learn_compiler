# Research: sources/gcc/gcc/d/dmd/json.h

## Purpose
Declares the JSON emission interface for module metadata and the parser hook that maps field-name strings to `JsonFieldFlags`.

## Important APIs/data structures
`dmd::json_generate(Modules &, OutBuffer &)` is the main emitter. `tryParseJsonField` maps a textual field selector to the bitmask enum declared in `globals.h`.

## Control flow
Expected flow is: command-line parsing selects JSON fields into `Global.params.jsonFieldFlags`, then a caller invokes `json_generate` over a module list and writes structured output to an `OutBuffer`.

## Dependencies
Depends on `arraytypes.h` for `Modules`, `globals.h` for `JsonFieldFlags`, and forward-declares `OutBuffer`.

## Integration points
Sits at the artifact boundary alongside `hdrgen.h`. It consumes module-level semantic state and compiler configuration from `globals.h`, then produces machine-readable output for external tooling.

## Risks
The public API is narrow, so mismatches between supported field names and the bitmask enum would only surface at runtime. JSON output usually needs stable schema semantics, which makes enum churn risky for external tools.

## Test/build signals
Build signal is simple linkage against `Modules` and `OutBuffer`. Functional signals are correct field-name parsing and valid JSON emission matching the selected module/compiler/build/semantic sections.
