# Research: sources/gcc/gcc/testsuite/gcc.dg/declspec-8.c

## Purpose
This file is a GCC testsuite case for __declspec parsing and semantics. It uses struct definitions and references, union layout or access, inline function debug attribution to keep the stimulus small while forcing the compiler to exercise the `declspec-8.c` scenario.

## Important APIs/Data Structures
- Named types: struct s, struct t, union u, struct v, struct w, union p, struct q
- Function definitions: f
- Top-level objects or constants: static static struct s; static extern struct t; inline union u; auto struct v

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Exercises declaration attribute parsing in the C front end and checks how those attributes survive semantic analysis.

## Risks
- Diagnostic expectations can break on harmless wording changes, making the test sensitive to front-end message churn.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "" } */
- /* { dg-warning "useless storage class specifier in empty declaration" "static static" { target *-*-* } .-1 } */
- /* { dg-warning "useless storage class specifier in empty declaration" "static extern" { target *-*-* } .-1 } */
- Expected diagnostics: 9 directive(s) annotate warnings/errors/bogus diagnostics inline.
