# Research: sources/gcc/libgcc/config/aarch64/__arm_za_disable.S

## Purpose
This routine disables SME ZA state safely, committing any pending lazy save first and then clearing architectural state.

## Important APIs/Data Structures
The file exports `__arm_za_disable` and the hidden alias `__libgcc_arm_za_disable`. It consumes `__aarch64_have_sme` and calls the hidden alias `__libgcc_arm_tpidr2_save`.

## Control Flow
The routine exits quickly if SME is unavailable or `TPIDR2_EL0` is zero. Otherwise it creates a minimal signed frame, calls `__libgcc_arm_tpidr2_save`, zeroes `TPIDR2_EL0`, executes `smstop za`, restores the frame, and returns.

## Dependencies
It depends on `aarch64-asm.h`, on the save helper from `__arm_tpidr2_save.S`, and on correct PAC/BTI macro expansion for the configured branch-protection mode.

## Integration Points
`aarch64-unwind.h` calls `__libgcc_arm_za_disable` from `_Unwind_Frames_Extra`, making this file directly relevant to exception unwinding across ZA-using frames.

## Risks
The helper assumes the lazy-save helper preserves the stronger private ABI register set promised in comments. Any mismatch between the unwind helper and this alias contract would destabilize exception paths.

## Test/Build Signals
Build signals are the presence of both exported and hidden-alias symbols. Runtime signals are ZA being turned off and `TPIDR2_EL0` cleared after a save, with no action on platforms or threads where SME state is absent.
