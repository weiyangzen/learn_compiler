# Research: sources/automake/t/extra-sources.sh

## Purpose
Test to make sure EXTRA_..._SOURCES actually works. Bug report from Henrik Frystyk Nielsen.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `bin_PROGRAMS = www`, `www_SOURCES = www.c`, `EXTRA_www_SOURCES = xtra.c`, `www_LDADD = @extra_stuff@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `www_SOURCES`, `EXTRA_www_SOURCES`, `www_LDADD`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep '@am__include@ .*/xtra\.Po' Makefile.in`, `grep '^am__depfiles_remade =.*/xtra.Po' Makefile.in`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '@am__include@ .*/xtra\.Po' Makefile.in`, `grep '^am__depfiles_remade =.*/xtra.Po' Makefile.in`.
