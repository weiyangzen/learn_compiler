# Research: sources/bison/examples/c/rpcalc/rpcalc.test

## Purpose
This shell script validates the user-visible behavior of the postfix `rpcalc` example. It checks basic postfix arithmetic, floating-point handling, long multiplication chains, unary negation, and exponentiation.

## Important APIs/Data Structures
Its main interface is the shared `run` helper from the examples harness. Each case writes an `input` file containing one postfix expression and calls `run` with the expected exit code and final numeric output.

## Control Flow
The script executes six sequential scenarios: simple precedence-by-order multiplication, floating-point arithmetic, grouped postfix sequencing, a long factorial-style chain of multiplications, a case using the `n` operator, and exponentiation with `^`. Each scenario is independent and relies on the harness for comparison and reporting.

## Dependencies
It depends on `examples/test` and a built `rpcalc` executable in the expected examples tree. The grammar's output formatting must remain stable enough for exact text comparison.

## Integration Points
This file integrates with `rpcalc/local.mk`, which registers it as a distributed test, and with the generated `rpcalc` binary. It is the acceptance layer for the tutorial postfix calculator example.

## Risks
Because outputs are compared as exact strings, formatting changes in floating-point printing or operator behavior can break the script. Coverage is intentionally focused on representative expressions rather than malformed-input edge cases.

## Test/Build Signals
Signals include the expected outputs `7`, `8.36`, `9`, `362880`, `13`, and `81`. Any failure changes either evaluation semantics or output formatting in a visible way.
