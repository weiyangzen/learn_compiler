# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/sancov-1.c

## Purpose
Test coverage/asan interaction: - coverage instruments __asan_init ctor (thus 4 covarage callbacks) - coverage does not instrument asan-emitted basic blocks - asan considers coverage callback as "nonfreeing" (thus 1 asan store callback. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is driven mainly through `foo`.

## Important APIs/Data Structures
Functions under test: void foo(volatile int *a, int *b).

## Control Flow
Defines 1 function(s): foo. Observable branching/iteration constructs: if x1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-skip-if "" { *-*-* } { "-flto" } { "" } } */ | /* { dg-options "-fsanitize-coverage=trace-pc -fsanitize=address -fdump-tree-optimized" } */ | /* { dg-final { scan-tree-dump-times "__builtin___sanitizer_cov_trace_pc \\(\\)" 4 "optimized" } } */ | /* { dg-final { scan-tree-dump-times "__builtin___asan_report_load4 \\(" 1 "optimized" } } */ | /* { dg-final { scan-tree-dump-times "__builtin___asan_report_store4 \\(" 1 "optimized" } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=3, target-requirements=0, option-blocks=1, skip-rules=1.
