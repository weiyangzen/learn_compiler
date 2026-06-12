# Research: sources/automake/t/ext3.sh

## Purpose
Cover corner cases of derive_suffix wrt. file extensions: - extension declared with SUFFIXES but with no suffix rule for it - extension with a suffix rule but none that leads us to $(OBJEXT) In both cases, we don't try to create a rule; but we shouldn't fail either, because magic might be happening behind our back.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `bin_PROGRAMS = foo bar`, `foo_SOURCES = foo.goo`, `SUFFIXES = .goo`, `bar_SOURCES = bar.woo`
- explicit make targets/rules: `.woo.zoo`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `foo_SOURCES`, `SUFFIXES`, `bar_SOURCES` and defines helper targets like `.woo.zoo`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
