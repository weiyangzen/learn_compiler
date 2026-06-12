# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/repeat-2.c

## Purpose
This is a compile-only GCC RVV regression test for fixed-length vector construction from an alternating two-value pattern in `uint8_t` lanes. It instantiates `DEF_REPEAT` across 11 widths, from `v4uqi` through `v4096uqi`, and checks that code generation prefers scalar broadcast-style setup over slide-based repair.

## Important APIs/Data Structures
- `DEF_REPEAT(...)` from `def.h` is the central generator; in this file it is invoked once per vector width with a repeating `var0, var1` lane list.
- The vector type names (`v4uqi`, `v8uqi`, ... `v4096uqi`) encode fixed lane counts for 8-bit unsigned elements.
- DejaGnu directives provide the contract: `dg-do compile`, RVV-specific `dg-options`, and `scan-assembler` expectations.

## Control Flow
The handwritten file is declarative rather than algorithmic. Each macro invocation likely expands to straight-line code that builds one fixed-length vector value. The DejaGnu harness compiles all generated functions under RVV and then scans the resulting assembly for expected instruction forms.

## Dependencies
The file depends on `def.h` for vector typedefs, macro bodies, and named scalar inputs such as `var0` and `var1`; that helper was not inspected here. It also depends on GCC's RISC-V RVV backend, `-O3`, `-march=rv64gcv_zvfh_zvl4096b`, `-mabi=lp64d`, and `-mrvv-max-lmul=m8`.

## Integration Points
This test plugs into GCC's RISC-V testsuite and targets the fixed-length autovectorization/lowering path rather than runtime behavior. Its main integration surface is backend instruction selection for constant/repeated-lane vector synthesis.

## Risks
The test is intentionally brittle with respect to instruction selection: a semantically correct backend change can still fail the exact scan. Because `def.h` is outside the allowed source subset, the exact C expansion is inferred from the invocation shape and final checks rather than confirmed directly.

## Test/Build Signals
Successful compilation must produce exactly 11 `vmv.v.x` instructions and no `vslide1down.vx`. That combination signals that each generated width was lowered through scalar-to-vector moves instead of per-lane slide insertion.
