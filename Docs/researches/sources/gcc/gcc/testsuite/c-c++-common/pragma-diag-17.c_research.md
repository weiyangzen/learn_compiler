# Research: sources/gcc/gcc/testsuite/c-c++-common/pragma-diag-17.c

## Purpose
Directive test for `#pragma GCC diagnostic` handling. The file checks that warning state changes, push/pop behavior, and local suppression or re-enablement apply at the right points in preprocessing and parsing.

## Important APIs/Data Structures
- Pragmas used directly in the source: `#pragma GCC diagnostic push`, `#pragma GCC diagnostic ignored "-Wpedantic"`, `#pragma GCC diagnostic ignored "-Wc++14-extensions"`

## Control Flow
- The translation unit is mostly declarative. Control is driven by preprocessing directives and compiler expectations rather than a long runtime path.
- Preprocessing contributes 1 conditional branch point(s), which gate target-specific code or steer the exact token stream seen by the parser.
- Validation relies on diagnostic expectation comments.

## Dependencies
- The file is largely self-contained and does not require external headers beyond compiler-provided builtins and predefined macros.
- Compiler-specific dependencies include GCC pragmas.

## Integration Points
- Primary integration point: the GCC DejaGnu testsuite harness interprets the `dg-*` comments and decides whether this source is compiled, run, or inspected through dumps/diagnostics.

## Risks
- The test is intentionally narrow, so any change in parser wording, optimization canonicalization, or target defaults can make it fail even when the underlying behavior is still mostly correct.
- Pragmas/attributes make the case sensitive to option scoping and front-end bookkeeping, which can regress when unrelated warning, target, or optimization plumbing changes.
- Conditional compilation increases the chance of target-specific blind spots, because only some configurations instantiate every branch in the source.

## Test/Build Signals
DejaGnu directives observed:
- `{ dg-options "-pedantic-errors" }`
- `{ dg-additional-options "-std=gnu17" { target c } }`
- `{ dg-additional-options -fext-numeric-literals { target c++14 } }`
- `2.0j;				 { dg-error "imaginary" }`
- `1.0dd;			 { dg-error "decimal float" }`
- `1.0d;				 { dg-error "double constant" }`
- `0b0100;	    { dg-error "binary constant" "" { target { ! c++14 } } }`
- `1.0dd;  { dg-error "decimal floating-point" "" { target { ! dfp } } }`
- `1.0K;  { dg-bogus {fixed-point types not supported in C\+\+} "" { xfail c++ } }`
- `{ dg-error {fixed-point types not supported for this target} "" { target { c && { ! fixed_point } } } .-1 }`
- The file encodes diagnostic expectations directly in comments, which is a strong signal that wording/location stability matters for the test.
