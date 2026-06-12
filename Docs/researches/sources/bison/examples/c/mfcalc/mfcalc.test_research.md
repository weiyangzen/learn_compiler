# Research: sources/bison/examples/c/mfcalc/mfcalc.test

## Purpose
This test script checks the observable semantics of the `mfcalc` example: arithmetic precedence, parenthesized grouping, variable assignment, built-in function calls, and syntax-error reporting. It is a concise regression test over the tutorial calculator's user-facing behavior.

## Important APIs/Data Structures
Its interfaces are the shared `run` helper from the generic examples harness, the per-case `input` file, and optional flags such as `-p` for parser traces and `-noerr` for stdout-only comparisons. Expected outputs are deliberately small and human-readable.

## Control Flow
The script runs four sequential scenarios: basic arithmetic, grouped arithmetic with a debug-trace variant, variable assignment followed by `sqrt`, and a malformed equality expression that must produce a syntax error. Each scenario rewrites `input` and delegates execution to `run`.

## Dependencies
It depends on the common `examples/test` harness and on a built `mfcalc` executable in the directory structure the harness expects. Exact stderr wording matters for the failing case.

## Integration Points
This file integrates with `mfcalc/local.mk`, which adds it to `dist_TESTS`, and with the generated `mfcalc` parser executable. It serves as the small acceptance layer over the tutorial example's semantics.

## Risks
The risk is mostly brittleness of exact output, especially for syntax diagnostics or debug traces. Because the script is short, coverage is intentionally selective and does not stress unusual scanner or numeric corner cases.

## Test/Build Signals
Signals are the required outputs `7`, `9`, `256`/`16`, and `err: syntax error`, plus a successful debug-trace run under `-p`. Any change in those transcripts indicates a semantic or diagnostic regression.
