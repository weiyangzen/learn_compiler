# Research: sources/gcc/gcc/testsuite/c-c++-common/raw-string-directive-3.c

## Purpose
Preprocessor/raw-string interaction test. The file stresses how raw string literals coexist with directives, line splicing, and tokenization boundaries so GCC does not mis-handle embedded directive-like text.

## Important APIs/Data Structures
- Pragmas used directly in the source: `#pragma message R""`

## Control Flow
- The translation unit is mostly declarative. Control is driven by preprocessing directives and compiler expectations rather than a long runtime path.
- Validation relies on diagnostic expectation comments.

## Dependencies
- The file is largely self-contained and does not require external headers beyond compiler-provided builtins and predefined macros.
- Compiler-specific dependencies include GCC pragmas.

## Integration Points
- Primary integration point: the GCC DejaGnu testsuite harness interprets the `dg-*` comments and decides whether this source is compiled, run, or inspected through dumps/diagnostics.
- This file is part of the `raw-string-directive` family in the assignment, so its behavior is meant to be read alongside 3 sibling case(s) that exercise nearby variants of the same bug or feature.

## Risks
- The test is intentionally narrow, so any change in parser wording, optimization canonicalization, or target defaults can make it fail even when the underlying behavior is still mostly correct.
- Pragmas/attributes make the case sensitive to option scoping and front-end bookkeeping, which can regress when unrelated warning, target, or optimization plumbing changes.

## Test/Build Signals
DejaGnu directives observed:
- `{ dg-options "-std=gnu99" { target c } }`
- `{ dg-options "-std=c++11" { target c++ } }`
- `{ dg-error "invalid new-line in raw string delimiter" "" { target *-*-* } .+4 }`
- `{ dg-error "unterminated raw string" "" { target *-*-* } .+3 }`
- `{ dg-error "stray 'R' in program" "" { target *-*-* } .+2 }`
- `{ dg-warning "expected a string" "" { target *-*-* } .+1 }`
- The file encodes diagnostic expectations directly in comments, which is a strong signal that wording/location stability matters for the test.
