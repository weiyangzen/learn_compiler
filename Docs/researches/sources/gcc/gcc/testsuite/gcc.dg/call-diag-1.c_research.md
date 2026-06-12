# Research: sources/gcc/gcc/testsuite/gcc.dg/call-diag-1.c

## Purpose
Verifies that a non-compatible function-pointer cast does not suppress the ordinary argument-count diagnostic for the resulting call expression.

## Important APIs/Data Structures
Defined functions: `bar`.

## Control Flow
Each helper function contains one call expression. The test never runs; success is determined entirely by whether semantic analysis emits the expected primary diagnostic and, where relevant, keeps any cast-compatibility warning attached.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "", dg-error "too few arguments to function"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
Diagnostic ordering is the main risk. A future change that suppresses the primary error in favor of a cast warning, or vice versa, would regress user feedback while still compiling nothing.

## Test/Build Signals
Compile-only test. Key options: `dg-options ""`.
