# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/varargs_2_mf8.c

## Purpose
This compile-only varargs test checks how GCC passes and retrieves `svmfloat8_t` vectors built from scalar `mfloat8_t` inputs through `...` arguments at several positional offsets. The purpose is to confirm that SVE vector optional arguments are stored in the expected register-save area or stack slot and reconstructed with the right lane width.

## Important APIs/Data Structures
Important APIs are `va_list`, `va_start`, `va_arg`, `svst1`, and four caller/callee pairs covering the 0th, 1st, 7th, and 8th optional-argument positions. The important data structure is the varargs save area that holds either register spills or stack-resident vector objects.

## Control Flow
Each callee initializes a varargs walk, optionally consumes preceding integer arguments, then fetches one vector and stores it through the pointer parameter. Each caller synthesizes a known vector value with `svdup_mf8(in)` and passes it at a different optional-argument index so the comments can verify the expected addressing strategy and byte-wise loads/stores plus the current `umov`/`mov` scalar-to-vector materialization. The file also documents a current optimization gap with a `FIXME` on the scalar-to-`svmfloat8_t` materialization sequence.

## Dependencies
Dependencies are `arm_sve.h`, `stdarg.h`, LP64 varargs lowering, and DejaGNU body checks. Includes: arm_sve.h, stdarg.h. Directives: { dg-do compile }; { dg-options "-O2 -fno-stack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

## Integration Points
These files integrate front-end varargs semantics with the AArch64 SVE vector calling convention. Together they form the element-type matrix that complements `varargs_1.c` for predicates and `varargs_3_*` for end-to-end runtime validation.

## Risks
The body regexes are intentionally specific about address registers and store idioms, so backend refactors can force updates. Endian-sensitive element widths are especially fragile, and the `mf8` file explicitly records an optimization shortcoming that could change over time.

## Test/Build Signals
Test signals are compile-only `check-function-bodies` scans under `-O2` with stack-clash protection and selected RTL passes disabled to stabilize code shape. File directives: { dg-do compile }; { dg-options "-O2 -fno-stack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

