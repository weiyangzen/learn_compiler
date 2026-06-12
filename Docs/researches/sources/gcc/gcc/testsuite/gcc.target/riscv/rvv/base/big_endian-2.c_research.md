# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/big_endian-2.c

## Purpose
This compile-only negative test confirms that current GCC rejects RVV code generation in big-endian mode for the selected target feature set.

## Important APIs/Data Structures
The code uses the vector intrinsic pragma and one RVV typed function declaration/definition involving `vint32m1_t`. The diagnostic text, not the function body, is the contract.

## Control Flow
There is no meaningful executable logic because the file is expected to stop at the unsupported-target diagnostic stage.

## Dependencies
The test depends on `#pragma riscv intrinsic "vector"`, RVV-capable `-march` options, `-mbig-endian`, and a `dg-excess-errors` expectation that names the current unsupported status.

## Integration Points
It targets the target-configuration gate that should reject RVV when endianness support is unavailable, before the compiler attempts full RVV lowering.

## Risks
If the gate weakens accidentally, GCC may begin compiling RVV big-endian code paths that are still semantically incomplete, creating silent backend miscompilations.

## Test/Build Signals
mode: compile  options: "-march=rv64gc_zve32x -mabi=lp64d -mbig-endian -O3" 
