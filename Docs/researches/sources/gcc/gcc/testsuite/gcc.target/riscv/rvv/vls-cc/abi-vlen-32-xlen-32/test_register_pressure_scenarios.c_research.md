# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-32-xlen-32/test_register_pressure_scenarios.c

## Purpose
ABI calling-convention probe for fixed-length RVV vector support under `ABI VLEN 32, XLEN 32; local ABI_VLEN macro=32`. It includes a shared header that defines the real function under test (`void test_register_pressure_scenarios(int32x2_t small1, int32x2_t small2, int32x4_t medium1, int32x4_t medium2, int32x8_t large1)`) and asserts, via RTL expand dumps, where GCC places vector or aggregate arguments and how results are returned.

## Important APIs/Data Structures
The primary API is the shared header import `#include "../common/test_register_pressure_scenarios.h"`, which supplies the function body, vector typedefs, and aggregate definitions for `void test_register_pressure_scenarios(int32x2_t small1, int32x2_t small2, int32x4_t medium1, int32x4_t medium2, int32x8_t large1)`. The local file contributes the `ABI_VLEN` macro, DejaGNU directives, and regex-based `scan-rtl-dump` assertions over vector register names `v8, v10, v12, v16`.

## Control Flow
Local control flow is almost entirely declarative: define `ABI_VLEN`, include the shared test body, and let DejaGNU compile with `-fdump-rtl-expand`. The post-compile phase then scans the `expand` dump for the expected argument/result moves of `void test_register_pressure_scenarios(int32x2_t small1, int32x2_t small2, int32x4_t medium1, int32x4_t medium2, int32x8_t large1)`, so the effective control path is compile -> RTL expand -> regex validation.

## Dependencies
Compiler options: `"-march=rv32gc_zve32f_zvl32b -mabi=ilp32d -fdump-rtl-expand"`. Direct source dependencies: `#include "../common/test_register_pressure_scenarios.h"`. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the shared `vls-cc/common` header set without reading any other source directly here: the included header supplies the callable entity and type definitions, while this per-ABI stub binds that shared scenario to `ABI VLEN 32, XLEN 32; local ABI_VLEN macro=32`. It also integrates with RTL dump infrastructure so argument classification bugs surface as missing or misassigned `v*`/`a*` registers.

## Risks
ABI tests are vulnerable to RTL dump formatting changes and ABI rule revisions. They also assume the shared header keeps the same parameter names and shapes referenced in the regexes; if `void test_register_pressure_scenarios(int32x2_t small1, int32x2_t small2, int32x4_t medium1, int32x4_t medium2, int32x8_t large1)` changes signature, the register assertions may become stale or misleading.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-march=rv32gc_zve32f_zvl32b -mabi=ilp32d -fdump-rtl-expand"`. Validation signal count: 4 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
