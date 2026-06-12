# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-7.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `call_fnoreturn_copy`, `call_f_Noreturn_copy`, `call_fnoreturn_Noreturn_copy`, `call_func_noreturn_copy`, `read_nonvolatile`.

- Important data structures and declarations: top-level objects `extern volatile int vi`, macros `ATTR`, `ASRT`.

- Compiler-facing APIs/features: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`, driver options `-O1 -Wall -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `call_fnoreturn_copy`, `call_f_Noreturn_copy`, `call_fnoreturn_Noreturn_copy`, `call_func_noreturn_copy`, `read_nonvolatile`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O1 -Wall -fdump-tree-optimized`.

- Feature dependencies: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O1 -Wall -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x5.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
