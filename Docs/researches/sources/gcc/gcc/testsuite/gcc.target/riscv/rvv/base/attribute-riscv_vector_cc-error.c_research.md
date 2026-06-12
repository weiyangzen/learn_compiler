# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/attribute-riscv_vector_cc-error.c

## Purpose
This negative compile test validates the front-end diagnostics for invalid uses of the `riscv_vector_cc`/`[[riscv::vector_cc]]` attributes.

## Important APIs/Data Structures
The file covers three cases: attaching the attribute to variables, supplying an illegal argument list to the attribute, and redeclaring a function first without and then with the attribute.

## Control Flow
There is almost no executable flow. The test is a set of declarations that should trigger two warnings and one hard error while still permitting the valid function declaration/definition pair.

## Dependencies
The file depends on RVV-enabled target options and the front-end attribute parser; no runtime headers are needed.

## Integration Points
It exercises attribute attachment rules and redeclaration merging for the RISC-V vector calling-convention attribute family.

## Risks
Weak diagnostics here can let malformed attributes slip into later compilation stages, while overly strict redeclaration handling could reject valid code that adds the attribute on a later declaration.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -O1"  expected compile diagnostics: 1 `dg-error` marker(s) expected warnings: 2 `dg-warning` marker(s)
