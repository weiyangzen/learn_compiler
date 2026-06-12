# Research: sources/gcc/gcc/config/bfin/uclinux.h

## Purpose
This header specializes Blackfin for uClinux. It selects uClinux startup files, GNU userland predefines, library sequencing, synchronization support, and explicitly disables FDPIC support for this subtarget.

## Important APIs/Data Structures
- `STARTFILE_SPEC` uses `crt1`, `crti`, `crtbegin`, and `crtlibid`.
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `LINK_GCC_C_SEQUENCE_SPEC` adjusts library order and optional fast-fp linking.
- `TARGET_SUPPORTS_SYNC_CALLS 1` advertises synchronization call support.
- `SUBTARGET_FDPIC_NOT_SUPPORTED` marks FDPIC as unavailable in this environment.

## Control Flow
- Driver and linker processing use the overridden startup and library specs for uClinux targets.
- Preprocessing injects GNU userland OS builtins.
- Generic GCC synchronization logic sees this target as supporting sync calls.
- FDPIC-related code in the broader Blackfin configuration can key off `SUBTARGET_FDPIC_NOT_SUPPORTED`.

## Dependencies
- Depends on the surrounding Blackfin backend defaults from `bfin.h`.
- Uses GNU userland preprocessor helper macros.
- Assumes the uClinux sysroot provides the named startup objects and libraries.

## Integration Points
- Serves as the Blackfin/uClinux environment layer on top of the common Blackfin ABI and code generator.
- Influences both driver behavior and feature gating for FDPIC-related support.

## Risks
- Startup and library spec mismatches surface only at link time.
- The explicit FDPIC prohibition must stay consistent with driver options and runtime packaging to avoid contradictory configurations.
- The minimal override style means missing uClinux-specific ABI differences would need to be handled elsewhere.

## Test/Build Signals
- Link tests should confirm correct startup file ordering and successful non-FDPIC uClinux links.
- Option tests should verify that FDPIC-sensitive modes are rejected or disabled as intended.
- Preprocessor tests should verify GNU userland builtin availability.
