# Research: sources/gcc/gcc/testsuite/gcc.target/s390/stack-clash-4.c

## Purpose
This file is a GCC testsuite compile-only testcase named `stack-clash-4.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down stack-clash probing sequences for large or unusual stack adjustments. The concrete callable surface in this file is `a`. Scenario-shaping options include `-O1 -m31 -mzarch -fstack-clash-protection`.

## Important APIs/data structures
Defined entry points include `a`. The builtin surface is `__builtin_alloca`.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Named functions participating directly are `a`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O1 -m31 -mzarch -fstack-clash-protection`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_alloca` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `compile`. Compiler options: `-O1 -m31 -mzarch -fstack-clash-protection`.
