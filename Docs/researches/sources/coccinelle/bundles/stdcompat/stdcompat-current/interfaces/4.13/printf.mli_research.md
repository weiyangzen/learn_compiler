# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/printf.mli

## Purpose
Exposes typed printf-style formatting combinators targeting channels, buffers, strings, and continuation-based sinks.

The signature declares 0 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 13 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `fprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `printf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `bprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `kfprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `ksprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `kprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `eprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.

## Control Flow
Format strings drive a typed continuation pipeline that emits into channels, buffers, or strings while composing output through the format engine.

## Dependencies
- Cross-module references to `Buffer`.
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The typed format/scanning signatures integrate directly with channels, buffers, strings, and the compiler-checked `format*` descriptors that downstream modules embed in their own APIs.

## Risks
- Format strings are statically typed, but control still flows through side-effecting output channels or buffers.
- Continuation-based variants can hide when flushing or final output actually occurs.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/printf.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
