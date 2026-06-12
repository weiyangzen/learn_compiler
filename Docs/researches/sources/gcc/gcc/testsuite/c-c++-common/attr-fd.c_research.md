# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-fd.c

## Purpose
Exercises GNU attribute parsing and semantics for `attr-fd.c`. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Attribute-related surface: `__attribute__`.

## Control Flow
`attr-fd.c` relies more on its declarations and directives than on complex runtime branching.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-fd.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `int not_a_fn __attribute__ ((fd_arg(1))); /* { dg-warning "'fd_arg' attribute only applies to function types" } */`; `void f (char *p) __attribute__ ((fd_arg(1))); /* { dg-warning "'fd_arg' attribute argument value '1' refers to parameter type 'char ?\\\*'" } */`; `int not_a_fn_b __attribute__ ((fd_arg_read(1))); /* { dg-warning "'fd_arg_read' attribute only applies to function types" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode is not explicitly declared in the file-level directives.
- Diagnostic expectations: `int not_a_fn __attribute__ ((fd_arg(1))); /* { dg-warning "'fd_arg' attribute only applies to function types" } */`; `void f (char *p) __attribute__ ((fd_arg(1))); /* { dg-warning "'fd_arg' attribute argument value '1' refers to parameter type 'char ?\\\*'" } */`; `int not_a_fn_b __attribute__ ((fd_arg_read(1))); /* { dg-warning "'fd_arg_read' attribute only applies to function types" } */`; `void g (char *p) __attribute__ ((fd_arg_read(1))); /* { dg-warning "'fd_arg_read' attribute argument value '1' refers to parameter type 'char ?\\\*'" } */`.
