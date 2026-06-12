# Research: sources/gcc/gcc/testsuite/gcc.dg/sizeof-1.c

## Purpose
PR c/27718. Exercises front-end diagnostics for malformed or incomplete sizeof operands.

## Important APIs/Data Structures
Named aggregates struct A.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The fragile part is diagnostic stability: wording, suggestion choice, and warning-versus-error classification are all part of the contract.

## Test/Build Signals
dg-do expects `compile`. Observed test signals include `dg-error`.
