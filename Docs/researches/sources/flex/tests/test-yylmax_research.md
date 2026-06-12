# Research: sources/flex/tests/test-yylmax

## Purpose
This shell test checks that Flex honors `%option yylmax=<n>` by defining `YYLMAX` to the requested value in generated C-family output. It is a lightweight regression check on option propagation into emitted code.

## Important APIs/Data Structures
The script uses `trap`, a temporary file in `/tmp`, and a pipeline that runs `../src/flex -t` and `grep`s for `#define YYLMAX 333`. The embedded lexer spec is minimal and contains only the `%option yylmax=333` declaration.

## Control Flow
The script writes the temporary lexer spec, invokes Flex in stdout mode, searches generated output for the expected macro definition, and reports failure to stderr if the grep does not match.

## Dependencies
It depends on a shell, `grep`, the relative Flex binary at `../src/flex`, and a backend that emits C preprocessor output containing `YYLMAX`. The comment explicitly scopes it to cpp-based back ends.

## Integration Points
It integrates as a standalone executable test in the Flex suite rather than as a scanner source. The result is a direct check on generated code text.

## Risks
The test is brittle to formatting changes around `YYLMAX` even if semantics stay intact. It also assumes the relative location of the `flex` binary, so build-directory layout matters.

## Test/Build Signals
Passing behavior is silent zero-exit completion. Failure emits `%yylmax test failed.` and returns nonzero.
