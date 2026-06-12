# Research: sources/gcc/gcc/m2/pge-boot/GSYSTEM.h

## Purpose
This header defines the public ABI for the Modula-2 `SYSTEM` support layer. Its focus is multiword set shift and rotate operations plus basic runtime constants describing byte and word size.

## Important APIs/Data Structures
The header exports `SYSTEM_ShiftVal`, `SYSTEM_ShiftLeft`, `SYSTEM_ShiftRight`, `SYSTEM_RotateVal`, `SYSTEM_RotateLeft`, and `SYSTEM_RotateRight`. It also defines `SYSTEM_BITSPERBYTE` as `8`, `SYSTEM_BYTESPERWORD` as `4`, and the common `PROC` wrapper type used across generated gm2 headers.

## Control Flow
There is no executable control flow in the header. The comments show that callers are expected to inline single-word operations and call these routines only for larger sets or when the backend cannot fold the operation.

## Dependencies
The header uses `stdbool.h` and its own `EXTERN` linkage macros. It is intentionally self-contained so other generated headers can include it as a base runtime contract.

## Integration Points
Many other gm2 headers in this subset include `GSYSTEM.h` to pick up `PROC`, boolean support, and runtime conventions. The declared functions are not implemented in the listed sources, so integration relies on external objects during full bootstrap or final linking.

## Risks
The header promises functionality that this subset does not implement, which can mislead isolated analysis. The hard-coded `SYSTEM_BYTESPERWORD` value also bakes in a 32-bit word model that may be an ABI assumption rather than a universally correct host property.

## Test/Build Signals
Consumers compile if these declarations remain stable and C-linkage-compatible. Link-stage tests are needed to confirm the real `SYSTEM_*` implementations are supplied elsewhere.
