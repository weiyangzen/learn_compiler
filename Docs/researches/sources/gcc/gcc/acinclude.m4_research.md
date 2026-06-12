# Research: sources/gcc/gcc/acinclude.m4

## Purpose

`acinclude.m4` is GCC's local Autoconf macro library for configure-time feature detection. It defines reusable probes that GCC's configure scripts can invoke to normalize host/build/target differences before generating makefiles and configuration headers.

## Important APIs/data structures

- `gcc_AC_CHECK_DECL` and `gcc_AC_CHECK_DECLS`: wrapper macros that test whether symbols are declared in a given include context and emit `HAVE_DECL_*` defines.
- `gcc_AC_PROG_CMP_IGNORE_INITIAL`: detects whether `cmp` supports byte-skipping modes and exports `make_compare_target`.
- `gcc_AC_PROG_LN_S`: chooses the best link/copy command and substitutes `LN_S`.
- `gcc_AC_FUNC_MKDIR_TAKES_ONE_ARG`: determines whether `mkdir` takes one or two arguments and defines `MKDIR_TAKES_ONE_ARG`.
- `gcc_AC_PROG_INSTALL`: picks a BSD-compatible install program and substitutes `INSTALL`, `INSTALL_PROGRAM`, and `INSTALL_DATA`.
- `gcc_AC_C_ENUM_BF_UNSIGNED`, `gcc_AC_C_CHAR_BIT`, `gcc_AC_INITFINI_ARRAY`, `gcc_CHECK_ATTRIBUTE_ALIAS`, `gcc_GAS_FLAGS`, `gcc_GAS_CHECK_FEATURE`, `gcc_AC_BUILD_EXEEXT`, and `GCC_GLIBC_VERSION_GTE_IFELSE`: later-stage probes for compiler, assembler, linker, ELF constructor-array, and glibc behavior.
- The main persistent data structures are Autoconf cache variables such as `gcc_cv_have_decl_*`, `gcc_cv_prog_cmp_skip`, `gcc_cv_prog_LN_S`, `gcc_cv_initfini_array`, and `gcc_cv_as_flags`.

## Control flow

Most macros follow the standard Autoconf pattern:

- announce a check with `AC_MSG_CHECKING` or `AC_CACHE_CHECK`,
- compile, link, preprocess, run, or shell-test a tiny probe,
- cache the result in a `gcc_cv_*` variable,
- export a preprocessor define or substituted make variable.

The most involved control flow is in `gcc_AC_INITFINI_ARRAY` and `gcc_GAS_CHECK_FEATURE`:

- `gcc_AC_INITFINI_ARRAY` branches on native vs cross builds, target family, linker provenance, and ELF/C library support, then assembles and inspects synthetic objects to verify `.init_array`/`.fini_array` ordering.
- `gcc_GAS_FLAGS` computes default assembler mode flags from target triples and toolchain flavor.
- `gcc_GAS_CHECK_FEATURE` writes a temporary assembly file, invokes the configured assembler with the computed flags, optionally runs extra validation logic, and conditionally executes caller-supplied success/failure fragments.

## Dependencies

- Heavy dependence on Autoconf/M4 primitives such as `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_COMPILE_IFELSE`, `AC_RUN_IFELSE`, `AC_PREPROC_IFELSE`, `AC_TRY_COMMAND`, `AC_SUBST`, and `AC_DEFINE`.
- Shell tools used inside probes include `cmp`, `ln`, `cp`, `grep`, assembler/linker programs, and `objdump`.
- Toolchain/environment variables such as `build`, `host`, `target`, `gcc_cv_as`, `gcc_cv_ld`, `glibc_version_major`, and `glibc_version_minor` drive behavior.

## Integration points

- Included by `aclocal.m4`, which then feeds GCC's configure generation.
- Results flow into generated `config.h`-style headers via `AC_DEFINE` and into generated makefiles via `AC_SUBST`.
- The assembler/linker probes influence whether GCC and target libraries enable constructor arrays, alias attributes, and assembler-specific code paths.

## Risks

- Several macros use `AC_RUN_IFELSE`, so native builds get stronger validation than cross builds; cross cases often fall back to guesses.
- `gcc_AC_CHECK_DECL` depends on include ordering and local fallback headers; the macro works around some false positives, but caller context still matters.
- `gcc_AC_INITFINI_ARRAY` encodes detailed assumptions about ELF link ordering and Solaris/GNU linker behavior; toolchain drift can invalidate the heuristics.
- `gcc_AC_PROG_INSTALL` and `gcc_AC_PROG_LN_S` prefer compatibility over strict correctness, so degraded fallbacks can mask environment weaknesses.

## Test/build signals

- Explicit configure-time signals include `HAVE_DECL_*`, `ENUM_BITFIELDS_ARE_UNSIGNED`, `CHAR_BIT`, `HAVE_INITFINI_ARRAY_SUPPORT`, and `HAVE_ATTRIBUTE_ALIAS`.
- Make-time signals exported from this file include `LN_S`, `INSTALL*`, and `make_compare_target`.
- Temporary-file assembly/link tests in `gcc_AC_INITFINI_ARRAY` and `gcc_GAS_CHECK_FEATURE` are the clearest build validation mechanisms in the file.
