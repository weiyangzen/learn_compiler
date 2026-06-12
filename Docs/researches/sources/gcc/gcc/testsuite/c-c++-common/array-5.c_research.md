# Research: sources/gcc/gcc/testsuite/c-c++-common/array-5.c

## Purpose
This file is a shared C/C++ frontend or optimizer regression test. The leading comment frames it as: PR c++/87996 - "size of array is negative" error when SIZE_MAX/2 < sizeof(array) <= SIZE_MAX The harness mode is driven by `compile`.

## Important APIs and data structures
The file does not define a full function body and instead contributes a fragment or declaration-oriented test payload. The exercised APIs are ordinary calls such as `UINT16_MAX`, `size`. Important data shapes include typedefs `int16_t`, `int32_t`, `size_t`, arrays `i8a1_d_m1_t[1D]`, `i8a1_d_t[1D]`, `i8a1_d_p1_t[1D]`, `i8a1_s_t[1D]`, `i16a_s_d2_t[1D]`, `i16a_s_d3_t[1D]`, `i16a_s_d4_m1_t[1D]`, `i16a_s_d4_p1_t[1D]`, and 14 more.

## Control flow
Control flow is supplied by the including translation unit or by the testsuite harness rather than by a standalone function in this file. The interesting path is the one that should surface or suppress `size .\[0-9\]+. of array .i8a1_d_p1_t. exceeds maximum object size .\[0-9\]+.|is too large` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `"-ftrack-macro-expansion=0"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the common C/C++ frontend and optimization pipeline, usually by forcing a compile-time diagnostic or preserving a specific optimized form.

## Risks
The dominant risk is optimizer or frontend drift changing whether the intended shape is diagnosed or preserved. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Harness action: compile.
- Primary compiler options: "-ftrack-macro-expansion=0".
- Checked diagnostics/output fragments: `size .\[0-9\]+. of array .i8a1_d_p1_t. exceeds maximum object size .\[0-9\]+.|is too large`, `size .\[0-9\]+. of array .i8a1_s_t. exceeds maximum object size .\[0-9\]+.|is too large`, `size .\[0-9\]+. of array .i16a_s_d2_t. exceeds maximum object size .\[0-9\]+.`, `size .\[0-9\]+. of array .i16a_s_d3_t. exceeds maximum object size .\[0-9\]+.`, `size .\[0-9\]+. of array .i16a_s_d4_p1_t. exceeds maximum object size .\[0-9\]+.`, `size of array .i32a_s_d2_t. exceeds maximum object size .\[0-9\]+.`....
