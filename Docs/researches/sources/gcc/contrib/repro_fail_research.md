# Research: sources/gcc/contrib/repro_fail

## Purpose
Extracts compiler invocations from a DejaGnu `.log` file and re-executes the selected `spawn` command to help reproduce a specific failure, optionally under GDB.

## Important APIs/Data Structures
The main data structure is the shell array `commands[]`, built from matching `spawn` lines that contain the requested pattern. `debug_args` injects `-wrapper gdb,--args` or `-wrapper gdb,--tui,--args` into the recreated invocation.

## Control Flow
After parsing optional debug mode and mandatory `pattern`/`file.log`, the script greps for matching `spawn` lines, strips DejaGnu prefixes, presents numbered choices when multiple commands match, and runs the chosen commands with any extra arguments forwarded to the compiler invocation.

## Dependencies
Requires Bash, `grep`, `sed`, `seq`, and a DejaGnu log containing `spawn` lines. For debug modes it also requires `gdb`.

## Integration Points
This is a post-failure debugging helper for GCC testsuite runs. It bridges raw DejaGnu logs back into a manually repeatable compiler command.

## Risks
It trusts and re-executes command lines embedded in logs, so quoting edge cases or unexpected log content can alter behavior. Pattern matching is regex-based and may capture more lines than intended.

## Test/Build Signals
No automated tests are present. Interactive listing of matching commands and immediate rerun behavior provide the only validation path.
