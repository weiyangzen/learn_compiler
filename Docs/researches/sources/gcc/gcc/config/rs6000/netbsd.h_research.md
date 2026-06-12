# Research: sources/gcc/gcc/config/rs6000/netbsd.h

## Purpose
This header adapts the rs6000 target to PowerPC NetBSD. It strips out generic GNU-user/SysV4 defaults that conflict with NetBSD conventions and replaces them with NetBSD-specific preprocessor, linker, start/end file, type, and debugging definitions.

## Important APIs/data structures
- Replaces `TARGET_OS_CPP_BUILTINS()` with `NETBSD_OS_CPP_BUILTINS_ELF()` plus explicit PowerPC defines/asserts.
- Overrides `RS6000_CPU_CPP_ENDIAN_BUILTINS()` to avoid clashes with NetBSD headers.
- Sets `SIZE_TYPE` to `"unsigned int"` and `PTRDIFF_TYPE` to `"int"` to match `<machine/ansi.h>`.
- Rebinds `CPP_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LIB_SPEC`, and `SUBTARGET_EXTRA_SPECS` to NetBSD-specific fragments.

## Control flow
There is one important runtime-preprocessor branch in `RS6000_CPU_CPP_ENDIAN_BUILTINS()`, which emits `__BIG_ENDIAN__` or `__LITTLE_ENDIAN__` and corresponding asserts based on `BYTES_BIG_ENDIAN`. Otherwise the file is declarative and changes later driver/backend behavior through macros.

## Dependencies
- Depends on NetBSD target support macros such as `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`, `NETBSD_STARTFILE_SPEC`, and `NETBSD_LIB_SPEC`.
- Builds on rs6000 base target definitions but intentionally overrides pieces that conflict with NetBSD system headers.

## Integration points
- Used by GCC driver/spec handling for NetBSD PowerPC targets.
- Affects frontend predefined macros seen by user code and system headers.
- Enables standard DWARF numbering for debugging with `RS6000_USE_DWARF_NUMBERING`.

## Risks
- Type macro mismatches with NetBSD headers would cause ABI/header incompatibility quickly.
- The header relies on a specific set of NetBSD spec fragments being available from the rest of the target configuration.
- Endian builtins are manually curated to avoid namespace conflicts, so regressions here can break header interoperability.

## Test/build signals
- Key signals are preprocessor macro tests, driver-spec tests, start/end file selection checks, and type-size compatibility tests against NetBSD headers.
- DWARF/debug-info tests are relevant because the file explicitly chooses standard numbering.
