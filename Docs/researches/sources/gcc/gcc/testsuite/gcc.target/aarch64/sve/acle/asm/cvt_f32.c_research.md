# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cvt_f32.c

## Purpose
This file validates floating-point destination conversion for `svcvt_f32_*` into `svfloat32_t`. It checks that GCC picks the correct SVE conversion instruction family (`fcvt plus scvtf/ucvtf` as appropriate) while keeping typed and overloaded intrinsic spellings behaviorally identical.

## Important APIs/Data Structures
The core APIs are `svcvt_f32_*` and overloaded `svcvt_*` entry points, exercised through `TEST_DUAL_Z` and `TEST_DUAL_Z_REV`. The destination object is `svfloat32_t`, while the sources span f16/f64 and signed/unsigned integer source vectors; the mixed source widths make register tying and lane-width conversion semantics central to the test.

## Control Flow
The file is structured as a repeated matrix of merge (`_m`), zeroing (`_z`), and `x` forms. Within each form it distinguishes tied destination cases, reversed/tied source cases that often need an explicit temporary view of the source register, and fully untied cases that should use `movprfx` where necessary before the final conversion instruction.

## Dependencies
The only include is `test_sve_acle.h`, and the file-level signal is `dg-final { check-function-bodies ... }`. The file provides pure SVE conversion coverage without extra target gating.

## Integration Points
These tests connect the ACLE front end, overload resolution, AArch64 SVE conversion selection, and register-allocation decisions around tied or width-changing operands. They are also a useful regression guard for how `movprfx` is inserted before predicated conversions.

## Risks
Width-changing conversions are easy to regress because the backend has to preserve both predication semantics and the correct signedness or rounding instruction family. A change that still compiles but swaps `fcvtzs` with `fcvtzu`, or misses a needed `movprfx`, would show up here as an assembly mismatch.

## Test/Build Signals
The single explicit signal is `check-function-bodies`, but the comments are rich enough to localize regressions by predication form and register-alias case. No runtime checks or extra headers are involved.

