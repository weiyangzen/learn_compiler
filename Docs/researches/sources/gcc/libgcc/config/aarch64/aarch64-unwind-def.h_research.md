# Research: sources/gcc/libgcc/config/aarch64/aarch64-unwind-def.h

## Purpose
This header extends libgcc’s DWARF frame-state structure for AArch64 pointer-authentication metadata on LP64 targets.

## Important APIs/Data Structures
It defines `aarch64_pointer_auth_key`, `_AArch64Ext_Unwind_FrameState`, and the macro `MD_ARCH_FRAME_STATE_T` that plugs the architecture-specific payload into generic unwind code.

## Control Flow
The only control flow is preprocessor gating: the definitions are suppressed for ILP32 and protected by include guards.

## Dependencies
It depends on the generic unwinder honoring `MD_ARCH_FRAME_STATE_T` and on LP64-only support for this extension.

## Integration Points
`aarch64-unwind.h` uses the `arch_fs.signing_key` field introduced here when interpreting augmentation strings and authenticating signed return addresses.

## Risks
ILP32 suppression means downstream code must not assume this extension exists universally on AArch64. Any layout mismatch with generic unwind structures would corrupt unwinder state.

## Test/Build Signals
Build success is inclusion into the AArch64 unwind path on LP64 targets. A practical signal is successful compilation of `aarch64-unwind.h` users that reference `fs->regs.arch_fs.signing_key`.
