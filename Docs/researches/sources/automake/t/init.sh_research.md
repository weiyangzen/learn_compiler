# Research: sources/automake/t/init.sh

## Purpose
Make sure we give a sensible error message when AC_INIT and AM_INIT_AUTOMAKE are both given less than two arguments.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- The script decides success or failure through assertions like `$FGREP AC_PACKAGE_VERSION stderr && exit 1`, `grep 'configure\.ac:.* AC_INIT .*arguments' stderr`.

## Dependencies
- `test-init.sh` harness bootstrap

## Integration Points
- The script integrates mainly through the shared Automake test harness and the generated files it inspects or executes.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Primary success signals are shell assertions such as `$FGREP AC_PACKAGE_VERSION stderr && exit 1`, `grep 'configure\.ac:.* AC_INIT .*arguments' stderr`.
