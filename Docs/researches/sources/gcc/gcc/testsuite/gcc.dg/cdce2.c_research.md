# Research: sources/gcc/gcc/testsuite/gcc.dg/cdce2.c

## Purpose
Checks the same optimization pattern for `log`, comparing an optimized return-ignored wrapper against the normal return-preserving form.

## Important APIs/Data Structures
Defined functions: `foo_opt, foo`. The important APIs are math builtins/libm entry points (`pow`, `log`, `sqrtf`), `errno`, and the DejaGnu dump scanners that inspect `cdce` and `optimized` dumps.

## Control Flow
The runtime path compares two wrappers: one discards the libm return value and one preserves it. `main` runs both through the same `test` loop, counts how often `errno` is set, and aborts if the optimized wrapper changes observable behavior; dump scans then confirm the call was shrink-wrapped.

## Dependencies
Headers: `<stdlib.h>, <math.h>, <errno.h>`. Primary DejaGnu controls: `dg-do run, dg-skip-if "doubles are floats" { "avr-*-*", dg-options "-O2 -fmath-errno -fdump-tree-cdce-details -fdump-tree-optimized -lm", dg-final { scan-tree-dump "cdce2.c:16: \[^\n\r]* function call is shrink-wrapped into error conditions\." "cdce", dg-final { scan-tree-dump "log \\(\[^\n\r]*\\); \\\[tail call\\\]" "optimized"`. Depends on libm semantics plus targets where the requested dump passes and effective-target predicates are meaningful.

## Integration Points
Bridges front-end semantics (`errno`, libm calls) with middle-end conditional dead call elimination and final tree-dump inspection. Runtime and dump-based assertions must agree for the test to pass.

## Risks
Optimization around math calls and `errno` is notoriously target- and libc-sensitive. The test guards against unsound call elimination, but it is also vulnerable to dump-text churn and platform-specific libm edge behavior.

## Test/Build Signals
Runs as an executable test. Key options: `dg-options "-O2 -fmath-errno -fdump-tree-cdce-details -fdump-tree-optimized -lm"`. Relies on post-build dump or assembler scans. Runtime success also requires `en1 == en2`, proving the optimized wrapper preserved `errno` observations.
