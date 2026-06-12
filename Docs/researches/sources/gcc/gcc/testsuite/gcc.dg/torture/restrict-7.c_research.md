# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/restrict-7.c

## Purpose
This file is a GCC testsuite restrict-aliasing regression for `restrict-7.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It focuses on whether `restrict`-based alias assumptions let the optimizer transform memory traffic without changing the program result. The visible entrypoints or helper routines are abort, main.

## Important APIs/data structures
- Functions declared or defined in the file: abort, main.
- `extern` contracts relied on from the harness or libc: abort.
- GCC attributes that materially shape the testcase: always_inline, noinline.

## Control flow
Execution pressure flows through abort, main. Visible statement structure includes 1 `if`, 1 `for`, 1 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Attribute parsing and propagation matter via always_inline, noinline. The file expects companion definitions from the harness, runtime, or libc for abort. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg/torture` harness plus the passes exercised by the source pattern.

## Integration points
`dg-do` contributes run. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/restrict-7.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is regression drift in the exact historical corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 27 source lines, 470 bytes, 1 `dg-do` marker(s), attribute coverage.
