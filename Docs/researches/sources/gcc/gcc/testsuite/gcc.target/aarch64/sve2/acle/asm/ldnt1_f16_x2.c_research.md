# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_f16_x2.c

## Purpose
This source tests SVE2.1 non-temporal float16 tuple loads in the 2-register form. It verifies that the typed and overloaded ACLE interfaces lower to `ldnt1h` with correct addressing for direct, indexed, and `vnum` forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` supplies the function-generation and assembly-check scaffold.
- The central types are `svfloat16x2_t` and `float16_t`.
- The intrinsics under test are `svldnt1_f16_x2`, `svldnt1_x2`, `svldnt1_vnum_f16_x2`, and `svldnt1_vnum_x2`.
- The file uses tuple destinations, `pn` predicates, base pointers, and `svcnth()`-scaled offsets.

## Control Flow
The file begins with target gating and then expands one function per case. Those cases cover plain base loads, register-indexed addressing, positive and negative VL multiples, destination tuples in several `z` groups, explicit predicate remaps from low `pn` inputs, and a runtime `x1` `vnum` computation that accepts either `madd` or `mul` codegen.

## Dependencies
It depends on `test_sve_acle.h`, the ACLE tuple types, and the DejaGnu directives at the top of the file. The `+sve2p1` pragma is mandatory, while `+sme2` is enabled only for `STREAMING_COMPATIBLE` builds.

## Integration Points
The file ties front-end intrinsic parsing to backend instruction selection through `check-function-bodies`. The important backend contract is that float16 tuple loads still map to the halfword non-temporal load mnemonic `ldnt1h`.

## Risks
Most failures here would come from formatting-sensitive regex checks rather than from user-visible float16 semantics. Offset canonicalization, predicate copying, and the allocator's choice of destination tuple group are the most likely unstable points.

## Test/Build Signals
The test assembles on `aarch64_asm_sve2p1_ok` targets and otherwise falls back to compile-only coverage. The final pass checks that non-ILP32 output contains the expected `ldnt1h` bodies for all named cases.
