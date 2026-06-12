# Research: sources/gcc/gcc/testsuite/c-c++-common/tm/safe-1.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets transactional-memory parsing, diagnostics, or lowering paths.

## Important APIs/Data Structures
- Locally defined functions: `__attribute__`.
- Attributes appear in the source, including `transaction_safe`, `transaction_pure`, `transaction_callable`, `transaction_unsafe`, `transaction_may_cancel_outer`, `const`.
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `__attribute__`: terminates via `exit`; calls `foo`, `ts`, `tp`. `__attribute__`: calls `bar`, `ts`, `tp`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fgnu-tm"`; `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe indirect function call"`; `dg-error "unsafe indirect function call"`; `dg-error "unsafe indirect function call"`; `dg-error "'asm' not allowed"`; ....
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "unsafe function call"`; `dg-error "unsafe function call"`; `dg-error "unsafe indirect function call"`; `dg-error "unsafe indirect function call"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fgnu-tm"`.
