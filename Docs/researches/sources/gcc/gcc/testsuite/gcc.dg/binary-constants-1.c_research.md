# Research: sources/gcc/gcc/testsuite/gcc.dg/binary-constants-1.c

## Purpose

This file is a compile-only regression test for GCC's binary integer constant parsing and typing. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: types/decls `typedef type`, `typedef typepp`, `typedef ctype`, `typedef ctypepp`, macros `ASSERT_CONST_TYPE`, `type_if_not`, `type_if`, `type_comb2`, `type_comb3`, `type_comb4`, `type_comb6`, `first_of2p`, and 23 more.

- Compiler-facing APIs/features: driver options `-std=gnu99`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: `<limits.h>`.

- Compiler flags/directives: `-std=gnu99`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Lexer, constant parser, and constant-folding/type-resolution logic are the key integration surfaces.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-std=gnu99`.

- Directive mix: `dg-do` x1, `dg-options` x1.
