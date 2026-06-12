# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/genlex.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Genlex`. Defines a generic lexer generator that tokenizes streams using configurable keyword sets. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 1 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `token`.
- Key callable entry points: `make_lexer`.

## Control Flow
Users instantiate a lexer from a keyword set, feed it a character stream, and then consume the resulting token stream in parser code.

## Dependencies
- signature-visible module references: `Stream`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with `Stream` consumers and lightweight parser stacks that do not use generated lexers.

## Risks
The generic lexer is simple but limited; token-classification mismatches and stream-consumption order are the main pitfalls.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Genlex` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 1 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
