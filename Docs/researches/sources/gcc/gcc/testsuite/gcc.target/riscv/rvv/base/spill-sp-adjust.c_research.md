# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/spill-sp-adjust.c

## Purpose
Forces RVV register spills and reloads in `spill-sp-adjust.c` so the backend prologue/epilogue and stack slot strategy can be validated with testsuite assembly checks.

## Important APIs/Data Structures
- Important vector/data types include `vint8mf8_t`.
- Named functions defined or exposed by the file are `spill_sp_adjust`.
- The central data structures are the RVV vector typedefs and scalar parameters named in the file; they encode element width, LMUL, and signedness directly in the type system.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- Includes listed local helper `spill-1.c`, so the testcase integrates with another in-scope source artifact.

## Integration Points
- Integrates directly with backend code generation by matching emitted mnemonics, register usage, or `.option arch` directives.

## Risks
- Assembler regexes make the test sensitive to benign backend spelling, scheduling, or register-allocation changes.
- Aggressive pointer casts are useful for minimization but depend on backend assumptions about aliasing and object representation.
- Spill coverage intentionally depends on register pressure and unscheduled code shape, so allocator improvements can require expectation updates even when semantics stay correct.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv64gcv -mabi=lp64d" `.
