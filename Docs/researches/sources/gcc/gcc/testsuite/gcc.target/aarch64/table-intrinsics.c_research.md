# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/table-intrinsics.c

## Purpose
This file is an AArch64 backend test for `table-intrinsics` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"arm_neon.h"` Key intrinsic calls: `vtbl1_s8`, `vtbl1_u8`, `vtbl1_p8`, `vtbl2_s8`, `vtbl2_u8`, `vtbl2_p8`, `vtbl3_s8`, `vtbl3_u8` Locally defined entry points/helpers: `tbl_tests8_`, `tbl_testu8_`, `tbl_testp8_`, `tbl_tests8_2`, `tbl_testu8_2`, `tbl_testp8_2`, `tbl_tests8_3`, `tbl_testu8_3`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `tbl_tests8_`, `tbl_testu8_`, `tbl_testp8_`, `tbl_tests8_2`, `tbl_testu8_2`, `tbl_testp8_2`, `tbl_tests8_3`, `tbl_testu8_3`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"arm_neon.h"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family.

## Risks
The main risk is that the test is intentionally narrow and may only cover one optimizer path, leaving nearby lowering variants untested.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O3"`. Code-level signal comes from the presence of `tbl_tests8_`, `tbl_testu8_`, `tbl_testp8_`, `tbl_tests8_2`, `tbl_testu8_2`, `tbl_testp8_2`, `tbl_tests8_3`, `tbl_testu8_3`, which is where the backend pattern or runtime expectation is exercised.
