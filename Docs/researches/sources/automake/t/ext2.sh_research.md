# Research: sources/automake/t/ext2.sh

## Purpose
Regression test for a bug reported by Ladislav Strojil. Using different extensions for the same language should not output the build rules several times.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CXX`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = subdir-objects`, `bin_PROGRAMS = p q r`, `p_SOURCES = a.cc b.cpp c.cxx`, `q_SOURCES = sub/d.cc sub/e.cpp sub/f.cxx`, `r_SOURCES = g.cc h.cpp i.cxx`, `r_CXXFLAGS = -DFOO`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CXX.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `p_SOURCES`, `q_SOURCES`, `r_SOURCES`, `r_CXXFLAGS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep '\.o:' Makefile.in > rules`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '\.o:' Makefile.in > rules`.
