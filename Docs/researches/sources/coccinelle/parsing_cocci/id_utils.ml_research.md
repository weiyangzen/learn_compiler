# Research: sources/coccinelle/parsing_cocci/id_utils.ml

## Purpose
This module evaluates `Get_constants2.combine` formulas against an idutils/lid index. It is an alternate scanner backend that resolves lexical requirements to candidate file lists without parsing source files.

## Important APIs/data structures
- `module GC = Get_constants2`: reuses the exported boolean formula type.
- `evaluated : (GC.combine, string list) Hashtbl.t`: memoizes subexpression results while evaluating a formula.
- `exception Out`: short-circuit for empty intersections inside `And`.
- `interpret_query : string -> GC.combine -> string list`: recursive evaluator over formula nodes using `lid`.
- `interpret : string -> GC.combine option -> string list option`: public entrypoint that resolves the configured index path, checks availability, and resets memoization.

## Control flow
1. `interpret` computes the index path from `Flag_parsing_cocci.id_utils_index`, making it absolute relative to `dir` if needed.
2. If the index file is missing, it logs guidance and returns `None`.
3. If no query formula was inferred, it logs that fact and returns `None`.
4. Otherwise `interpret_query` recursively evaluates the formula:
   - `Elem` runs `lid -f <index> -l <word> -S newline`,
   - `And` intersects child results, short-circuiting to `[]` with `Out`,
   - `Or` unions child results,
   - `Not`, `False`, and `True` are treated as impossible at this stage.
5. Memoized results are cleared with `Stdcompat.Hashtbl.reset` before returning.

## Dependencies
- `Get_constants2.combine` supplies the query algebra.
- `Common.cmd_to_list`, `Common.inter_set`, and `Common.union_set` provide shell execution and set operations.
- `Flag_parsing_cocci.id_utils_index` configures index filename resolution.
- `Sys.file_exists` and `Stdcompat.Hashtbl.reset` handle runtime environment and table cleanup.

## Integration points
- Consumes the raw formula returned by `Get_constants2.get_constants` when scanner mode is `IdUtils`.
- Emits log messages through `Common.pr2`, so backend availability is reported to users instead of silently ignored.
- Because it returns `string list option`, it can plug into the same candidate-file pipeline as grep-based backends.

## Risks
- Shelling out to `lid` assumes idutils tooling is installed and index files were generated beforehand.
- Output parsing is fragile: it expects the first `lid` line to begin with the queried word followed by a file path.
- `Not`, `True`, and `False` are considered impossible here; if earlier phases change their guarantees, this backend can fail hard.
- Memoization keys are raw formula nodes; behavior depends on structural equality of `combine`.

## Test/build signals
- The missing-index warning explicitly references `scripts/idutils_index.sh`, which is the expected setup/build signal for this backend.
- Runtime backend success is observable through `Common.pr2` diagnostics and returned file lists.
- The `.mli` exposes only `interpret`, so backend correctness is meant to be exercised via integration, not a large public API.
