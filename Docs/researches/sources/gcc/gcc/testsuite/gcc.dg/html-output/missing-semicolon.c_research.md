# Research: sources/gcc/gcc/testsuite/gcc.dg/html-output/missing-semicolon.c

## Purpose
Deliberately broken C fixture that drives a deterministic compiler diagnostic used by the paired HTML-output validation test.

## Important APIs/Data Structures
- Key entry points/functions: `missing_semicolon`.

## Control Flow
The file is organized around `missing_semicolon`. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-fdiagnostics-add-output=experimental-html:javascript=no" `, `dg-error "expected ';' before '.' token" `, `dg-final { run-html-pytest missing-semicolon.c "missing-semicolon.py" `.
- Integration point is indirect: this file is fed to GCC to produce the diagnostic stream that the paired Python harness inspects.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-fdiagnostics-add-output=experimental-html:javascript=no" `, `dg-error "expected ';' before '.' token" `, `dg-final { run-html-pytest missing-semicolon.c "missing-semicolon.py" `.
- Size signal: 13 source line(s), 1 named function definition(s), 0 loop(s), 0 conditional(s).
