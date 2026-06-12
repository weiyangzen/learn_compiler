# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_load-7.c

## Purpose
This compile-only file generates the masked segmented-load test matrix for 8 interleaved source fields. It checks whether GCC can recognize a masked “sum struct fields into one lane” loop and lower it to masked RVV segment loads.

## Important APIs/Data Structures
The macro stack is the core API: `TEST_LOOP` defines one loop body, `TEST2` varies the mask type, `TEST1` varies the input type, and `TEST` expands across output-type families. The generated functions are named `NAME##_<field-count>` and take `(dest, src, cond, intptr_t n)`.

## Control Flow
Each generated function runs one `for (intptr_t i = 0; i < n; ++i)` loop. When `cond[i]` is true it sums 8 interleaved source fields starting at `src[i * 8]` and writes the result to `dest[i]`; when false it leaves the destination element unchanged.

## Dependencies
The file depends only on `stdint-gcc.h` plus DejaGNU compile options for RVV, `zvfh`, scalable vector bits, and a disabled vector cost model. There are no local helper includes in the segmented form.

## Integration Points
It is the source-definition half of a four-way matrix: segmented compile, segmented run, no-segment compile, and no-segment run. The runtime partner includes this file directly to inherit its generated function family.

## Risks
This test is intentionally sensitive to the exact RVV segmented-load selection and to the number of expanded type combinations. Narrow integer and floating-point sums also rely on C promotion rules that can change behavior if the source template is edited.

## Test/Build Signals
The file’s reason for existing is encoded in `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model`, `assembler vlseg8e8.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x16`, `assembler vlseg8e16.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`, `assembler vlseg8e32.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`, `assembler vlseg8e64.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`.
