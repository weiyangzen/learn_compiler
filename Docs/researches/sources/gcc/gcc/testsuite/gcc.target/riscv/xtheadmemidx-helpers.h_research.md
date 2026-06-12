# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/xtheadmemidx-helpers.h

## Purpose
Provides the macro-generated helper kernels used by the XThead indexed-memory tests. It captures pre/post increment and decrement forms, scaled register indexing, and update variants so companion `.c` files can instantiate many addressing shapes without duplicating boilerplate.

## Important APIs/Data Structures
- Test entry points: none; the file is directive- or macro-driven.
- Local macro layer: `XTHEADMEMIDX_HELPERS_H, intX_t, uintX_t, PRE_DEC_LOAD, PRE_INC_LOAD, POST_DEC_LOAD, POST_INC_LOAD, PRE_DEC_STORE, and 11 more`.
- Included headers or helper sources: `<stdint-gcc.h>`.
- External integration points referenced directly: `N`.

## Control Flow
The header is declarative rather than executable on its own. Each macro expands to one small load/store kernel whose control flow is straight-line: compute an updated address, perform the memory access, optionally write back the updated pointer, and return.

## Dependencies
- Header/helper dependencies named in the file: `<stdint-gcc.h>`.

## Integration Points
This header is consumed by neighboring `xtheadmemidx*` and `xtheadfmemidx*` tests to stamp out many addressing variants. Its integration point is therefore template reuse: changes here alter the operand shapes fed into multiple assembler-scan tests.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.

## Test/Build Signals
- No explicit DejaGnu directives were found; the file mainly serves as a helper include for other tests.
