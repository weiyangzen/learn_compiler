# Research: sources/bison/examples/c/glr/c++-types.y

## Purpose
This grammar demonstrates GLR parsing on an intentionally ambiguous subset of C++ declarations and expressions. Its purpose is to show how Bison can preserve and merge multiple parses while still constructing printable syntax trees.

## Important APIs/Data Structures
Key interfaces include `%define api.pure`, `%header`, `%locations`, `%debug`, `%define parse.error detailed`, `%expect-rr 1`, semantic union type `node_t`, tokens `TYPENAME` and `ID`, and helper functions `new_nterm`, `new_term`, `free_node`, `node_to_string`, `node_print`, `stmt_merge`, `yylex`, and `yyerror`. The `node_t` union doubles as both terminal and nonterminal tree storage with reference-count-like `parents` bookkeeping.

## Control Flow
The grammar recognizes statements that may parse as declarations or expressions and uses GLR conflict handling plus `stmt_merge` to keep both interpretations. `yylex` performs location-aware scanning from a `FILE *input`, helper constructors build tree nodes, `process` selects stdin or a named file, and `main` iterates over command-line inputs while optionally enabling `yydebug`.

## Dependencies
It depends on standard C library headers, on the generated GLR parser runtime, and on Bison features such as locations, detailed errors, and merge functions. Memory management is manual and intertwined with the parse-tree representation.

## Integration Points
This file integrates with the standalone and Automake GLR build rules and is exercised by `c++-types.test`. It is also a consumer of GLR-specific code paths in Bison's generated C skeleton, especially for ambiguous reductions and merge handling.

## Risks
The main risk is memory ownership during ambiguous parse construction: `parents` counts must be updated consistently so merged subtrees are freed exactly once. The lexical classifier that splits identifiers into `TYPENAME` vs `ID` is another fragile point because it intentionally drives ambiguity.

## Test/Build Signals
Signals include `%expect-rr 1`, which documents an intentional reduce/reduce conflict, runtime `-p`/`YYDEBUG` support, and printed tree forms produced by `node_print`/`node_to_string`. Successful execution on both stdin and file inputs is part of the example's contract.
