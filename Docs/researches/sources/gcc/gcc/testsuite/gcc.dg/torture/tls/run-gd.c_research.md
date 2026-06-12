# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/tls/run-gd.c

## Purpose
This file is a GCC testsuite thread-local storage regression for `run-gd.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It focuses on thread-local storage model selection, per-thread object identity, initialization, and reload behavior across compile and runtime boundaries. The visible entrypoints or helper routines are abort, get_gd, get_gdp, main. Scenario-shaping compiler options include tls.

## Important APIs/data structures
- Functions declared or defined in the file: abort, get_gd, get_gdp, main.
- `extern` contracts relied on from the harness or libc: abort.
- Thread-local objects under test: int.
- GCC attributes that materially shape the testcase: tls_model("global-dynamic".

## Control flow
Execution pressure flows through abort, get_gd, get_gdp, main. Visible statement structure includes 2 `if`, 3 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
Attribute parsing and propagation matter via tls_model("global-dynamic". The file expects companion definitions from the harness, runtime, or libc for abort. Target capability gating requires tls_runtime. Compiler configuration dependencies are selected with tls. The TLS subtree depends on GCC's TLS lowering plus linker/runtime support for the requested TLS model.

## Integration points
`dg-do` contributes run. `dg-add-options` contributes tls. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/tls/run-gd.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. TLS cases are sensitive to linker/runtime support, model lowering choices, and target-specific relocation details.

## Test/build signals
Build/test signal summary: 32 source lines, 427 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 1 `dg-require-effective-target` marker(s), attribute coverage, TLS runtime or lowering coverage.
