# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_s64.c

## Purpose
This file tests signed 64-bit non-temporal gather loads over the full 64-bit addressing matrix. It verifies that the ACLE gather APIs lower to `ldnt1d` for vector-base, scalar offset and index, and scalar-base plus signed or unsigned vector offset/index forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers returning `svint64_t` from `svuint64_t` base vectors.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index gathers with `svint64_t` and `svuint64_t`.
- The key types are `svint64_t`, `svuint64_t`, and `int64_t`.
- The tested APIs include `svldnt1_gather_u64base_s64`, `svldnt1_gather_offset_s64`, `svldnt1_gather_index_s64`, `svldnt1_gather_s64offset_s64`, `svldnt1_gather_u64offset_s64`, `svldnt1_gather_s64index_s64`, `svldnt1_gather_u64index_s64`, and overloaded variants.

## Control Flow
The file walks through tied and untied vector-base cases, scalar byte offsets, scaled scalar indices, scalar-base plus signed and unsigned vector offsets, and scalar-base plus signed and unsigned vector indices. Each group is matched against regexes that expect `ldnt1d` plus any needed `mov` or `lsl` support instructions.

## Dependencies
It depends on `test_sve_acle.h` and on `check-function-bodies`, and it is skipped when `STREAMING_COMPATIBLE` is enabled. There is no runtime execution dependency.

## Integration Points
This file exercises one of the most complex integration surfaces in the set because it spans signed and unsigned vector offset/index APIs while returning signed 64-bit values. It therefore validates overload resolution, scaling, and backend gather lowering in the same source.

## Risks
The large set of accepted addressing shapes makes the file vulnerable to backend normalization changes. Offsets around `248` and `256`, plus the signed-versus-unsigned vector-index cases, are the most likely regression detectors.

## Test/Build Signals
The file is governed by a final non-ILP32 `check-function-bodies` pass and a skip rule for `-DSTREAMING_COMPATIBLE`. Passing means all named cases still produce the expected `ldnt1d` gather forms.
