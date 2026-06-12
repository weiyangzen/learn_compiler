# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-variant_cc.c

## Purpose
This compile-only test checks `.variant_cc` marking for functions that naturally use the vector calling convention because their signatures contain RVV types, including aliased entry points.

## Important APIs/Data Structures
Important surfaces are `bar_real`, alias `bar_alias`, callers `f_1`, and unresolved declarations `f_undef1`..`f_undef4`. The RVV parameter and return types are `vint8m1_t`, `vint8m1x8_t`, and `vbool1_t`.

## Control Flow
The test defines one real vector-ABI function, one alias to it, and one non-vector caller that invokes both outbound calls and a vector-typed return. The `dg-final` checks verify which symbols do and do not receive a `.variant_cc` assembler marker.

## Dependencies
It depends on `riscv_vector.h` and post-compile assembler scanning rather than runtime execution.

## Integration Points
This lives at the boundary where function type information propagates into symbol metadata. GCC must tag the actual vector-ABI entry points and referenced externals, but must not tag a plain helper like `f_1` whose own signature is not vector-ABI.

## Risks
Mis-tagging breaks interoperability with callers/callees compiled in separate translation units, and alias handling is a common place for such metadata propagation bugs to hide.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -O1" 
