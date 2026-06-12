# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-11.c

## Purpose
Testsuite role: `run`. PR48985. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size The test exercises object-size modes 0. Defined functions: f, main. Notable data/layout artifacts: structs s. Harness directives present: dg-do, dg-options, dg-skip-if.

## Control Flow
Defined functions: f, main. Control-flow keywords seen: if=2, for=1, return=2.

## Dependencies
Calls or references libc-style entry points such as abort. Harness dependencies: dg-options=-std=gnu89; dg-skip-if=packed attribute missing for struct s" { "epiphany-*-*.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Target gating means failures may be configuration-specific rather than universally reproducible.

## Test/Build Signals
Primary mode: run. Key options: -std=gnu89.
