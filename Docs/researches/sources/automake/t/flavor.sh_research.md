# Research: sources/automake/t/flavor.sh

## Purpose
Make sure flavors like 'cygnus', 'gnu', 'gnits' and command line options like '--ignore-deps' and '--silent-rules' are preserved across automake reruns.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_MAINTAINER_MODE`, `AC_OUTPUT`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_MAINTAINER_MODE; AC_OUTPUT.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --enable-maintainer-mode`.
- The generated rules are executed through `$MAKE`, `$MAKE`, `$MAKE`.
- The script decides success or failure through assertions like `grep " $flavor" Makefile`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.

## Risks
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep " $flavor" Makefile`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
