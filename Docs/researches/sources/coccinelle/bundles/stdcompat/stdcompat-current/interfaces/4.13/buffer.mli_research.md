# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/buffer.mli

## Purpose
Defines an extensible byte buffer abstraction for incremental string construction and formatted output sinks.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 40 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `create` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `contents` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_bytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sub` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `blit` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `nth` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `length` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `clear` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.

## Control Flow
Callers append incrementally into a mutable sink, then read or flush the accumulated contents. Formatting functions often treat the buffer as an output backend.

## Dependencies
- Cross-module references to `Seq`.
- Cross-module references to `Uchar`.
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Buffers are mutable and grow over time, so shared ownership can create unexpected output interleavings.
- Some operations can reallocate or copy large payloads if used in hot paths.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/buffer.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
