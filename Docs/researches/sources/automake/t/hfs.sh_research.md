# Research: sources/automake/t/hfs.sh

## Purpose
Automake should not think that ChangeLog == CHANGELOG on case-preserving case-insensitive filesystems (such as HFS+, on Darwin). Report from Peter O'Gorman.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE distcheck`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
