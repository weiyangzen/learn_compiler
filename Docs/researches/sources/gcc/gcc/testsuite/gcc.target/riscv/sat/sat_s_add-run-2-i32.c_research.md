# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_add-run-2-i32.c

## Purpose
This is a runtime validation for signed saturating add format 2 on `int32_t` values, with `uint32_t` used where the macro family requires an unsigned partner type. Instead of scanning compiler dumps, it executes the generated helper across shared boundary datasets and aborts on mismatches through the generic harness.

## Important APIs/Data Structures
The file includes `sat_arith.h`, `sat_arith_data.h`, and `scalar_sat_binary_run_xxx.h`. Important local bindings are `T1`, `T2`, `DATA`, `T`, and `RUN_BINARY(x, y)`, which connect the generated saturating-add helper to the correct dataset structure and harness entry point.

## Control Flow
Local control flow is minimal because the included harness owns the loop. This file defines the arithmetic helper via `DEF_SAT_S_ADD_FMT_*_WRAP`, selects the `ssadd` dataset through `DATA`, maps the structure type through `T`, and then hands execution to the shared runner that iterates rows and compares actual versus expected results.

## Dependencies
The source depends on the macro library in `sat_arith.h`, the expected-value tables in `sat_arith_data.h`, and the generic scalar runner header. It also depends on DejaGNU `dg-do run` support for RV32 or RV64 targets and on `-std=c99` because the harness and data headers use C99 constructs.

## Integration Points
This file is where the scalar saturation helpers are tied to executable tests. It bridges the compile-time macro world with the runtime harness so the same arithmetic idiom tested by compile-only cases is also checked for concrete behavior at boundary values.

## Risks
Because the control loop is hidden in an included harness, failures can be harder to localize unless you inspect the macro bindings. Another risk is that the runtime set only covers the shared `ssadd` dataset; if a bug appears outside those cases, compile-only recognition tests might still pass and this run test would miss it.

## Test/Build Signals
The file is executed, not just compiled: `dg-do run` is enabled for `rv32 || rv64`, with additional option `-std=c99`. There are no local assembly or dump scans; success means the harness completed the dataset without reporting a mismatch. Relevant directives: /* { dg-do run { target { rv32 || rv64 } } } */.

