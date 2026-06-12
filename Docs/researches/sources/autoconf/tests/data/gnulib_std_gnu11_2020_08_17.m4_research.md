# Research: sources/autoconf/tests/data/gnulib_std_gnu11_2020_08_17.m4

## Purpose

This file is a vendored snapshot of Autoconf C/C++ standard-detection logic, carried so Gnulib-era projects can prefer GNU C11 and C++11 even when developers do not yet have Autoconf 2.70+. In this repository it sits under `tests/data`, so it also functions as realistic macro input for test coverage.

## Important APIs/data structures

- Compiler discovery entry points: `AC_PROG_CC` and `AC_PROG_CXX`.
- Standard probe helpers: `_AC_C_STD_TRY`, `_AC_PROG_CC_C99`, `_AC_PROG_CC_C11`, `_AC_CXX_STD_TRY`, `_AC_PROG_CXX_CXX98`, `_AC_PROG_CXX_CXX11`.
- Compatibility aliases: obsolete `AU_DEFUN` wrappers such as `AC_PROG_CC_C99` and `AC_PROG_CC_STDC`.
- Probe state is cached in variables like `ac_cv_prog_cc_c11`, `ac_cv_prog_cc_c99`, `ac_cv_prog_cxx_cxx11`, and `ac_cv_prog_cxx_cxx98`.
- Test programs are encoded as macro fragments such as `_AC_C_C99_TEST_HEADER`, `_AC_C_C99_TEST_BODY`, `_AC_CXX_CXX11_TEST_HEADER`, and related bodies.

## Control flow

The file first redefines `AC_PROG_CC` and `AC_PROG_CXX` so compiler discovery also evaluates standard support. Each `_STD_TRY` helper builds a temporary compile test, iterates through candidate compiler flags, caches the first successful option, and appends it to `CC` or `CXX` when needed. The C path prefers C11, falls back to C99, then C89-like support; the C++ path prefers C++11, then C++98. Several large header/body macros encode language and library feature tests so the decision is driven by actual compilation rather than compiler-version heuristics.

## Dependencies

- Deeply tied to Autoconf language and compile-test machinery: `AC_LANG_PUSH/POP`, `AC_CHECK_TOOL(S)`, `AC_CACHE_VAL`, `AC_LANG_CONFTEST`, `_AC_COMPILE_IFELSE`, `_AC_LANG_COMPILER_GNU`, and related helpers.
- Requires working C and C++ compilers plus the standard libraries/features used in the probe snippets.
- Carries compiler-specific flag knowledge for GCC, IBM XL, HP, Intel ICC, Solaris, and others.

## Integration points

- Designed to be included into `configure.ac` processing so standard selection happens transparently during normal compiler setup.
- Defines outputs and preprocessor symbols that downstream Makefiles and sources can rely on, such as `GCC`, `GXX`, and `PROTOTYPES`.
- In this repository, placement under `tests/data` means the file is also an integration fixture for parsing/generation tests rather than live build logic alone.

## Risks

- It is an explicit snapshot from older Autoconf sources, so its compiler option lists and language tests can age relative to current compilers.
- Successful probes mutate `CC` and `CXX` in place, which is correct but can surprise callers expecting immutable compiler commands.
- The file mixes modern definitions with obsolete aliases, increasing behavioral surface for compatibility testing.
- Because probe bodies are large and intricate, regressions can be caused by seemingly harmless edits to test code or quoting.

## Test/build signals

- The file is rich in compile-time signals: configure logs show which standard level and which compiler flags were accepted or rejected.
- Cache variables preserve probe outcomes across reruns.
- `AC_C_PROTOTYPES` emits feature defines when the compiler mode is sufficient.
- As test data, the file also signals whether Autoconf's test-generation machinery can cope with realistic, nontrivial macro bodies.
