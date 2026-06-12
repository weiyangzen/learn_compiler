# Research: sources/automake/t/install-sh-option-S.sh

## Purpose
More install-sh checks: option -S SUFFIX should create backups.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- The script decides success or failure through assertions like `test -r file.BAK`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `non-root`
- shell-script extraction helper `get_shell_script` from the test harness

## Integration Points
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Primary success signals are shell assertions such as `test -r file.BAK`.
- Runtime behavior is checked directly through commands like `./install-sh -S .BAK newfile file`.
