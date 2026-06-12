# Research: sources/gcc/gcc/testsuite/gcc.dg/call-diag-2.c

## Purpose
Verifies diagnostics when a call expression yields `const void` or an incomplete struct result, including the interaction with non-compatible cast warnings.

## Important APIs/Data Structures
Defined functions: `g1, g2, g3, g4`. Declared data types: `s`.

## Control Flow
Each helper function contains one call expression. The test never runs; success is determined entirely by whether semantic analysis emits the expected primary diagnostic and, where relevant, keeps any cast-compatibility warning attached.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=gnu99 -pedantic-errors", dg-error "qualified void", dg-error "invalid use of undefined type", dg-warning "function called through a non-compatible type" "cast" { target *-*-*`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
Diagnostic ordering is the main risk. A future change that suppresses the primary error in favor of a cast warning, or vice versa, would regress user feedback while still compiling nothing.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=gnu99 -pedantic-errors"`.
