# Research: sources/coccinelle/cocci.mli

## Purpose
This interface defines the supported embedding API for the core Coccinelle engine. It documents the staged workflow for semantic-patch execution: preprocess the SmPL program, cheaply filter files, run the full engine, then execute finalization logic.

## Important APIs/Data Structures
- Abstract type `cocci_info`: opaque prepared-engine state carried from `pre_engine` into `full_engine` and `post_engine`.
- `constant_info`:
  - grep tokens
  - glimpse tokens
  - coccigrep/gitgrep query tuple
  - `Get_constants2.combine option`
  This packages search/indexing hints for the `worth_trying` fast path.
- `merge_vars = string array list * string array list`
- `union_merge_vars : merge_vars -> merge_vars -> merge_vars`
- Main functions:
  - `pre_engine : (filename * filename) -> cocci_info * constant_info`
  - `worth_trying : (filename * Parse_c.line_restriction list option) list -> constant_info -> bool`
  - `full_engine : cocci_info -> (filename * Parse_c.line_restriction list option) list -> (filename * filename option) list * merge_vars`
  - `post_engine : cocci_info -> merge_vars -> unit`
  - `check_duplicate_modif : (filename * filename option) list -> (filename * filename option) list`
  - `sp_of_file : ...` exposing the low-level parsed SmPL product and metadata tuple
  - `normalize_path : string -> string`

## Control Flow
1. A caller prepares one semantic patch and iso-file pair using `pre_engine`.
2. The caller optionally runs `worth_trying` against candidate files to skip hopeless work.
3. `full_engine` transforms the selected files and returns output temp files plus merge-variable state.
4. `post_engine` runs final scripts and merge handling after all file processing.
5. `check_duplicate_modif` resolves or rejects duplicate file results before callers apply or report them.

## Dependencies
- Depends on types from `Parse_c`, `Ast_cocci`, `Str`, and `Get_constants2`.
- Encodes Coccinelle’s multi-stage engine assumptions into the public contract.

## Integration Points
- This is the library surface that CLI code or OCaml embedding code should depend on instead of reaching into `cocci.ml` internals.
- The exported `sp_of_file` makes it possible for advanced callers to access the parsed semantic-patch representation directly, although its tuple shape is intentionally dense and implementation-oriented.

## Risks
- The `sp_of_file` return type is very large and structurally brittle, which makes external use error-prone.
- Opaque `cocci_info` helps preserve invariants, but the API still exposes a stateful, order-dependent workflow that callers must follow correctly.
- `filename option` results in `full_engine` require callers to distinguish “no change” from “transformed output file” carefully.

## Test/Build Signals
- The staged interface is a clear signal that callers are expected to amortize semantic-patch preparation across many source files.
- Interface compilation provides strong consistency checking against the engine implementation.
