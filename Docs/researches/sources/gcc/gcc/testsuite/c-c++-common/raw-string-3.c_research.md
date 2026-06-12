# Research: sources/gcc/gcc/testsuite/c-c++-common/raw-string-3.c

## Purpose
Raw string literal conformance/regression test. The source compares raw string tokens against ordinary escaped literals, often across multiple character widths, to ensure GCC preserves exact contents and delimiter semantics.

## Important APIs/Data Structures
- Preprocessor definitions: `R`, `uR`, `UR`, `u8R`, `LR`

## Control Flow
- The translation unit is mostly declarative. Control is driven by preprocessing directives and compiler expectations rather than a long runtime path.
- Validation relies on diagnostic expectation comments, a `main` entry point.

## Dependencies
- The file is largely self-contained and does not require external headers beyond compiler-provided builtins and predefined macros.

## Integration Points
- Primary integration point: the GCC DejaGnu testsuite harness interprets the `dg-*` comments and decides whether this source is compiled, run, or inspected through dumps/diagnostics.
- This file is part of the `raw-string` family in the assignment, so its behavior is meant to be read alongside 18 sibling case(s) that exercise nearby variants of the same bug or feature.

## Risks
- The test is intentionally narrow, so any change in parser wording, optimization canonicalization, or target defaults can make it fail even when the underlying behavior is still mostly correct.

## Test/Build Signals
DejaGnu directives observed:
- `{ dg-do compile }`
- `{ dg-options "-std=gnu89" { target c } }`
- `{ dg-options "-std=c++98" { target c++ } }`
- `const void	*s0	= R"(a)";	 { dg-error "was not declared|undeclared" "undeclared" }`
- `{ dg-error "expected ',' or ';'" "expected" { target c } .-1 }`
- `const void	*s1	= uR"(a)";	 { dg-error "was not declared|undeclared" "undeclared" }`
- `const void	*s2	= UR"(a)";	 { dg-error "was not declared|undeclared" "undeclared" }`
- `const void	*s3	= u8R"(a)";	 { dg-error "was not declared|undeclared" "undeclared" }`
- `const void	*s4	= LR"(a)";	 { dg-error "was not declared|undeclared" "undeclared" }`
- `const int	i0	= R'a';		 { dg-error "was not declared" "undeclared" { target c++ } }`
- `4` additional directive line(s) omitted for brevity.
- The file encodes diagnostic expectations directly in comments, which is a strong signal that wording/location stability matters for the test.
- This is compile-only coverage; pass/fail is determined without executing a produced binary.
