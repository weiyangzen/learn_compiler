# Research: sources/flex/tests/test-yydecl-gen.sh

## Purpose
This generator script emits a backend-specific shell test for Flex's `%yydecl` option. Rather than running the test directly, it writes a small executable script that feeds a temporary lexer spec to Flex and checks whether the generated output contains the requested declaration.

## Important APIs/Data Structures
The script takes two positional parameters, `backend` and `FLEX`, and emits a shell program using `getopts`, `trap`, `tee`, and `grep`. The generated test hardcodes a temporary spec containing `%option yydecl="int foobar(void)" emit="<backend>"`.

## Control Flow
At generation time, the script interpolates the backend and Flex path into a heredoc. At runtime, the generated script optionally enables debug teeing, writes a temporary scanner spec, runs `"$FLEX" -t` against it, greps for `int foobar(void)`, and exits with a success or failure banner.

## Dependencies
It depends on a POSIX shell, `grep`, `tee`, temporary-file support under `/tmp`, and a Flex binary that supports `%yydecl` and backend selection through `emit=...`.

## Integration Points
`ruleset.sh` invokes this script to create one `test-yydecl-<backend>.sh` executable per backend and adds those artifacts to the generated test list. It therefore sits between test generation and runtime execution.

## Risks
The script validates emitted text with a substring match, so it confirms declaration presence but not full placement or semantic correctness. It also assumes `/tmp` and the exact output spelling from Flex's code generator.

## Test/Build Signals
Successful generated tests print `%yydecl test on <backend> SUCCEEDED` and exit zero. Failures indicate missing backend support, changed output formatting, or Flex execution errors.
