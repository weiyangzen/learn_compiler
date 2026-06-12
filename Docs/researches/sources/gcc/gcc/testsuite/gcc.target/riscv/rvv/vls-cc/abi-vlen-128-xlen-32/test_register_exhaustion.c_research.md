# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vls-cc/abi-vlen-128-xlen-32/test_register_exhaustion.c

## Purpose
ABI calling-convention probe for fixed-length RVV vector support under `ABI VLEN 128, XLEN 32; local ABI_VLEN macro=128`. It includes a shared header that defines the real function under test (`int32x4_t test_register_exhaustion(int32x4_t v1, int32x4_t v2, int32x4_t v3, int32x4_t v4, int32x4_t v5, int32x4_t v6, int32x4_t v7, int32x4_t v8, int32x4_t v9, int32x4_t v10, int32x4_t v11, int32x4_t v12, int32x4_t v13, int32x4_t v14, int32x4_t v15, int32x4_t v16, int32x4_t v17)`) and asserts, via RTL expand dumps, where GCC places vector or aggregate arguments and how results are returned.

## Important APIs/Data Structures
The primary API is the shared header import `#include "../common/test_register_exhaustion.h"`, which supplies the function body, vector typedefs, and aggregate definitions for `int32x4_t test_register_exhaustion(int32x4_t v1, int32x4_t v2, int32x4_t v3, int32x4_t v4, int32x4_t v5, int32x4_t v6, int32x4_t v7, int32x4_t v8, int32x4_t v9, int32x4_t v10, int32x4_t v11, int32x4_t v12, int32x4_t v13, int32x4_t v14, int32x4_t v15, int32x4_t v16, int32x4_t v17)`. The local file contributes the `ABI_VLEN` macro, DejaGNU directives, and regex-based `scan-rtl-dump` assertions over vector register names `v1, v8, v2, v9, v3, v10, v4, v11, v5, v12, v6, v13, v7, v14, v15, v16, v17, v18, v19, v20, v21, v22, v23`.

## Control Flow
Local control flow is almost entirely declarative: define `ABI_VLEN`, include the shared test body, and let DejaGNU compile with `-fdump-rtl-expand`. The post-compile phase then scans the `expand` dump for the expected argument/result moves of `int32x4_t test_register_exhaustion(int32x4_t v1, int32x4_t v2, int32x4_t v3, int32x4_t v4, int32x4_t v5, int32x4_t v6, int32x4_t v7, int32x4_t v8, int32x4_t v9, int32x4_t v10, int32x4_t v11, int32x4_t v12, int32x4_t v13, int32x4_t v14, int32x4_t v15, int32x4_t v16, int32x4_t v17)`, so the effective control path is compile -> RTL expand -> regex validation.

## Dependencies
Compiler options: `"-march=rv32gcv_zvl128b -mabi=ilp32d -fdump-rtl-expand"`. Direct source dependencies: `#include "../common/test_register_exhaustion.h"`. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the shared `vls-cc/common` header set without reading any other source directly here: the included header supplies the callable entity and type definitions, while this per-ABI stub binds that shared scenario to `ABI VLEN 128, XLEN 32; local ABI_VLEN macro=128`. It also integrates with RTL dump infrastructure so argument classification bugs surface as missing or misassigned `v*`/`a*` registers.

## Risks
ABI tests are vulnerable to RTL dump formatting changes and ABI rule revisions. They also assume the shared header keeps the same parameter names and shapes referenced in the regexes; if `int32x4_t test_register_exhaustion(int32x4_t v1, int32x4_t v2, int32x4_t v3, int32x4_t v4, int32x4_t v5, int32x4_t v6, int32x4_t v7, int32x4_t v8, int32x4_t v9, int32x4_t v10, int32x4_t v11, int32x4_t v12, int32x4_t v13, int32x4_t v14, int32x4_t v15, int32x4_t v16, int32x4_t v17)` changes signature, the register assertions may become stale or misleading.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-march=rv32gcv_zvl128b -mabi=ilp32d -fdump-rtl-expand"`. Validation signal count: 16 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
