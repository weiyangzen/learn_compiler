# Research: sources/automake/t/gcj4.sh

## Purpose
Make sure dependency tracking works for Java.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_PROG_GCJ`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_PROGRAMS = convert`, `convert_SOURCES = convert.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_PROG_GCJ; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `convert_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure >stdout || { cat stdout; exit 1; }`.
- The script decides success or failure through assertions like `./configure >stdout || { cat stdout; exit 1; }`, `grep 'dependency style of gcj' stdout >filt`, `test $(wc -l < filt) = 1`, `grep -v none filt`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `gcj`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- This script leans on generated-file or configuration-time validation, which can miss build-stage regressions that only appear after `make`.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `./configure >stdout || { cat stdout; exit 1; }`, `grep 'dependency style of gcj' stdout >filt`, `test $(wc -l < filt) = 1`, `grep -v none filt`.
