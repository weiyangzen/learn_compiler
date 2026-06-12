# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-3.c

## Purpose
This source tests vector-vector left shifts for signed integer vectors. It generates the same 46 width/type combinations as the other vector-vector shift files and checks for RVV `vsll.vv` lowering.

## Important APIs/Data Structures
- `DEF_OP_VV(shift, n, type, <<)` drives the test generation.
- Coverage spans `int8_t` widths 1..4096, `int16_t` widths 1..2048, `int32_t` widths 1..1024, and `int64_t` widths 1..512.
- The final directives require `vsll.vv` 47 times and forbid `csrr`.

## Control Flow
The file itself is declarative. Each generated function should be a straight-line lane-wise shift expression, and the testsuite checks the compiled instruction stream instead of executing the functions.

## Dependencies
It depends on `def.h`, RVV compilation, disabled scheduling passes, and high optimization. These settings indicate the file is intended to pin down backend selection rather than source-level semantics.

## Integration Points
The test integrates with GCC's RVV lowering for left-shift expressions. The expected 47 `vsll.vv` instructions from 46 macro instantiations implies at least one generated case expands into more than one relevant shift instruction, which is a notable codegen detail.

## Risks
The one-above-one mapping between scan count and instantiation count makes this test especially sensitive to helper expansion details and backend combines. Any legal instruction reshaping can invalidate the exact count.

## Test/Build Signals
Passing assembly contains exactly 47 `vsll.vv` instructions and no `csrr`. No runtime checking is present.
