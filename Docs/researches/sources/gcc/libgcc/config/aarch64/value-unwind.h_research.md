# Research: sources/gcc/libgcc/config/aarch64/value-unwind.h

## Purpose
This header customizes value handling in the AArch64 unwinder, especially for ILP32 register-value storage and lazy synthesis of the pseudo-VG register.

## Important APIs/Data Structures
Important definitions are `REG_VALUE_IN_UNWIND_CONTEXT` for ILP32, the inline helper `aarch64_vg()`, and the macro `DWARF_LAZY_REGISTER_VALUE(REGNO, VALUE)` that materializes `AARCH64_DWARF_VG` on demand.

## Control Flow
The only runtime logic is `aarch64_vg()`, which executes the raw `cntd x0` instruction when the unwinder needs the VG pseudo-register. The macro-based guard ensures the instruction is only emitted for that specific pseudo-register request.

## Dependencies
It depends on surrounding unwind code honoring `DWARF_LAZY_REGISTER_VALUE` and on callers only requesting VG when running on an SVE-capable host, as the file comment notes.

## Integration Points
This header complements the broader AArch64 unwind extensions by supplying target-specific register-value semantics that generic unwinding code cannot infer on its own.

## Risks
Executing `cntd` on a host that lacks SVE would fault, so the “only call when known SVE host” precondition is significant. ILP32-specific value-storage behavior also means consumers must treat LP64 and ILP32 differently.

## Test/Build Signals
Useful signals are successful unwinder builds for both LP64 and ILP32 and correct lazy retrieval of the VG pseudo-register during unwind inspection on SVE-capable systems.
