# Research: sources/gcc/config/acinclude.m4

## Purpose
`acinclude.m4` collects custom Autoconf macros used by older GCC/Cygwin-oriented configure logic. It focuses on validating cross compilers and locating required libraries and support directories in build trees.

## Important APIs/data structures
Defined macros include `CYG_AC_PROG_CXX_CROSS`, `CYG_AC_PROG_GXX_WORKS`, `CYG_AC_PROG_CC_CROSS`, `CYG_AC_PROG_GCC_WORKS`, `CYG_AC_PATH_BFD`, `CYG_AC_PATH_OPCODES`, `CYG_AC_PATH_DEJAGNU`, `CYG_AC_PATH_INTL`, `CYG_AC_PATH_LIBIBERTY`, `CYG_AC_PATH_ILU`, `CYG_AC_C_ENDIAN`, and `CYG_AC_PATH_LIBGCC`. Important substituted outputs include `CC`, `CXX`, `BFDHDIR`, `BFDLIB`, `OPCODESLIB`, `RUNTESTDIR`, `DEJAGNULIB`, `INTLHDIR`, `INTLLIB`, `LIBIBERTY`, `ILU*`, `ENDIAN`, and `LIBGCC`.

## Control flow
Most macros follow a probe-cache-substitute pattern. The cross-compiler checks avoid full linking, inspect `--print-libgcc`, and confirm that compiler executables and runtime libraries exist in expected locations. The path macros walk relative directory lists upward from the current tree until they find headers or archives. `CYG_AC_C_ENDIAN` compiles feature tests to determine byte order.

## Dependencies
These macros depend on core Autoconf primitives, shell tools like `sed`, and GCC toolchain conventions such as `libgcc.a`, `cc1plus`, build-tree layouts, and DejaGNU/libiberty locations.

## Integration points
They are expanded by configure scripts that need build-tree-relative component discovery and old-style cross-tool validation. Their substituted variables feed generated makefiles and test harnesses.

## Risks
This file encodes assumptions about historic GCC build layouts and cross-compiler internals. Those assumptions can fail for nonstandard install trees or newer toolchains, producing false negatives or brittle configure failures.

## Test/build signals
Signals include configure cache entries being populated, clear `AC_MSG_ERROR` failures when a compiler is unusable, and generated makefiles receiving include/library paths that allow dependent components to compile and link.
