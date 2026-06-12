# Research: sources/automake/t/lex-libobj.sh

## Purpose
Check that we can provide a personal 'yywrap' function through the LIBOBJ machinery.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_PROG_LEX`, `save_LIBS=$LIBS`, `LIBS="$LEXLIB $LIBS"`, `AC_REPLACE_FUNCS([yywrap])`, `LIBS=$save_LIBS`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `noinst_PROGRAMS = foo`, `foo_SOURCES = foo.l`, `foo_LDADD = $(LEXLIB) $(LIBOBJS)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PROG_RANLIB; AC_PROG_LEX; save_LIBS=$LIBS; LIBS="$LEXLIB $LIBS"; AC_REPLACE_FUNCS([yywrap]); ....
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `noinst_PROGRAMS`, `foo_SOURCES`, `foo_LDADD`.
- Additional fixtures are created in the temporary tree, including `yywrap.c`, `foo.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`, `./configure LEXLIB=' '`.
- The generated rules are executed through `$MAKE`, `$MAKE distclean`, `$MAKE`.
- The script decides success or failure through assertions like `grep LIBOBJS Makefile # For debugging.`, `grep '^LIBOBJS *=.*yywrap.*\.o' Makefile # Sanity check.`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep LIBOBJS Makefile # For debugging.`, `grep '^LIBOBJS *=.*yywrap.*\.o' Makefile # Sanity check.`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
