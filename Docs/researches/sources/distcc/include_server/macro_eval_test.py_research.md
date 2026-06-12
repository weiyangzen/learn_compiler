# Research: sources/distcc/include_server/macro_eval_test.py

## Purpose
This unittest module is the executable specification for the macro evaluator’s approximate semantics. It validates helper routines, macro expansion behavior, the unsafe performance option, known semantic limitations, and computed-include resolution against test fixtures.

## Important APIs/Data Structures
- `MacroEvalTest`
- Directly tested functions:
  - `_SubstituteSymbolInString`
  - `_MassageAccordingToPoundSigns`
  - `_ParseArgs`
  - `_PrependToSet`
  - `_BigUnion`
  - `EvalExpression`
  - `ResolveExpr`

## Control Flow
`setUp()` creates a fresh cache bundle and path maps. Tests then:
1. Validate helper transformations and regex-adjacent argument parsing.
2. Assert exact expansion sets for object-like macros, function-like macros, recursive references, stringification, token pasting, and nested macro chains.
3. Toggle `basics.opt_consider_unexpanded_macro_fns = False` and show the narrower but faster semantics, including two documented edge cases.
4. Capture a known CPP divergence around whitespace insertion using an example from GCC internals.
5. Parse `test_data/more_macros.c`, then resolve `TEMPLATE_VARNAME(foo)` into an actual fixture include via `ResolveExpr()`.

## Dependencies
- Local modules: `basics`, `parse_file`, `cache_basics`, `macro_eval`
- Stdlib: `os`, `shutil`, `tempfile`, `unittest`

## Integration Points
- Builds symbol tables through `parse_file.ParseFile`, which mirrors production computed-include flow.
- Uses `SetUpCaches` and `BuildStatCache.Resolve()` for the final `ResolveExpr()` test, tying macro expansion to real include resolution.

## Risks
- The tests lock in the module’s approximation semantics, not full CPP behavior; passing them does not mean exact preprocessor fidelity.
- Some assertions intentionally encode surprising or overly broad result sets, so future refactors must distinguish “bug fix” from “contract change.”
- The unsafe-option tests show real correctness loss is acceptable in some configurations, which can mask regressions if expectations are misunderstood.

## Test/Build Signals
- Primary unit signal for computed-include macro semantics.
- Especially valuable for guarding the performance/correctness tradeoff around `opt_consider_unexpanded_macro_fns`.
