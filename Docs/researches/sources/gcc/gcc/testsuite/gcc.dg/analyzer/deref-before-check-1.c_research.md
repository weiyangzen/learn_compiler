# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/deref-before-check-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on deref-before-check warnings and suppression of false positives in reordered or macro-heavy code. It encodes the scenario through `test_from_pr77432`, `test_1a`, `test_1b`, `test_2a`, `test_2b`, `test_3`, plus 12 more function(s). The expected signal is expressed through diagnostics such as `"check of 'a' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it"`; `"check of 'p' for NULL after already dereferencing it"`.

## Important APIs/Data Structures
Defined functions: `test_from_pr77432`, `test_1a`, `test_1b`, `test_2a`, `test_2b`, `test_3`, `test_4`, `test_5`, `__attribute__`, `test_calling_check_ptr_after_deref_1`, `test_calling_check_ptr_after_deref_2`, `test_calling_check_ptr_after_deref_3`, and 6 more. Named data structures/types: `struct s2`, `struct s3`, `struct s4`, `struct s5`. Notable called APIs/builtins: `__builtin_abort`, `err`, `__builtin_printf`, `__analyzer_check_ptr`, `__analyzer_deref_ptr`, `foo`, `bar`, `baz`. Analyzer-only hooks: `__analyzer_check_ptr`, `__analyzer_deref_ptr`.

## Control Flow
The scenario is split across 18 defined functions, led by `test_from_pr77432`, `test_1a`, `test_1b`, `test_2a`, `test_2b`, `test_3`, `test_4`, `test_5`, plus 10 more helpers. Control flow uses 18 `if` constructs to force distinct analyzer states.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
Analyzer intrinsics in use: `__analyzer_check_ptr`, `__analyzer_deref_ptr`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message`, `dg-bogus` directives.

## Risks
`dg-bogus` expectations mean over-reporting is a first-class failure mode.

## Test/Build Signals
dg-warning: `"check of 'a' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it \\\[-Wanalyzer-deref-before-check\\\]" "warning"`; `"check of 'p' for NULL after already dereferencing it"`; `"check of 'p' for NULL after already dereferencing it"`. dg-message: `"pointer 'a' is dereferenced here"`; `"pointer 'p' is dereferenced here"`; `"8: pointer 'p' is dereferenced here"`; `"pointer 'p' is dereferenced here"`; `"pointer 'p' is dereferenced here"`. dg-bogus: `"dereferenced here"`; `"dereferenced here"`; `"check of 'p' for NULL after already dereferencing it"`.
