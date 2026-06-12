# Research: sources/distcc/include_server/macro_eval.py

## Purpose
This module implements a conservative, multi-valued approximation of C preprocessor macro expansion. It exists to resolve computed includes such as `#include MACRO(...)` into a superset of possible header paths without needing full preprocessing control-flow evaluation.

## Important APIs/Data Structures
- Helper functions:
  - `_BigUnion(list_of_sets)`
  - `_PrependToSet(expr, expr_set)`
  - `_SubstituteSymbolInString(x, y, str)`
  - `_ParseArgs(string, pos)`
  - `_MassageAccordingToPoundSigns(string)`
- Core evaluators:
  - `_EvalExprHelper(expr, symbol_table, disabled)`
  - `EvalExpression(expr, symbol_table)`
  - `ResolveExpr(includepath_map_index, resolve, expr, currdir_idx, searchdir_idx, quote_dirs, angle_dirs, symbol_table)`
- Regexes:
  - `SINGLE_POUND_RE`
  - `DOUBLE_POUND_RE`
  - `SYMBOL_RE`

## Control Flow
`EvalExpression()` delegates to `_EvalExprHelper()` with an empty disabled-symbol set. `_EvalExprHelper()`:
1. Finds the next symbol token.
2. Parses function-like actual arguments if present.
3. If the symbol is undefined, recursively evaluates the remainder of the string unchanged.
4. If defined, it considers both leaving the symbol unexpanded and expanding through every candidate object-like or function-like definition.
5. Function-like definitions recursively expand arguments, substitute formal parameters, apply `#` and `##` handling, and reevaluate the resulting expansion plus suffix.
6. Disabled-symbol tracking prevents immediate recursive re-expansion loops.

`ResolveExpr()` then:
1. Runs `EvalExpression()` on a computed-include expression.
2. Recognizes outputs that look like `"file"` or `<file>`.
3. Resolves those through `BuildStatCache.Resolve()` using quote or angle search paths.
4. Collects unresolved identifiers from non-include-like outputs as support symbols for analyzer invalidation logic.

## Dependencies
- Local modules: `basics`, `parse_file`, `statistics`
- Stdlib: `re`

## Integration Points
- `include_analyzer_memoizing_node.py` uses `ResolveExpr()` for computed includes and feeds the returned symbol set into `SupportRecord`.
- `parse_file.py` provides `INCLUDE_STRING_RE`, which is reused to recognize macro-expansion results that denote includes.

## Risks
- The module intentionally deviates from exact CPP semantics: no whitespace insertion, retokenization after each intermediate expansion, limited handling of nested parentheses in certain contexts, and incomplete quote/paren handling for character literals.
- Because it over-approximates all seen macro definitions as simultaneously possible, it can produce spurious include candidates; correctness depends on false positives being harmless and false negatives being rare.
- The `opt_consider_unexpanded_macro_fns` performance knob can suppress valid outcomes in edge cases involving accidental function-like macro collisions.

## Test/Build Signals
- `macro_eval_test.py` directly covers helper functions, object-like and function-like expansion, `#`/`##` behavior, the unsafe performance option, known CPP divergences, and `ResolveExpr()`.
- `include_analyzer_test.py` provides integration evidence that computed includes found through this module drive actual closure updates and cache invalidation.
