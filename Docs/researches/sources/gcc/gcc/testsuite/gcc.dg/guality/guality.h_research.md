# Research: sources/gcc/gcc/testsuite/gcc.dg/guality/guality.h

## Purpose
Shared guality harness header that defines the debug-quality checking macros, runtime helpers, and GDB-facing protocol used by the surrounding guality tests.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Important data shapes: `guality_counter`, `gualchk_t`.
- Notable macros/constants: `GUALITY_TEST`, `GUALCVT`, `GUALCHKXPRVAL`, `GUALCHKXPR`, `GUALCHKVAL`, `GUALCHKFLA`, `GUALCHK`, `GUALITY_GDB_DEFAULT`, and 3 more.
- Compiler builtins under test: `__builtin_choose_expr`, `__builtin_types_compatible_p`, `__builtin_classify_type`, `__builtin_alloca`.

## Control Flow
Control flow is harness-oriented: setup code configures debugger interaction, helper routines establish observation points, and macro-expanded checkpoints serialize runtime state into values that GDB can compare against source expressions.

## Dependencies
- Included headers/modules: `stdio.h`, `stdlib.h`, `string.h`, `stdint.h`, `unistd.h`, `sys/prctl.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- Integration point is the guality runtime/GDB protocol, where macros create debugger observation points and the testsuite compares optimized debug info against live execution state.

## Risks
- Debug-quality tests are timing- and tooling-sensitive because they rely on debugger visibility, optimization barriers, and variable liveness at precise source locations.

## Test/Build Signals
- No `dg-*` directives were found in the file body, so build/run behavior is likely inherited from a neighboring harness or default testsuite rule.
- Size signal: 404 source line(s), 2 named function definition(s), 8 loop(s), 21 conditional(s).
- Runtime oracle signal: 0 assert call(s) and 5 abort path(s) are present, indicating executable self-checks rather than pure compile-only coverage.
- Builtin signal: `__builtin_choose_expr`, `__builtin_types_compatible_p`, `__builtin_classify_type`, `__builtin_alloca` appears directly in the source, so the test reaches specific frontend or expansion hooks.
