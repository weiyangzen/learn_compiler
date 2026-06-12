# Research: sources/automake/t/lex-depend-cxx.sh

## Purpose
Test to make sure dependencies work with Lex/C++. Test synthesized from PR automake/6.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CXX`, `AM_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `noinst_PROGRAMS = joe moe`, `joe_SOURCES = joe.ll`, `moe_SOURCES = moe.l++`, `LDADD = $(LEXLIB)`
- explicit make targets/rules: `.PHONY`, `test-deps-exist`, `test-obj-updated`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CXX; AM_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `noinst_PROGRAMS`, `joe_SOURCES`, `moe_SOURCES`, `LDADD` and defines helper targets like `.PHONY`, `test-deps-exist`, `test-obj-updated`.
- Additional fixtures are created in the temporary tree, including `joe.ll`, `my-hdr.hxx`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --enable-dependency-tracking`.
- The generated rules are executed through `$MAKE test-deps-exist`, `$MAKE`, `$MAKE test-obj-updated`.
- The script decides success or failure through assertions like `$FGREP joe.Po Makefile.in`, `$FGREP moe.Po Makefile.in`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'c++ lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$FGREP joe.Po Makefile.in`, `$FGREP moe.Po Makefile.in`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
