# Research: sources/gcc/gcc/testsuite/c-c++-common/tm/safe-3.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets transactional-memory parsing, diagnostics, or lowering paths.

## Important APIs/Data Structures
- Locally defined functions: `f_first`, `__attribute__`, `test_atomic`, `f_later`.
- Attributes appear in the source, including `transaction_safe`, `transaction_may_cancel_outer`.
- Inline or top-level low-level constructs appear via `__transaction_atomic`, `__transaction_relaxed`.

## Control Flow
- Local function flow summary: `f_first`: mostly straight-line expressions/returns. `__attribute__`: calls `test_safe`, `f_extern`, `f_first`. `__attribute__`: calls `test_mco`, `f_extern`, `f_first`. `test_atomic`: calls `f_extern`, `f_first`, `f_later`. `f_later`: calls `f_first`, `test_safe`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fgnu-tm"`; `dg-add-options bind_pic_locally`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fgnu-tm"`.
