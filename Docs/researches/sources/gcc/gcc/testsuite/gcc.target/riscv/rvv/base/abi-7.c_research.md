# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-7.c

## Purpose
This compile-only ABI matrix probes availability of scalar RVV builtin type aliases under the exact target configuration in `"-O3 -march=rv32gc_zve32f -mabi=ilp32d" `. The file encodes the contract by declaring one trivial wrapper per tested type and annotating unsupported aliases with `dg-error`.

## Important APIs/Data Structures
The important surface is the compiler-provided `__rvv_*` namespace rather than executable logic. This file references 60 aliases, with about 40 expected to compile and 20 expected to be rejected. Representative tested names are `__rvv_bool64_t`, `__rvv_bool32_t`, `__rvv_bool16_t`, `__rvv_bool8_t`, `__rvv_bool4_t`, `__rvv_bool2_t`, `__rvv_bool1_t`, `__rvv_int8mf8_t`, and 52 more.

## Control Flow
There is no runtime control flow. Each wrapper function contains only a local declaration of the target type, so success or failure is decided entirely during parsing and semantic validation of the type alias.

## Dependencies
The test depends on DejaGnu compile harness directives and on the RISC-V backend/frontend understanding the feature mix encoded in `"-O3 -march=rv32gc_zve32f -mabi=ilp32d" `. No headers are included because the aliases are expected to come from the compiler builtin namespace.

## Integration Points
The integration point is GCC’s RVV type-enable table: ISA subsets, floating-point capability, LMUL/SEW restrictions, and tuple availability must all agree with the advertised builtin aliases.

## Risks
A regression here can surface as missing aliases that should exist, aliases that become visible too early, or diagnostics drifting away from the feature gating implied by the selected `-march` string.

## Test/Build Signals
mode: compile  options: "-O3 -march=rv32gc_zve32f -mabi=ilp32d"  expected compile diagnostics: 20 `dg-error` marker(s)
