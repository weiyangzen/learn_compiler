# Research: sources/automake/t/install-sh-unittests.sh

## Purpose
Various install-sh checks.

## Important APIs/Data Structures
- local shell functions: `install_sh_fail()`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- The script decides success or failure through assertions like `./install-sh ${1+"$@"} 2>stderr && { cat stderr >&2; exit 1; }`, `$EGREP "install-sh:.* $err_rx" stderr || exit 1`, `install_sh_fail 'no input file specified'`, `install_sh_fail 'no input file specified' dest`, `install_sh_fail 'no input file specified' -m 644 dest`, `install_sh_fail 'no input file specified' -c -t dest`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- custom test directory policy via `am_create_testdir=empty`
- shell-script extraction helper `get_shell_script` from the test harness

## Integration Points
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Primary success signals are shell assertions such as `./install-sh ${1+"$@"} 2>stderr && { cat stderr >&2; exit 1; }`, `$EGREP "install-sh:.* $err_rx" stderr || exit 1`, `install_sh_fail 'no input file specified'`, `install_sh_fail 'no input file specified' dest`, `install_sh_fail 'no input file specified' -m 644 dest`, `install_sh_fail 'no input file specified' -c -t dest`, ....
- Runtime behavior is checked directly through commands like `./install-sh ${1+"$@"} 2>stderr && { cat stderr >&2; exit 1; }`, `./install-sh $opts`, `./install-sh $opts d0`, `./install-sh $opts d1 d2 d3 d4`.
