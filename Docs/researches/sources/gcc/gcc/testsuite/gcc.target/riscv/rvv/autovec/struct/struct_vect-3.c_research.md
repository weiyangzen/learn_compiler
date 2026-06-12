# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect-3.c

## Purpose
This compile-only wrapper selects `TYPE = uint32_t` for the fixed-length struct-vectorization template in `struct_vect-1.c`. It checks that the same interleave/deinterleave loops vectorize correctly for this element width.

## Important APIs/Data Structures
The substantive API is the `TYPE` override to `uint32_t` before including the shared template. All generated functions remain `f2`…`f8` and `g2`…`g8`, but their element width and therefore their expected `vlseg*`/`vsseg*` mnemonics change.

## Control Flow
No local loop body is written here; control flow comes from the included template. The compile wrapper exists only to bind a specific scalar width to the shared loop family.

## Dependencies
Its direct dependency is `struct_vect-1.c`. The RVV codegen contract then comes from the fixed-length compile options and the file-local `dg-final` scan counts.

## Integration Points
This file shares one template with `struct_vect-1.c` and one runtime oracle with `struct_vect_run-*.c`. It is one typed node in the fixed-length branch of the struct tests.

## Risks
The wrapper is sensitive to element-width-specific codegen changes, including how many segment ops the backend can emit at each field count. Its expectations are intentionally exact and can change when vector-bit or scheduling heuristics change.

## Test/Build Signals
The decisive signals are `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2`, `assembler vlseg2e32.v x8`, `assembler vlseg3e32.v x8`, `assembler vlseg4e32.v x8`, `assembler vlseg5e32.v x6`, `assembler vlseg6e32.v x6`, `assembler vlseg7e32.v x4`.
