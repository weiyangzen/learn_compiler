# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/params-2.c

## Purpose
Checks parameter-state propagation into the analyzer's symbolic model, usually to ensure argument facts survive function entry and later control-flow decisions.

## Important APIs and Data Structures
- Defined test entry points: `ensure_equal`, `test`.
- Key runtime/library operations: `abort`.
- Analyzer-only probes: `__analyzer_eval`.

## Control Flow
The main flow in `ensure_equal, test` splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `stdlib.h`, `analyzer-decls.h`.
- Relies on GCC's analyzer test declarations for helpers such as `__analyzer_eval`, `__analyzer_dump_exploded_nodes`, and related introspection hooks.

## Integration Points
- Integrates with DejaGnu through `dg-warning`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- Analyzer integration is explicit through `__analyzer_eval`, which turns internal symbolic facts into testable textual output.

## Risks
- Risk is mostly around analyzer precision drift: if symbolic facts merge earlier or later than before, the expected warning text can change.

## Test/Build Signals
- Directives present: `dg-warning`.
- Expected diagnostic themes include `UNKNOWN`, `TRUE`.
