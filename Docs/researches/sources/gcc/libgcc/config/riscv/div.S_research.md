# Research: sources/gcc/libgcc/config/riscv/div.S

## Purpose
This assembly file implements software integer division and modulo helpers for RISC-V when hardware divide is unavailable or libgcc needs canonical runtime entry points.

## Important APIs/Data Structures
- Exported helpers:
  - `__udivsi3`, `__umodsi3` on RV64 as wrappers
  - `__divsi3`
  - `__udivdi3`, `__umoddi3`
  - `__divdi3`, `__moddi3`
- Hidden alias `__hidden___udivdi3` via `HIDDEN_DEF`.
- Uses `riscv-asm.h` macros for function definition and hidden jump targets.

## Control Flow
- On RV32, 64-bit and 32-bit helper names are aliased.
- On RV64, 32-bit unsigned helpers widen inputs into 64-bit form and reuse `__udivdi3`.
- `__udivdi3` implements classic shift/subtract restoring division:
  - handle divide-by-zero by returning all ones in `a0`,
  - left-shift divisor and quotient bit until aligned,
  - iterate subtracting when possible while shifting both down.
- `__umoddi3` calls `__udivdi3` and returns the remainder left in `a1`.
- Signed division/modulo normalize operand signs around the unsigned core and special-case `INT_MIN / -1` for RV64 `__divsi3`.

## Dependencies
- Depends on `riscv-asm.h`.
- Assumes standard RISC-V calling convention and the chosen ABI’s use of `a0/a1/...`.

## Integration Points
- Core libgcc arithmetic runtime for targets lacking hardware divide or for code paths that always lower to helper calls.
- `__udivdi3` is a shared internal primitive used by multiple public entry points.

## Risks
- Divide-by-zero behavior is the libgcc convention here, not a hardware trap.
- Sign normalization paths are easy to get wrong around the most-negative integer edge.
- The remainder-in-`a1` contract between helpers is an internal but important coupling.

## Test/Build Signals
- Runtime tests should cover divide-by-zero convention, `INT_MIN / -1`, signed modulo sign rules, and RV32 vs RV64 aliasing behavior.
