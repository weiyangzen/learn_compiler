# Research: sources/automake/t/lflags.sh

## Purpose
Check that $(LFLAGS) takes precedence over both $(AM_LFLAGS) and $(foo_LFLAGS). Please keep this in sync with the sister tests: - lflags-cxx.sh - yflags.sh - yflags-cxx.sh

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_SUBST([CC], [false])`, `AC_SUBST([LEX], ['$(abs_top_srcdir)'/fake-lex])`, `AC_SUBST([LEX_OUTPUT_ROOT], [lex.yy])`, `AC_SUBST([LEXLIB], [''])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = no-dependencies`, `bin_PROGRAMS = foo bar`, `foo_SOURCES = main.c foo.l`, `bar_SOURCES = main.c bar.l`, `AM_LFLAGS = __am_flags__`, `bar_LFLAGS = __bar_flags__`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_SUBST([CC], [false]); AC_SUBST([LEX], ['$(abs_top_srcdir)'/fake-lex]); AC_SUBST([LEX_OUTPUT_ROOT], [lex.yy]); AC_SUBST([LEXLIB], ['']); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `foo_SOURCES`, `bar_SOURCES`, `AM_LFLAGS`, `bar_LFLAGS`.
- Additional fixtures are created in the temporary tree, including `fake-lex`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `run_make LFLAGS=__user_flags__ foo.c bar-bar.c`.
- The script decides success or failure through assertions like `grep '\$(LFLAGS).*\$(bar_LFLAGS)' Makefile.in && exit 1`, `grep '\$(LFLAGS).*\$(AM_LFLAGS)' Makefile.in && exit 1`, `run_make LFLAGS=__user_flags__ foo.c bar-bar.c`, `grep '__am_flags__.*__user_flags__' foo.c`, `grep '__bar_flags__.*__user_flags__' bar-bar.c`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `cc`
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
- Primary success signals are shell assertions such as `grep '\$(LFLAGS).*\$(bar_LFLAGS)' Makefile.in && exit 1`, `grep '\$(LFLAGS).*\$(AM_LFLAGS)' Makefile.in && exit 1`, `run_make LFLAGS=__user_flags__ foo.c bar-bar.c`, `grep '__am_flags__.*__user_flags__' foo.c`, `grep '__bar_flags__.*__user_flags__' bar-bar.c`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
