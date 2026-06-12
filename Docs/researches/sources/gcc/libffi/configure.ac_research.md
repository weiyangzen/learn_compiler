# Research: sources/gcc/libffi/configure.ac

## Purpose
This is libffi's Autoconf entrypoint. It defines the package version, discovers the target ABI configuration, selects target-specific source directories, probes toolchain features, and emits the generated build files and `fficonfig.h` used by the rest of libffi.

## Important APIs/Data Structures
Autoconf/Automake macros dominate the file: `AC_INIT`, `AC_CONFIG_HEADERS`, `AC_PROG_CC`, `LT_INIT`, `AC_CHECK_*`, `AM_CONDITIONAL`, `AC_DEFINE`, `AC_SUBST`, `AC_CONFIG_FILES`, and `AC_CONFIG_LINKS`. Key state variables are `TARGET`, `TARGETDIR`, `TARGET_OBJ`, `FFI_EXEC_TRAMPOLINE_TABLE`, `HAVE_LONG_DOUBLE`, `HAVE_LONG_DOUBLE_VARIANT`, and `toollibffidir`.

## Control Flow
The script starts with generic project setup, then loads `configure.host` to resolve `TARGETDIR` and target support. It next performs feature probes for assembler capabilities, pointer authentication, unwind section flags, hidden visibility, executable-trampoline strategy, and installation layout. The end of the file computes target object lists, creates `include/` and `src/$TARGETDIR`, wires `include/ffitarget.h` to the chosen backend, and emits `Makefile` fragments and headers.

## Dependencies
It depends on Autoconf, Automake, Libtool, GCC-side m4 helpers under `../config/`, and the sourced `configure.host`. Runtime probes depend on the chosen compiler, assembler, linker, `readelf`, and sometimes target SDK behavior.

## Integration Points
Every architecture backend in `src/` is selected through `TARGETDIR` and the `include/ffitarget.h:src/$TARGETDIR/ffitarget.h` config link. The trampoline-related defines (`FFI_EXEC_TRAMPOLINE_TABLE`, `FFI_EXEC_STATIC_TRAMP`, `FFI_MMAP_EXEC_WRIT`, pointer-auth support) directly steer the C and assembly implementations in the ARM and AArch64 files from this work item.

## Risks
This file mixes generic probes with hard-coded target cases, so new targets or toolchain revisions can silently land in the wrong capability branch. The executable-trampoline policy is especially brittle because it depends on OS security rules, linker behavior, and architecture-specific assembly all agreeing.

## Test/Build Signals
Positive build signals are successful generation of `fficonfig.h`, `include/Makefile`, `include/ffi.h`, `Makefile`, `testsuite/Makefile`, `man/Makefile`, and `libffi.pc`. The file also writes `local.exp` for the testsuite and rejects unsupported hosts early with `AC_MSG_ERROR`, so configure-time failures are the main validation path here.
