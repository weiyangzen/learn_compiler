# Research: sources/automake/t/instdir2.sh

## Purpose
If $(foodir) is the empty string, then nothing should be installed there. This test ensures this also if $(foo_PRIMARY) is nonempty, see 'instdir.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_SUBST([foodir], ['${datadir}'/foo])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_SCRIPTS = s`, `nobase_bin_SCRIPTS = ns sub/ns`, `data_DATA = d`, `nobase_data_DATA = nd sub/nd`, `include_HEADERS = h`, `nobase_include_HEADERS = nh sub/nh`, `foo_DATA = f`, `nobase_foo_DATA = nf sub/nf`, `bardir = $(datadir)/bar`, `bar_DATA = b`, `nobase_bar_DATA = nb sub/nb`, `man1_MANS = m1.1`
- additional `Makefile.am` assignments beyond the first 12: 3 more

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_SUBST([foodir], ['${datadir}'/foo]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_SCRIPTS`, `nobase_bin_SCRIPTS`, `data_DATA`, `nobase_data_DATA`, `include_HEADERS`, `nobase_include_HEADERS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
