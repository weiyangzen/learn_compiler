# Research: sources/coccinelle/engine/flag_matcher.ml

## Purpose
This file centralizes mutable switches that tune matcher behavior and matcher-oriented debugging. It is stateful configuration, not algorithmic logic.

## Important APIs/Data Structures
- Boolean refs such as `debug_engine`, `verbose_matcher`, `disallow_nested_exps`, `only_return_is_error_exit`, and `allow_inconsistent_paths`.
- `useEU` gates whether more complex CTL formulas are preferred.
- `show_misc` and `show_transinfo` control diagnostic output from matching and transformation-adjacent code.

## Control Flow
There is no control flow beyond initialization of global refs. Other modules read these refs during matching and AST-to-CTL processing to enable or suppress behaviors.

## Dependencies
The file is self-contained and depends only on OCaml references. Its meaning comes from consumers such as `pattern_c.ml`, `transformation_c.ml`, and comments referencing `asttoctl2.ml`.

## Integration Points
`enter.ml` binds command-line options like `--disallow-nested-exps`, `--disallow-nested-types`, `--allow-inconsistent-paths`, and verbose-engine controls onto these refs. `pattern_c.ml` reads the nested-match flags directly while traversing candidate ASTs.

## Risks
Because these are global refs, behavior is process-global and order-sensitive. Reuse from OCaml code requires explicit reset logic elsewhere; otherwise settings can leak across runs or tests.

## Test/Build Signals
There are no direct tests in this file. The best signals are option coverage in `enter.ml` and matcher behavior exercised indirectly by engine and end-to-end tests.
