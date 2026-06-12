# Research: sources/automake/t/instdat2.sh

## Purpose
Test that installing under $exec_prefix is handled by install-exec. Testing with headers for instance.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `inclexecdir = $(exec_prefix)/include`, `inclexec_HEADERS = my-config.h`, `incldatadir = $(prefix)/include`, `incldata_HEADERS = my-data.h`, `data_DATA = data`, `sysconf_DATA = data`, `localstate_DATA = data`, `pkgdata_DATA = data`, `bin_SCRIPTS = script`, `sbin_SCRIPTS = script`, `libexec_SCRIPTS = script`, `pkgdata_SCRIPTS = script`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `inclexecdir`, `inclexec_HEADERS`, `incldatadir`, `incldata_HEADERS`, `data_DATA`, `sysconf_DATA`.
- Additional fixtures are created in the temporary tree, including `expected`, `expected`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `diff expected produced`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `diff expected produced`.
