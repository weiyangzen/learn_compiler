# Research: sources/bison/configure.ac

## Purpose
`configure.ac` is the top-level Autoconf script for Bison. It defines package identity, compiler and toolchain probes, feature toggles for optional language backends, warning policy, gettext and gnulib integration, test-suite setup, and the list of files produced by `configure`.

## Important APIs/Data Structures
- Core Autoconf/Automake entry points: `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- Gnulib hooks: `gl_EARLY`, `gl_INIT`, `gl_WARN_ADD`, and `gl_LIBTEXTSTYLE_OPTIONAL`.
- Bison-specific macros: `BISON_CXXSTD`, `BISON_TEST_FOR_WORKING_C_COMPILER`, `BISON_TEST_FOR_WORKING_CXX_COMPILER`, `BISON_C_COMPILER_POSIXLY_CORRECT`, `BISON_CXX_COMPILER_POSIXLY_CORRECT`, and `BISON_I18N`.
- Conditionals such as `ENABLE_CXX11`, `ENABLE_CXX14`, `ENABLE_D`, `ENABLE_JAVA`, `ENABLE_YACC`, `FLEX_WORKS`, `FLEX_CXX_WORKS`, `CROSS_COMPILING`, and `ENABLE_BISTROMATHIC`.
- Warning flag accumulators like `WARN_CFLAGS`, `WARN_CXXFLAGS`, `WARN_CFLAGS_TEST`, `WARN_CXXFLAGS_TEST`, and `WERROR_*`.

## Control Flow
- The script starts by establishing package metadata, macro directories, and Automake mode selection based on the package version string.
- It probes C and C++ compilers, runs an early gnulib phase, and checks whether GCC pragma push/pop is usable.
- If `--enable-gcc-warnings` is enabled, it builds layered warning profiles for C, C++, and tests, using `gl_WARN_ADD` to keep only supported flags.
- It then validates working C/C++ compilers, probes optional D and Java toolchains, and configures whether to build `yacc`.
- Tool detection follows for Flex, Yacc, GNU M4, Perl, help2man, xsltproc, and Valgrind.
- The later phase initializes gnulib, gettext, runtime translation support, benchmark scripts, and the Autotest harness.
- Before output, `AC_CONFIG_COMMANDS_PRE` rewrites `gl_LIBOBJS` naming to match Automake API-version-specific library naming.

## Dependencies
- Recent Autoconf (`2.71`) and Automake (`1.15` minimum in this script).
- A gnulib import with corresponding local M4 macros.
- Custom Bison M4 macros from `m4/`.
- Optional external tools: Flex, GNU M4, Perl, help2man, xsltproc, Valgrind, Graphviz `dot`, Java toolchain, and D compiler.
- Gettext infrastructure for both application and runtime parser translations.

## Integration Points
- Generates `lib/config.h` and key makefiles used throughout the Bison tree.
- Produces helper scripts such as `src/yacc`, `etc/bench.pl`, and `tests/bison` with executable permissions.
- Establishes build conditionals that control which skeletons, tests, and examples are compiled.
- Couples with `runtime-po` and `gnulib-po` so generated parsers can use translated runtime messages.
- Exposes tool paths and compiler capability flags to downstream Makefile logic.

## Risks
- The warning-flag logic is intentionally complex and compiler-specific; small toolchain changes can alter build strictness unexpectedly.
- Optional backend support depends on external tools being present and working, so feature availability varies heavily by host.
- The Flex fallback path deliberately disables lex support when Flex is absent, which can mask partial environments.
- The `gl_LIBOBJS` name rewrite is Automake-version-sensitive; changes in upstream Automake naming conventions could break cleanup or linking.

## Test/Build Signals
- Successful `autoreconf` and `./configure` runs are the primary signal that the macro graph is consistent.
- `ENABLE_*` conditionals directly affect whether D, Java, C++ standard variants, and yacc compatibility are exercised in CI.
- Valgrind suppression discovery, gettext setup, and `tests/atlocal` generation are strong indicators that the test harness is fully configured.
