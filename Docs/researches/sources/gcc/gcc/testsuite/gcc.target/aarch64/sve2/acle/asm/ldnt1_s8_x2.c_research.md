# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s8_x2.c

## Purpose
This file tests signed 8-bit 2-register non-temporal tuple loads. It checks that `svldnt1_s8_x2` and `svldnt1_x2` lower to `ldnt1b` with the expected base, indexed, displacement, and `vnum` forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the local mechanism for defining each checked function.
- The important types are `svint8x2_t` and `int8_t`.
- The tested APIs are `svldnt1_s8_x2`, `svldnt1_x2`, `svldnt1_vnum_s8_x2`, and `svldnt1_vnum_x2`.
- The file uses tuple destinations, `pn` predicates, base addresses, and `svcntb()`-scaled offsets.

## Control Flow
The file expands into a fixed test matrix after the target and include boilerplate. It covers direct loads, byte-indexed loads, positive and negative VL multiples, destination tuple variations, predicate remapping, and constant or variable tuple-number loads.

## Dependencies
Its direct dependency is `test_sve_acle.h`; the rest of the environment comes from the target pragmas and DejaGnu directives at the top of the file. No runtime execution path exists.

## Integration Points
The integration point is the backend choice of `ldnt1b` for signed 8-bit tuple loads, shared between the typed and overloaded ACLE entry points. The file therefore guards both overload resolution and instruction selection.

## Risks
The assembly regexes can fail if backend address canonicalization or tuple placement changes. The `m18` `addvl` and runtime `vnum_x1` cases are the best indicators of such churn.

## Test/Build Signals
The file uses assemble gating on `aarch64_asm_sve2p1_ok` with compile-only fallback otherwise. The final non-ILP32 body-check pass must find all expected `ldnt1b` forms.
