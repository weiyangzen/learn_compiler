# Research: sources/gcc/gcc/testsuite/c-c++-common/pragma-diag-12.c

## Purpose
Directive test for `#pragma GCC diagnostic` handling. The file checks that warning state changes, push/pop behavior, and local suppression or re-enablement apply at the right points in preprocessing and parsing.

## Important APIs/Data Structures
- Global data/symbols: `__DATE__`
- Pragmas used directly in the source: `#pragma GCC diagnostic push`, `#pragma GCC diagnostic ignored "-Wdate-time"`

## Control Flow
- The translation unit is mostly declarative. Control is driven by preprocessing directives and compiler expectations rather than a long runtime path.
- Validation relies on dump/assembly pattern matching, diagnostic expectation comments.

## Dependencies
- The file is largely self-contained and does not require external headers beyond compiler-provided builtins and predefined macros.
- Compiler-specific dependencies include GCC pragmas.

## Integration Points
- Primary integration point: the GCC DejaGnu testsuite harness interprets the `dg-*` comments and decides whether this source is compiled, run, or inspected through dumps/diagnostics.

## Risks
- The test is intentionally narrow, so any change in parser wording, optimization canonicalization, or target defaults can make it fail even when the underlying behavior is still mostly correct.
- Pragmas/attributes make the case sensitive to option scoping and front-end bookkeeping, which can regress when unrelated warning, target, or optimization plumbing changes.

## Test/Build Signals
DejaGnu directives observed:
- `{ dg-do compile }`
- `{ dg-options "-E -Wdate-time" }`
- `const char *date2 = __DATE__;  { dg-warning "__DATE__" }`
- `{ dg-final { scan-assembler "#pragma GCC diagnostic push" } }`
- `{ dg-final { scan-assembler "#pragma GCC diagnostic ignored \"-Wdate-time\"" } }`
- `{ dg-final { scan-assembler "#pragma GCC diagnostic pop" } }`
- The file contains `dg-final` checks, so success depends on post-compilation dump or assembly inspection in addition to compilation.
- The file encodes diagnostic expectations directly in comments, which is a strong signal that wording/location stability matters for the test.
- This is compile-only coverage; pass/fail is determined without executing a produced binary.
