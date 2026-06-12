# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-9.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-9`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main(int argc, char **argv).

## Control Flow
Defines 1 function(s): main. Observable branching/iteration constructs: return x1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: run. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: // { dg-do run } | // { dg-shouldfail "asan" } | // { dg-skip-if "" { *-*-* }  { "*" } { "-O2" } } | // { dg-additional-options "-fdump-tree-asan1 -ffat-lto-objects" } | // { dg-final { scan-tree-dump-times {= \.ASAN_POISON \(\)} 1 "asan1" } } | // { dg-output "ERROR: AddressSanitizer: stack-use-after-scope on address.*(\n|\r\n|\r)" } | // { dg-output "READ of size .*" } | // { dg-output ".*'a' \\(line 12\\) <== Memory access at offset \[0-9\]* is inside this variable.*" }. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=1, target-requirements=0, option-blocks=1, skip-rules=1.
