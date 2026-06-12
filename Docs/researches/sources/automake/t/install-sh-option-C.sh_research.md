# Research: sources/automake/t/install-sh-option-C.sh

## Purpose
More install-sh checks: check -C.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- The script decides success or failure through assertions like `is_newest file d1/file`, `diff file d1/file`, `test -r d1/file`, `test ! -w d1/file`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `non-root`
- custom test directory policy via `am_create_testdir=empty`
- shell-script extraction helper `get_shell_script` from the test harness

## Integration Points
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.

## Test/Build Signals
- Primary success signals are shell assertions such as `is_newest file d1/file`, `diff file d1/file`, `test -r d1/file`, `test ! -w d1/file`.
- Runtime behavior is checked directly through commands like `./install-sh -d d1`, `./install-sh -C file d1`, `./install-sh -C file d1`, `./install-sh -C file d1`.
