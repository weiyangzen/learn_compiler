# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/ior-3.c

## Purpose
This file is the positive-immediate companion to `ior-2.c`. It verifies that bitwise OR with the literal `15` is lowered through the RVV vector-immediate form across the same set of fixed-length integer vector cases.

## Important APIs/Data Structures
The test is built from `DEF_OP_VI_15` in `def.h`, using `|` as the operation token. It covers `int8_t`, `int16_t`, `int32_t`, and `int64_t` vectors across the same width ranges as the other `ior` files.

## Control Flow
No explicit function body is present in the source. The effective flow is compile-only generation with scheduler passes disabled, then a `dg-final` assembler check for `vor.vi` with immediate `15` exactly 42 times and no `csrr`.

## Dependencies
This file depends on `def.h`, DejaGnu, and the RVV code generator configured by `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`. Macro behavior beyond the call surface is inferred only.

## Integration Points
The integration point is immediate-aware autovectorized lowering of plain C OR expressions. By testing a small positive immediate, the file complements the negative-immediate case and broadens coverage of RVV immediate encoding selection.

## Risks
This test shares the same brittleness as `ior-2.c`: exact counts, exact textual immediate, and dependence on stable vectorization choices. A backend change that converts only some widths to register-based OR would reduce the count and break the test.

## Test/Build Signals
The test passes on a clean compile, exactly 42 `vor.vi` matches containing `15`, and no `csrr` matches in the final assembly.
