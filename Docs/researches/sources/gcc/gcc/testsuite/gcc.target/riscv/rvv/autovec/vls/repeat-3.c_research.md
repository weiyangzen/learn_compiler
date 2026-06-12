# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/repeat-3.c

## Purpose
This file is the signed 16-bit counterpart to the alternating-repeat RVV tests. It instantiates `DEF_REPEAT` for `int16_t` vectors from `v4hi` through `v2048hi` and verifies that GCC emits direct scalar-move vector setup instead of slide-based assembly sequences.

## Important APIs/Data Structures
- `DEF_REPEAT(...)` is invoked 10 times, once per fixed-length vector width.
- The generated types use the `hi` suffix, indicating 16-bit integer lanes.
- DejaGnu directives at file scope define both the compilation mode and the required assembler pattern checks.

## Control Flow
There is no handwritten runtime control flow. The source expands into a family of small, straight-line functions whose only observed behavior in this subset is their compiled assembly. The test harness compiles them and validates the resulting instruction mix.

## Dependencies
The file includes `def.h`, which must define the vector aliases, macro expansion strategy, and referenced scalars. It also relies on RV64GCV with ZVFH enabled, aggressive optimization, and maximum LMUL `m8`.

## Integration Points
The integration target is GCC's RISC-V fixed-length vector lowering for repeated-lane patterns in signed 16-bit vectors. The test becomes part of DejaGnu's compile-and-scan pipeline rather than a runtime functional suite.

## Risks
Exact `scan-assembler-times` checks are sensitive to backend rewrites that preserve semantics but change instruction count or instruction family. Since `def.h` was not inspected, any subtleties in the generated function signature or storage model remain inferred.

## Test/Build Signals
The file expects exactly 10 `vmv.v.x` instructions and explicitly forbids `vslide1down.vx`. Those signals define the accepted lowering strategy for all 10 generated widths.
