# Research: sources/gcc/libgcc/config/aarch64/__arm_tpidr2_save.S

## Purpose
This routine commits a lazy SME ZA save into the buffer described by the current `TPIDR2_EL0` block.

## Important APIs/Data Structures
The main API is `__arm_tpidr2_save`; it also defines the hidden alias `__libgcc_arm_tpidr2_save` for internal callers like `__arm_za_disable`. It reads the hidden `__aarch64_have_sme` flag and interprets the current `TPIDR2_EL0` block layout the same way as the restore routine.

## Control Flow
The routine exits immediately if SME is unavailable or `TPIDR2_EL0` is zero. It then validates reserved bytes, checks for a non-null save buffer and nonzero slice count, and iterates over ZA slices with `str za[...]` plus `addsvl`. Validation failures branch to the same framed abort sequence used by the restore path.

## Dependencies
It depends on `aarch64-asm.h`, the SME ISA, the `__aarch64_have_sme` runtime gate, and libc `abort`.

## Integration Points
This routine is called by `__arm_za_disable` through the hidden alias and is part of the runtime machinery that makes ZA lazy-save semantics usable across unwinding and signal interactions.

## Risks
Like restore, it relies on strict ABI layout and hard-aborts on malformed metadata. If `__aarch64_have_sme` is wrong, the code could skip required saves or fault executing SME instructions.

## Test/Build Signals
Expected signals are correct early returns on unsupported systems or null `TPIDR2_EL0`, successful writes into the lazy-save buffer, and an emitted hidden alias symbol for internal linkage.
