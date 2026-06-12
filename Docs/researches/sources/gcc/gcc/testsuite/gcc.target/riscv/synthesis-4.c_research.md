# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-4.c

## Purpose
This is a narrow regression test for a very small constant family: nine RV64 literals centered on the `...400000800` shape at different high-bit placements. It exists to make sure one specific synthesis pattern stays compact, without the noise of a large sweep.

## Important APIs/Data Structures
The file contains nine `foo_<hex>()` functions and no supporting helpers. The functional data set is the ladder of related constants that keep the same low payload while shifting a higher set bit farther left. The harness measures only the aggregate count of `add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli`, expecting `45`.

## Control Flow
Each function is a direct literal return. The backend is expected to follow a repeatable multi-step build process for this constant family, and the file treats the whole group as one regression point. Because there are only nine functions, even a one-instruction change in one function is visible against the low total.

## Dependencies
The test depends on DejaGnu compile scanning, RV64 support, and the `rv64gcb` instruction set. It also depends on the backend using the expected `-O1` compilation profile enforced by the skip directives.

## Integration Points
This file exercises the same RISC-V constant materialization machinery as the larger synthesis tests, but with a higher signal-to-noise ratio. It is a good canary for regressions in how GCC handles widely separated set bits inside one literal.

## Risks
Because the sample is tiny, the test can become brittle if the backend learns a marginally different but still correct synthesis. It also gives narrow coverage: it says a lot about this one shape family, but little about neighboring constant forms.

## Test/Build Signals
The file is compile-only, requires RV64, excludes `riscv_abi_e`, and builds with `-march=rv64gcb`. The pass condition is an aggregate assembler count of `45` for the allowed instruction family.
