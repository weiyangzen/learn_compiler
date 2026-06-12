# Research: sources/gcc/gcc/config/msp430/msp430-modes.def

## Purpose
Defines the MSP430-specific 20-bit integer/address mode used by the large memory model.

## Important APIs/data structures
- `PARTIAL_INT_MODE (SI, 20, PSI)`: creates `PSImode` as a 20-bit partial integer mode based on `SImode`.
- `INT_N (PSI, 20)`: exposes the corresponding 20-bit integer type machinery.

## Control flow
- No runtime control flow. GCC mode-generation machinery consumes these declarations during build-time generation of target mode tables.

## Dependencies
- Depends on GCC mode-definition infrastructure and on backend code using `PSImode` consistently for 20-bit pointers/addresses.
- Referenced by MSP430 target headers and backend logic that switch between `HImode` and `PSImode`.

## Integration points
- Enables `Pmode`, pointer-size handling, unwind decisions, instruction predicates, and operand printers in the MSP430 backend to model 20-bit addressing.

## Risks
- Because `PSImode` is a partial-width mode, backend spill, debug, and assembler-output paths must be careful not to assume standard 16/32-bit behavior.
- Any mismatch between this declaration and `PTR_SIZE`/assembler emission logic would create subtle ABI breakage.

## Test/build signals
- Build-time signal: generated mode tables must include `PSImode`.
- Target tests should exercise `-mlarge` pointer arithmetic, address constants, and debug/unwind data using 20-bit addresses.
