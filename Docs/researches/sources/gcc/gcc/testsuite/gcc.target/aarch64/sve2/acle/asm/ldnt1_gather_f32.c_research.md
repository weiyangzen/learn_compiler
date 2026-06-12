# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_f32.c

## Purpose
This file tests non-temporal float32 gather loads rather than contiguous tuple loads. It checks that the typed and overloaded gather intrinsics lower to scalar-vector `ldnt1w` forms for base-vector, scalar-offset, scalar-index, and u32-offset addressing.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` builds tests where the base is a vector of 32-bit addresses and the result is an `svfloat32_t`.
- `TEST_LOAD_GATHER_SZ` builds tests where a scalar base register is combined with a vector offset or index.
- The key types are `svfloat32_t`, `svuint32_t`, and `float32_t`.
- The tested APIs include `svldnt1_gather_u32base_f32`, `svldnt1_gather_offset_f32`, `svldnt1_gather_index_f32`, `svldnt1_gather_u32offset_f32`, and the overloaded `svldnt1_gather_*` forms.

## Control Flow
The file is a sequential list of macro-generated functions. It begins with tied and untied base-vector cases, then checks scalar byte offsets, scaled index forms, and finally scalar-base plus vector-u32-offset forms; each case is paired with a regex that captures the expected `ldnt1w` addressing shape.

## Dependencies
It depends on `test_sve_acle.h` for gather-specific macros and on DejaGnu's body checker. Unlike the tuple-load files, it explicitly skips `STREAMING_COMPATIBLE` builds instead of enabling `+sme2`.

## Integration Points
This file integrates the gather-load ACLE API family with backend gather addressing selection. It specifically checks that overload resolution preserves the same `ldnt1w` instruction choice as the typed `u32base`, offset, and index intrinsics.

## Risks
Gather tests are sensitive to how the backend materializes small constants and whether it folds scaling into `lsl` or into the address itself. Tied versus untied vector operands and the boundary cases around offsets `124` and `128` are the main places where code-shape changes can surface.

## Test/Build Signals
The file is compile-only/assembly-pattern based and ends with `check-function-bodies` for non-ILP32 targets. Passing means all named gather cases still produce the expected `ldnt1w` forms and the file remains skipped for `-DSTREAMING_COMPATIBLE`.
