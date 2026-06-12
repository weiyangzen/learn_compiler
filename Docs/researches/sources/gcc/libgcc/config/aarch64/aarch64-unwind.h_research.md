# Research: sources/gcc/libgcc/config/aarch64/aarch64-unwind.h

## Purpose
This header adds AArch64-specific unwinding behavior for pointer authentication, guarded control stack interaction, and SME ZA cleanup.

## Important APIs/Data Structures
It defines RA-state register constants, the `aarch64_ra_signing_method_t` enum, inline helpers for reading/writing RA state, CIE augmentation handling, frame initialization, return-address demangling, and the unwind hook macros `MD_ARCH_EXTENSION_CIE_AUG_HANDLER`, `MD_ARCH_EXTENSION_FRAME_INIT`, `MD_DEMANGLE_RETURN_ADDR`, `MD_FRAME_LOCAL_REGISTER_P`, `_Unwind_Frames_Extra`, and `_Unwind_Frames_Increment`.

## Control Flow
Frame setup initializes the architecture extension state to key A and “unsigned RA”. During unwind, `aarch64_demangle_return_addr` inspects either frame-state metadata or context registers to determine whether a return address must be authenticated with `AUTIA1716` or `AUTIB1716`. The extra unwind hooks disable ZA through `__libgcc_arm_za_disable` and pop GCS entries when needed; the increment hook also validates the GCS contents against computed return addresses or signal-frame tokens.

## Dependencies
It depends on `aarch64-unwind-def.h`, generic libgcc unwind structures, AArch64 builtins for pointer authentication and GCS operations, and the hidden assembly helper `__libgcc_arm_za_disable`.

## Integration Points
OS-specific unwind headers like `freebsd-unwind.h`, `gnu-unwind.h`, and `linux-unwind.h` include this file. It is therefore the core architectural overlay on top of per-OS fallback frame logic.

## Risks
This header encodes nontrivial security-sensitive policy. Mistakes in RA-state toggling, key selection, or GCS accounting can either break exception unwinding or weaken PAC/GCS guarantees. The comments already flag undefined behavior if certain DWARF directives are mixed incorrectly.

## Test/Build Signals
Build signals include successful compilation with the required AArch64 builtins enabled. Runtime signals include correct unwinding through PAC-signed frames, proper GCS validation/failure behavior, and ZA cleanup when exceptions cross lazy-save SME frames.
