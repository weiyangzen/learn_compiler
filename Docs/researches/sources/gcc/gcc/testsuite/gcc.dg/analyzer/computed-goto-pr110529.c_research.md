# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/computed-goto-pr110529.c

## Purpose
This file is a GCC analyzer testsuite input focused on computed-goto / labels-as-values control flow and analyzer path feasibility on indirect jumps. It encodes the scenario through `foo`, `main`. The expected signal is expressed through diagnostics such as `"TRUE"`; `"dereference of NULL"`; `"path"`; `"path"`; `"path"`.

## Important APIs/Data Structures
Defined functions: `foo`, `main`. Notable called APIs/builtins: `__analyzer_dump_path`, `__analyzer_eval`. Analyzer-only hooks: `__analyzer_dump_path`, `__analyzer_eval`.

## Control Flow
The scenario is split across 2 defined functions, led by `foo`, `main`. Control flow uses 1 `goto` construct to force distinct analyzer states. The file also asks the analyzer to expose internal path/state information, so control-flow shape matters to the expected diagnostics. Non-structured jumps are part of the test surface, exercising CFG construction beyond plain C branches.

## Dependencies
Includes: `../../gcc.dg/analyzer/analyzer-decls.h`. Quoted local/test headers are part of the file contract: `../../gcc.dg/analyzer/analyzer-decls.h`. Execution context is constrained by directives such as `dg-require-effective-target label_values`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_dump_path`, `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
Primary regression risk is loss of precision around NULL dereference/use, path/debug output, which would show up as missing warnings, changed note paths, or new false positives. Non-trivial language/target features are involved, so CFG lowering and target-specific modeling are part of the risk surface.

## Test/Build Signals
dg-require-effective-target: `label_values`. dg-warning: `"TRUE"`; `"dereference of NULL"`. dg-message: `"path"`; `"path"`; `"path"`.
