# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/strchr-lib.c

## Purpose
This file is a support translation unit for the GCC `gcc.c-torture/execute` harness. It supplies helper code that lets companion tests validate builtin folding, fortified wrapper lowering, and libc call substitution without relying on the host libc implementation.

## Important APIs/Data Structures
Direct textual dependencies via `#include`: "lib/strchr.c", "lib/bzero.c", "lib/bfill.c", "lib/memmove.c".

## Control Flow
This translation unit has no standalone entry point. Control reaches it through exported helper functions or by directly including the file into another listed source.

## Dependencies
It textually depends on "lib/strchr.c", "lib/bzero.c", "lib/bfill.c", "lib/memmove.c".

## Integration Points
The file integrates as a helper object for sibling tests, either by being compiled alongside them or by being textually included.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. This is support-only code and is meaningful only when linked or included with a companion execute test. Textual inclusion of `.c` files is being used, so compilation depends on the preprocessor composing a single synthetic translation unit.
