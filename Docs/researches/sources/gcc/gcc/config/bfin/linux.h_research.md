# Research: sources/gcc/gcc/config/bfin/linux.h

## Purpose
This header adapts the Blackfin backend for GNU/Linux. It overrides driver defaults, preprocessor OS builtins, startup-file selection, library sequencing, preprocessor specs, linker specs, and atomic/synchronization support.

## Important APIs/Data Structures
- `SUBTARGET_DRIVER_SELF_SPECS` injects `-mfdpic` unless explicitly disabled and adds `-micplb`.
- `TARGET_OS_CPP_BUILTINS()` delegates to `GNU_USER_TARGET_OS_CPP_BUILTINS()`.
- `STARTFILE_SPEC` selects Linux crt objects including PIE/shared variants and `crtreloc.o`.
- `LINK_GCC_C_SEQUENCE_SPEC` adjusts library ordering for static and dynamic links and includes fast-fp and libatomic handling.
- `CPP_SPEC` adds `_POSIX_SOURCE` and `_REENTRANT`.
- `LINK_SPEC` selects ELF flavor, dynamic/static policy, dynamic linker path, and init/fini symbols.
- `TARGET_SUPPORTS_SYNC_CALLS 1` advertises synchronization helper availability.

## Control Flow
- Driver option processing rewrites Linux Blackfin invocations before compilation and link phases begin.
- The preprocessor builtin hook injects GNU/Linux OS macros for user code.
- Link command construction uses the overridden startup and link specs to choose crt objects, dynamic linker, and library grouping.
- Generic GCC synchronization decisions consult `TARGET_SUPPORTS_SYNC_CALLS`.

## Dependencies
- Depends on GNU userland support macros such as `GNU_USER_TARGET_OS_CPP_BUILTINS()` and `LINK_LIBATOMIC_SPEC`.
- Builds on top of `bfin.h` defaults, overriding only the Linux-specific pieces.
- Assumes Linux Blackfin runtime files like `crt1.o`, `crtreloc.o`, and `/lib/ld-uClibc.so.0` are part of the target sysroot.

## Integration Points
- Integrates the Blackfin backend with the GNU/Linux userland ABI and linker layout.
- Influences both preprocessing semantics and linker behavior for all Linux Blackfin compilations.
- Coordinates with the FDPIC-aware Blackfin runtime and shared-library model.

## Risks
- Hardcoded dynamic-linker and crt object names can drift from sysroot contents.
- Implicit `-mfdpic` changes ABI expectations and can surprise builds that assume non-FDPIC defaults.
- Static/shared/PIE branches in the specs are difficult to validate mentally and are easy to regress.

## Test/Build Signals
- Link tests should cover static, shared, PIE, and default dynamic builds.
- Preprocessor tests should verify `_POSIX_SOURCE`, `_REENTRANT`, and GNU OS builtin behavior.
- Atomic and synchronization tests should confirm that Linux Blackfin enables the expected runtime calls.
