# Research: sources/coccinelle/cocci.ml

## Purpose
This file is Coccinelle’s central semantic-patch engine driver. It bridges parsing, control-flow construction, CTL translation, script execution, matching, transformation, merge-variable handling, and final output production for a set of source files driven by one SmPL program.

## Important APIs/Data Structures
- Parsing/AST pipeline functions:
  - `cprogram_of_file`
  - `cprogram_of_file_cached`
  - `sp_of_file`
  - `ast_to_flow_with_error_messages`
  - `ctls_of_ast`
- User-visible engine entrypoints:
  - `pre_engine`
  - `worth_trying`
  - `full_engine`
  - `post_engine`
  - `check_duplicate_modif`
- Memoization tables:
  - `_hparse`: caches parsed semantic patch results keyed by `(file, iso)` plus virtual-rule environment snapshots.
  - `_h_ocaml_init`: ensures generated OCaml scripts are prepared/loaded once.
- Core types:
  - `merge_vars = string array list * string array list`
  - `cocci_info = toplevel_cocci_info list * bool`
  - `constant_info`: token/indexing hints used by `worth_trying`
  - `file_info`, `toplevel_c_info`, `rule_info`, and several `*_cocci_info_*` records describing loaded rules, files, and script metadata.
- Main loops:
  - `prepare_cocci`
  - `prepare_c`
  - `bigloop`
  - `initial_final_bigloop`

## Control Flow
1. `pre_engine2` loads the SmPL file, resolves the optional iso file, parses the semantic patch via `sp_of_file`, converts rules into CTL, prepares internal rule metadata, and runs initialization scripts per language.
2. `worth_trying2` uses precomputed token hints to cheaply decide whether candidate files are worth full processing.
3. `full_engine2` chooses include parsing strategy, parses and annotates C/header inputs, runs the main `bigloop` matching/transformation engine, unparses modified outputs into temp files, and collects merge-variable payloads.
4. `post_engine2` replays final scripts with merge-variable state restored, flushes Python/OCaml script outputs, and finalizes side effects.
5. `check_duplicate_modif2` deduplicates or rejects conflicting results when the same physical file is transformed through multiple driver contexts.

## Dependencies
- Internal modules across the Coccinelle pipeline: `Parse_c`, `Parse_cocci`, `Control_flow_c_build`, `Asttoctl2`, `Asttomember`, `Prepare_ocamlcocci`, `Pycocci`, `Includes`, `Compare_c`, `Unparse_c`, `Flag_*`, and many more via `open Common`.
- Relies heavily on global mutable flags and shared engine state from modules such as `Flag`, `Iteration`, `Data`, and parsing/type-annotation infrastructure.
- Uses external shell utilities indirectly for `diff` and file comparisons through `Common.cmd_to_list`.

## Integration Points
- Exposes the main library-style engine contract described in `cocci.mli`.
- Drives both C matching/transformation and script-language hooks, including Python and OCaml rule execution.
- Consumes parsed SmPL ASTs and C ASTs from other subsystems, and produces transformed file paths plus merge-variable payloads for finalization.
- Supports directory mode, cached parsing, include strategies, and generated patch display, so many CLI features ultimately funnel through this file.

## Risks
- Large amounts of global mutable state make reentrancy, parallel embedding, and failure recovery difficult.
- The engine uses many heuristics and partial failure behaviors: parse fallbacks, include strategy choices, typed-metavar detection, and dependency interpretation can change semantics subtly.
- There are multiple `Option`-like implicit invariants, side-effectful script callbacks, and temp-file workflows that can fail in ways not locally obvious.
- Memoization keyed against virtual-rule state improves performance but raises correctness risk if any relevant state is omitted from cache invalidation.

## Test/Build Signals
- Strong build signal: this file is the heart of the transformation engine and would be exercised by essentially all `spatch` integration tests.
- Functions like `show_or_not_diff`, `show_or_not_ctl_text`, and profiling wrappers indicate extensive debugging and regression investigation support.
- CI scripts invoking `spatch.opt --ctestall` and related commands implicitly stress this file’s main paths.
