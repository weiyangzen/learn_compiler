# Research: sources/gcc/libgcc/config/pa/sfp-exceptions.c

## Purpose
This file forces PA-RISC floating-point exceptions to be raised in the hardware-defined order when soft-fp code decides exceptions are pending. It converts accumulated soft-fp exception bits into real delayed PA floating-point traps.

## Important APIs/Data Structures
- `__sfp_handle_exceptions(int _fex)`: sole exported helper.
- Uses exception bit constants from `sfp-machine.h`: `FP_EX_INVALID`, `FP_EX_DIVZERO`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, `FP_EX_INEXACT`.
- Relies on PA floating-point instructions in inline assembly plus `fldd 0(%sr0,%sp),...` to flush delayed traps.

## Control Flow
- Checks `_fex` in priority order: invalid, divide-by-zero, overflow, underflow, inexact.
- For each set bit, executes a crafted floating-point operation that deterministically triggers that exception class.
- After each operation, issues a load to force the delayed exception to retire before moving on.
- Each exception is raised independently so multiple pending bits generate multiple traps in the intended ordering.

## Dependencies
- Includes `sfp-machine.h` for exception constants and target conventions.
- Depends on PA-RISC delayed-trap semantics and the inline assembly staying intact under optimization.
- Uses builtins/macros like `__builtin_huge_val`, `__DBL_MAX__`, and `__DBL_MIN__`.

## Integration Points
- Called from the PA soft-fp machinery via `FP_HANDLE_EXCEPTIONS` in `sfp-machine.h`.
- Serves as the hardware-facing half of PA software floating-point emulation.

## Risks
- Highly dependent on PA delayed trapping behavior; changing instruction sequences can stop exceptions from surfacing.
- Ordering is deliberate and documented; reordering the branches changes visible runtime behavior.
- Inline assembly uses specific FP registers/clobbers and is vulnerable to subtle compiler/ABI mismatches.

## Test/Build Signals
- Runtime validation should cover each exception class and combinations where ordering matters, especially div-by-zero plus overflow/underflow.
- Successful soft-fp build is not enough; exception-delivery behavior on PA hardware or emulator is the real signal.
