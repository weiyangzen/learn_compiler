# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/stream.mli

## Purpose
Defines parser-oriented lazy streams, destructive consumption primitives, and parser helper exceptions.

The signature declares 1 type definition(s), 2 exception(s), 0 nested module or module-type item(s), 21 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Failure` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Error` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `from` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_list` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_bytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_channel` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `iter` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type !'a t`.

## Control Flow
Streams are pulled element by element, with parser-oriented peek/junk/next operations advancing mutable stream state and parser helpers raising control exceptions on mismatch.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The module forms parser-toolchain glue: generated lexers/parsers or hand-written stream consumers depend on these exact types and exceptions to compose correctly.

## Risks
- Streams are lazily consumed and often destructive, making replay and backtracking non-trivial.
- Parser helper exceptions and hidden pull-based IO can obscure where failure originated.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/stream.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
