# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/addr-space-2.h

## Purpose
This file is a shared helper/header test fixture under GCC's AVR target testsuite. The executable logic centers on test1, test2, test3, eat_flash.

## Important APIs/Data Structures
`test1(void)`: returns/operates as `static void` and is part of the test surface.
`test2(const __as tree *t)`: returns/operates as `static void` and is part of the test surface.
`test3(const __as tree *pt)`: returns/operates as `static void` and is part of the test surface.
`eat_flash(void)`: returns/operates as `void` and is part of the test surface.
`main(void)`: returns/operates as `int` and is part of the test surface.
Typedefs present: `typedef struct T`.
Structured types present: `struct T`.
Global/static state used by the test: `const __as tree a = { 'a', 0, 0 }`; `const __as tree b = { 'b', 0, 0 }`; `const __as tree c = { 'c', 0, 0 }`; `const __as tree d = { 'd', 0, 0 }`; `const __as tree ab = { 'A', &a, &b }`; `const __as tree cd = { 'C', &c, &d }`.

## Control Flow
The header contributes shared helper code rather than owning a standalone test entry point.
Execution flows through `main`, which drives helper routines such as `test1`, `test2`, `test3`, `eat_flash`.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
No explicit `dg-*` metadata appears in the file; the signal is the source body itself and whatever harness context includes it.
