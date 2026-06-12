# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-18.c

## Purpose
This compile-only ABI matrix probes availability of tuple RVV builtin type aliases under the exact target configuration in `"-O3 -march=rv32gc_zve32x_zvl64b_zvfhmin -mabi=ilp32d" `. The file encodes the contract by declaring one trivial wrapper per tested type and annotating unsupported aliases with `dg-error`.

## Important APIs/Data Structures
The important surface is the compiler-provided `__rvv_*` namespace rather than executable logic. This file references 226 aliases, with about 137 expected to compile and 89 expected to be rejected. Representative tested names are `__rvv_int8mf8x2_t`, `__rvv_uint8mf8x2_t`, `__rvv_int8mf8x3_t`, `__rvv_uint8mf8x3_t`, `__rvv_int8mf8x4_t`, `__rvv_uint8mf8x4_t`, `__rvv_int8mf8x5_t`, `__rvv_uint8mf8x5_t`, and 218 more.

## Control Flow
There is no runtime control flow. Each wrapper function contains only a local declaration of the target type, so success or failure is decided entirely during parsing and semantic validation of the type alias.

## Dependencies
The test depends on DejaGnu compile harness directives and on the RISC-V backend/frontend understanding the feature mix encoded in `"-O3 -march=rv32gc_zve32x_zvl64b_zvfhmin -mabi=ilp32d" `. No headers are included because the aliases are expected to come from the compiler builtin namespace.

## Integration Points
The integration point is GCC’s RVV type-enable table: ISA subsets, floating-point capability, LMUL/SEW restrictions, and tuple availability must all agree with the advertised builtin aliases.

## Risks
A regression here can surface as missing aliases that should exist, aliases that become visible too early, or diagnostics drifting away from the feature gating implied by the selected `-march` string.

## Test/Build Signals
mode: compile  options: "-O3 -march=rv32gc_zve32x_zvl64b_zvfhmin -mabi=ilp32d"  expected compile diagnostics: 89 `dg-error` marker(s)
