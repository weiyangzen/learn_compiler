# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/named-constants-via-macros-traditional.c

## Purpose
Tests the named-constant reporting path that decodes macro-provided values for analyzer state machines, including malformed or unavailable macro definitions.

## Important APIs and Data Structures
- Defined test entry points: `test_sm_fd_constants`.
- Macro surface: `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`.
- Analyzer-only probes: `__analyzer_dump_named_constant`.

## Control Flow
The main flow in `test_sm_fd_constants` is mostly straight-line code that isolates a single symbolic transition. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `analyzer-decls.h`.
- Relies on GCC's analyzer test declarations for helpers such as `__analyzer_eval`, `__analyzer_dump_exploded_nodes`, and related introspection hooks.

## Integration Points
- Integrates with DejaGnu through `dg-additional-options`, `dg-warning`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- Analyzer integration is explicit through `__analyzer_dump_named_constant`, which turns internal symbolic facts into testable textual output.

## Risks
- Risk is mostly around analyzer precision drift: if symbolic facts merge earlier or later than before, the expected warning text can change.

## Test/Build Signals
- Directives present: `dg-additional-options`, `dg-warning`.
- Expected diagnostic themes include `named constant 'O_ACCMODE' has unknown value`, `named constant 'O_RDONLY' has unknown value`, `named constant 'O_WRONLY' has unknown value`.
- Extra compiler options are injected directly from the source, which means reproducing failures requires honoring those file-local flags.
