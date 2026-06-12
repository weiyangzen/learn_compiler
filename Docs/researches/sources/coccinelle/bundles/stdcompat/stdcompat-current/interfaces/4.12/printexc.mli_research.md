# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/printexc.mli

## Purpose
Defines exception formatting, backtrace capture, raw backtrace transport, and custom exception printer registration.

The signature declares 6 type definition(s), 0 exception(s), 1 nested module or module-type item(s), 26 value/external entry point(s), and 2 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Slot` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_string_default` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `print` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `catch` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `print_backtrace` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get_backtrace` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `record_backtrace` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`, `type raw_backtrace`, `type raw_backtrace_entry`, `type backtrace_slot`.
- The file exposes 2 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Exception values flow into formatting and backtrace capture functions, with optional custom printers participating when a matching exception reaches reporting paths.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Backtrace availability depends on runtime configuration and can differ between builds or execution modes.
- Custom printers must be robust because they execute during exception reporting paths.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/printexc.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- `printexc.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
