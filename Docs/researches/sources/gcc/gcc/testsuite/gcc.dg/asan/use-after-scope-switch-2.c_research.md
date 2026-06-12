# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-switch-2.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-switch-2`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main(int argc, char **argv).

## Control Flow
Defines 1 function(s): main. Observable branching/iteration constructs: switch x1, for x1, return x1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: run. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: // { dg-do run } | // { dg-additional-options "-fdump-tree-gimple" } | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(UNPOISON, &a, \[0-9\]\\);" 2 "gimple" } }  */ | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(UNPOISON, &b, \[0-9\]\\);" 2 "gimple" } }  */ | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(UNPOISON, &c, \[0-9\]\\);" 2 "gimple" } }  */ | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(POISON, &a, \[0-9\]\\);" 1 "gimple" } }  */ | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(POISON, &b, \[0-9\]\\);" 1 "gimple" } }  */ | /* { dg-final { scan-tree-dump-times "ASAN_MARK \\(POISON, &c, \[0-9\]\\);" 1 "gimple" } }  */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=6, target-requirements=0, option-blocks=1, skip-rules=0.
