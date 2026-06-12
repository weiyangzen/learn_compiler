# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/wholeprogram-2.c

## Purpose
This file is a whole-program optimization regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It checks that whole-program assumptions unlock the intended IPA or inlining transform without changing behavior.

## Important APIs/data structures
Compiler attributes exercised: `externally_visible`. Important called APIs: `externally_visible_function`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. It is tied to GCC internal dumps or assembler output, so pass naming and emitted textual markers are part of the test contract. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn. Attribute handling is significant here; changes around `externally_visible` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-options`: `"-O2 -fdump-tree-optimized -fwhole-program"`.
