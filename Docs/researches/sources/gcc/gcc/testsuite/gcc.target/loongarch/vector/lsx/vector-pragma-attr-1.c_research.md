# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vector-pragma-attr-1.c

## Purpose
This file re-runs the `vector-func-attr-1.c` scenario using a pragma-controlled target option instead of a function attribute. It verifies that the pragma path preserves LSX vector addition under `no-lasx`.

## Important APIs/Data Structures
The file defines `TEST_TARGET_PRAGMA 1` and includes `./vector-func-attr-1.c`, which supplies `v4i32`, the external vectors, and the `test` function. The harness checks for `vadd.w` in the produced assembly.

## Control Flow
There is no local executable logic. All behavior comes from the included source file after the macro selects the pragma-based code path.

## Dependencies
This wrapper depends on `vector-func-attr-1.c` and the testsuite harness. It is compiled with `-O2 -mlsx`.

## Integration Points
The test covers GCC's pragma-based target option plumbing rather than attribute-based plumbing. Together with `vector-func-attr-1.c`, it verifies that both front-end mechanisms interact correctly with LSX/LASX availability.

## Risks
Because it includes another source file directly, it inherits any structural changes made there. The test also checks only one simple arithmetic result shape.

## Test/Build Signals
The file is compile-only. It passes if the included code still lowers to assembly containing `vadd.w`.
