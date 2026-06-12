# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/lexing.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Lexing`. Defines lexer-buffer state, source positions, lexeme extraction, and the runtime engine interface used by generated lexers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 3 type declarations, 18 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `position`, `lexbuf`, and `lex_tables`.
- Key callable entry points: `dummy_pos`, `from_channel`, `from_string`, `from_function`, `lexeme`, `lexeme_char`, `lexeme_start`, `lexeme_end`, `lexeme_start_p`, and `lexeme_end_p`.

## Control Flow
Callers construct a `lexbuf`, generated lexer engines advance positions through refill callbacks and DFA tables, and downstream parser logic inspects the current lexeme/positions.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates directly with ocamllex-generated tables, parser front ends, source-location tracking, and refill hooks over channels or custom readers.

## Risks
Position bookkeeping, refill behavior, and generated-table/runtime compatibility are the main sources of subtle bugs.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Lexing` signature for the `4.06` directory.
- Surface metrics for regression spotting: 3 type declarations, 18 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
