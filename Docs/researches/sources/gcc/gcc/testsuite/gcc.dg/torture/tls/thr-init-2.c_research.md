# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/tls/thr-init-2.c

## Purpose
This file is a GCC testsuite thread-local storage regression for `thr-init-2.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It focuses on thread-local storage model selection, per-thread object identity, initialization, and reload behavior across compile and runtime boundaries. The visible entrypoints or helper routines are printf, abort, test_code, main. Scenario-shaping compiler options include tls.

## Important APIs/data structures
- Functions declared or defined in the file: printf, abort, test_code, main.
- `extern` contracts relied on from the harness or libc: printf, abort.
- File-scope objects or declaration anchors: fstat.
- Thread-local objects under test: int.

## Control flow
Execution pressure flows through printf, abort, test_code, main. Visible statement structure includes 1 `if`, 2 `return`. Failure paths generally terminate through `abort`, so any wrong-code manifestation becomes an immediate runtime crash in `dg-do run` mode. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
The file expects companion definitions from the harness, runtime, or libc for printf, abort. Target capability gating requires tls_runtime. Compiler configuration dependencies are selected with tls. The TLS subtree depends on GCC's TLS lowering plus linker/runtime support for the requested TLS model.

## Integration points
`dg-do` contributes run. `dg-add-options` contributes tls. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/tls/thr-init-2.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Target gating indicates architecture, runtime, or ABI sensitivity. TLS cases are sensitive to linker/runtime support, model lowering choices, and target-specific relocation details.

## Test/build signals
Build/test signal summary: 29 source lines, 475 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 1 `dg-require-effective-target` marker(s), TLS runtime or lowering coverage.
