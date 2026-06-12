# Research: sources/gcc/gcc/config/loongarch/gnu-user.h

## Purpose
This header defines the LoongArch GNU-userland target variant for glibc-based or glibc-derived libc environments. It specifies dynamic linker paths, link specs, math startup objects, preprocessor flags, and OS builtins for Linux-style userspace.

## Important APIs/Data Structures
- Type macros:
  - `WCHAR_TYPE`
  - `WCHAR_TYPE_SIZE`
- Dynamic-linker and ABI spec macros:
  - `GNU_USER_LINK_EMULATION`
  - `GLIBC_DYNAMIC_LINKER`
  - `MUSL_ABI_SPEC`
  - `MUSL_DYNAMIC_LINKER`
  - `GNU_USER_TARGET_LINK_SPEC`
- Driver integration overrides:
  - `GNU_USER_TARGET_MATHFILE_SPEC`
  - `LIB_SPEC`
  - `LINK_SPEC`
  - `ENDFILE_SPEC`
  - `SUBTARGET_CPP_SPEC`
  - `SUBTARGET_CC1_SPEC`
  - `TARGET_OS_CPP_BUILTINS`

## Control Flow
- The file is declarative and affects GCC’s driver/preprocessor behavior during GNU-user target builds.
- `GNU_USER_TARGET_LINK_SPEC` composes a complex linker spec:
  - passes `-G*`
  - selects shared/static/static-pie behavior
  - emits `-dynamic-linker <path>` for non-static non-static-pie non-shared links
  - disables relaxation when `-mno-relax` is supplied
- `GNU_USER_TARGET_MATHFILE_SPEC` injects `crtfastmath.o` for `Ofast`, `ffast-math`, or `funsafe-math-optimizations` in non-shared links.
- `TARGET_OS_CPP_BUILTINS` invokes generic GNU-user builtins and conditionally defines `_GNU_SOURCE` in C++ mode.
- `SUBTARGET_CPP_SPEC` adds `_POSIX_SOURCE` and `_REENTRANT` for `-posix` and `-pthread`.

## Dependencies
- Generic Linux/GNU target infrastructure, especially:
  - `GNU_USER_DYNAMIC_LINKER`
  - `GNU_USER_TARGET_LIB_SPEC`
  - `GNU_USER_TARGET_ENDFILE_SPEC`
  - `GNU_USER_TARGET_CC1_SPEC`
  - `GNU_USER_TARGET_OS_CPP_BUILTINS`
  - ABI helper macros `ABI_GRLEN_SPEC` and `ABI_SPEC`
- Availability of glibc or musl dynamic linker naming schemes matching the encoded paths.
- GCC front-end helper `c_dialect_cxx()`.

## Integration Points
- Layers GNU userspace behavior on top of the LoongArch architecture configuration.
- Coordinates compiler flags, linker flags, startup/end files, and predefined macros so generated binaries match the expected libc/ABI environment.
- The musl dynamic-linker path logic exists alongside the glibc path, implying integration with a broader target-selection mechanism outside this file.

## Risks
- Dynamic-linker paths are hard-coded and ABI-sensitive; mismatches lead to unusable executables.
- `GNU_USER_TARGET_LINK_SPEC` is dense and easy to regress when adding new link modes.
- `crtfastmath.o` insertion depends on optimization flags and shared/static state; incorrect ordering or omission can alter floating-point semantics.
- The file references multiple macros defined elsewhere, so configuration drift outside this header can change behavior without local edits.

## Test/Build Signals
- Spec-expansion tests should confirm correct dynamic-linker paths for glibc and musl configurations and correct handling of `-static-pie` and `-mno-relax`.
- Preprocessor tests should observe `_GNU_SOURCE`, `_POSIX_SOURCE`, and `_REENTRANT` under the expected modes.
- Link-time build tests would validate `crtfastmath.o` injection and end-file composition.
- The header has no executable code; signals are configuration and driver level.
