# Research: sources/coccinelle/tools/spgen/source/detect_patch.ml

## Purpose
Detects whether a rule contains patch/context markers (`*`, `+`, `-`) and records, per disjunction, which cases are patch-bearing.

## Important APIs/Data Structures
- `type t = bool * bool list Common.IntMap.t`
- `make`, `make_statement_dots`, `is_patch`, `get_disj_patch`, `filter_patch_rules`
- `patch_combiner` built from `Visitor_ast0`

## Control Flow
The module defines a visitor combiner that treats patch-bearing mcodes as interesting, special-cases disjunction nodes, merges nested maps, then folds over minus and plus trees to compute a rule-level patch flag and disjunction map.

## Dependencies
Uses `Ast0_cocci`, `Visitor_ast0`, `Visitor_ast0_types`, and `Common.IntMap`.

## Integration Points
Feeds `spgen.ml` to select only patch rules, and feeds `Snapshot`/`Disj_generator` to decide whether mixed disjunctions require split-rule generation.

## Risks
`Ast0.MIXED` is explicitly unsupported and fails. The approach depends on stable AST shape and line-number identity for disjunction lookup.

## Test/Build Signals
No dedicated tests here; correctness is reflected in whether generated context rules split disjunctions correctly and avoid false positives in regression output.
