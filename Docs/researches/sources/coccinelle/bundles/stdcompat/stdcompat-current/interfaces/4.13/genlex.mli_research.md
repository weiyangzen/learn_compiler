# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/genlex.mli

## Purpose
Defines a generic lexer that tokenizes streams into keywords, identifiers, numbers, strings, and punctuation.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 1 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `make_lexer` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type token`.

## Control Flow
A stream-producing lexer repeatedly pulls characters, classifies them against keyword tables, and emits token constructors for downstream parsers.

## Dependencies
- Cross-module references to `Stream`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The module forms parser-toolchain glue: generated lexers/parsers or hand-written stream consumers depend on these exact types and exceptions to compose correctly.

## Risks
- Generic tokenization is convenient but fragile for grammars that need context-sensitive lexing.
- Keyword tables and stream consumption order directly affect parser behavior.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/genlex.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
