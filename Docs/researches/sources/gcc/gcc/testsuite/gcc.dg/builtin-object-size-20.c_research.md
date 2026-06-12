# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-20.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size The test exercises object-size modes 1, 2, 3. Defined functions: fai16cx, fai32cx, fai64cx. Notable data/layout artifacts: structs AI16CX, AI32CX, AI64CX; typedefs int16_t, int32_t, int64_t, size_t; macros ASSERT, bos0, bos1, bos2, bos3. Harness directives present: dg-do, dg-options, dg-skip-if, dg-final.

## Control Flow
Defined functions: fai16cx, fai32cx, fai64cx. Control-flow keywords seen: if=1.

## Dependencies
Harness dependencies: dg-options=-O -Wall -fdump-tree-optimized; dg-skip-if=test assumes that structs have padding" { default_packed.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes. Target gating means failures may be configuration-specific rather than universally reproducible.

## Test/Build Signals
Primary mode: compile. Key options: -O -Wall -fdump-tree-optimized. Final checks: scan-tree-dump-not "fail" "optimized".
