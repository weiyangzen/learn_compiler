# Research: sources/gcc/libcpp/configure.ac

## Purpose

This `configure.ac` drives Autoconf generation for `libcpp` as a standalone buildable component inside GCC. Its job is to probe the host toolchain and libc environment, choose warning and code-generation flags, enable or disable optional behaviors, and emit the `config.h` and `Makefile` inputs that the C/C++ sources in `libcpp` compile against.

## Important APIs/Data Structures

- `AC_INIT`, `AC_CONFIG_SRCDIR`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, `AC_OUTPUT`: define the package identity and the final generated artifacts.
- Toolchain probes such as `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_RANLIB`, `AC_CHECK_TOOL(AR, ar)`: establish the compiler/linker utilities `libcpp` will build with.
- GCC/config helper macros such as `ACX_PROG_CC_WARNING_OPTS`, `ACX_PROG_CC_WARNINGS_ARE_ERRORS`, `ZW_CREATE_DEPDIR`, `ZW_PROG_COMPILER_DEPENDENCIES`, `GCC_CET_HOST_FLAGS`: inject GCC-specific policy around warnings, dependency generation, and host hardening.
- Feature probes such as `AC_CHECK_HEADERS`, `AC_CHECK_FUNCS`, `AC_CHECK_DECLS`, `AC_CHECK_SIZEOF`, `AC_CHECK_TYPE`, `AM_ICONV`: populate `config.h` feature macros that source files test at compile time.
- Configuration outputs and substitutions:
  - preprocessor defines: `CHECKING_P`, `ENABLE_ASSERT_CHECKING`, `ENABLE_CANONICAL_SYSTEM_HEADERS`, `ENABLE_VALGRIND_WORKAROUNDS`, `HAVE_SSSE3`, `HAVE_UCHAR`
  - substituted variables: `ETAGS`, `PACKAGE`, `USED_CATALOGS`, `MAINT`, `PICFLAG`, `CET_HOST_FLAGS`, `enable_host_shared`, `enable_host_pie`

## Control Flow

The script follows the standard Autoconf pipeline:

1. Initialize package identity and locate the source root with `ucnid.h` as the anchor.
2. Probe required build tools and compiler frontends, including a hard failure if a usable C++ compiler cannot compile a trivial program.
3. Compute warning policy, including optional warnings-as-errors behavior and `-fno-exceptions` / `-fno-rtti` when the host compiler is `g++`.
4. Probe headers, types, sizes, declarations, unlocked stdio entry points, locale support, `iconv`, gettext support, and endianness.
5. Derive higher-level policy knobs:
   - maintainer-mode comment prefixing via `MAINT`
   - release-vs-development default for `--enable-checking`
   - canonical system header handling
   - PIC/PIE selection from `--enable-host-shared` and `--enable-host-pie`
   - CET host flags only when `jit` is part of `enable_languages`
   - Valgrind workaround defines from explicit flags or checking mode
6. Emit `config.h` and `Makefile`.

One notable branch is the `--enable-checking` parser: it tokenizes the option on commas, then accumulates global and category-specific switches (`misc`, `assert`, `valgrind`, `release`) into preprocessor defines used by runtime code.

## Dependencies

- Autoconf/Automake/Gettext macro ecosystem: `aclocal`, `autoconf`, `autoheader`, `AM_*`, `ACX_*`, `ZW_*`, `GCC_CET_HOST_FLAGS`.
- Host compiler and assembler behavior: warning flag acceptance, support for compiling C++, and optional SSSE3 assembly acceptance on x86/x86_64.
- Host libc and headers for declarations like `asprintf`, `vasprintf`, `basename`, unlocked stdio routines, `setlocale`, `uint64_t`, `ptrdiff_t`, `ino_t`, `dev_t`, and `uchar`.
- External NLS/iconv support through `AM_LANGINFO_CODESET`, `ZW_GNU_GETTEXT_SISTER_DIR`, and `AM_ICONV`.

## Integration Points

- Produces `config.h`, which is included by the C/C++ sources and gates portability codepaths and optional diagnostics/checking.
- Produces `Makefile`, carrying substituted compiler flags and build-mode variables downstream into the libcpp build.
- Encodes policy consumed by the rest of the library:
  - runtime checking code can key off `CHECKING_P` and `ENABLE_ASSERT_CHECKING`
  - header canonicalization code can key off `ENABLE_CANONICAL_SYSTEM_HEADERS`
  - Valgrind-specific workarounds can key off `ENABLE_VALGRIND_WORKAROUNDS`
  - platform-specific fast paths can key off `HAVE_SSSE3`
- Its `PICFLAG` and `CET_HOST_FLAGS` outputs influence how `libcpp` objects are compiled when embedded in larger GCC host builds.

## Risks

- Portability drift: this file relies on many GCC-local M4 macros; if the macro set changes, `autoreconf` can fail before any C/C++ compilation happens.
- Probe sensitivity: warning-flag and declaration checks can misbehave on unusual compilers or non-GNU libc variants, leading to either under-enabled diagnostics or false portability assumptions.
- Release/default behavior is data-dependent on `../gcc/DEV-PHASE`; moving or changing that file changes the default checking profile.
- The CET logic intentionally disables host CET flags unless `jit` is enabled; if another consumer assumes CET is always propagated, the behavior would diverge from expectation.

## Test/Build Signals

- Positive build signal: `AC_COMPILE_IFELSE([int i;])` in C++ mode is the hard gate proving the C++ compiler is operational.
- Negative build signal: explicit `AC_MSG_ERROR` failures for missing/inoperable C++ support and missing `uint64_t`.
- Configuration-time feature signals:
  - SSSE3 availability is tested by assembling `pshufb`
  - iconv, gettext, unlocked stdio, and type-size probes shape `config.h`
  - PIC/PIE and CET flags are surfaced as make substitutions
- Final build outputs are explicit: `config.h:config.in`, `stamp-h1`, and `Makefile`.
