# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/packed-1.c

## Purpose
Validate packed layout and field access code generation so narrow alignment or bitfield packing optimizations do not change observable values.

## Important APIs/Data Structures
The test uses C aggregate layout directly rather than hiding it behind helper libraries, which is typical for code-generation regression cases. Key callable entry points are `f`, `main`, with helpers separated from `main` only when the testcase needs a reusable predicate or checker.

## Control Flow
`main` is the harness entry point and drives the entire check sequence. It delegates specific subchecks through helpers such as `f`. It contains 1 conditional guard that compare computed values against the expected model and jump to abort on the first mismatch. Failure is signaled immediately with `abort` or `__builtin_abort`, while success is normal fallthrough, `return 0`, or `exit (0)`.

## Dependencies
The testcase is mostly freestanding and often forward-declares `abort`/`exit` itself instead of depending on broad libc headers. Non-portable dependencies are intentional: the file leans on GCC attributes to pin down GCC-specific code-generation behavior. There is no project-internal API dependency; this file is consumed directly by the GCC testsuite harness as an executable regression case.

## Integration Points
The source lives under `gcc.c-torture/execute`, so DejaGnu treats it as an end-to-end compile-and-run testcase rather than a unit within the GCC compiler proper. Its contract with the harness is simple: compile successfully under multiple optimization settings, run successfully on supported targets, and terminate without hitting an abort path. The generated report path mirrors the source path exactly, which lets higher-level research tooling reconcile this file one-to-one with `sources/gcc/gcc/testsuite/gcc.c-torture/execute/packed-1.c`.

## Risks
Packed or misaligned accesses can brush against target ABI details, making this file sensitive to backend alignment assumptions and undefined-behavior boundaries. The oracle is binary and local; it catches the historically reported miscompile well, but it may not diagnose nearby wrong-code variants beyond the encoded assertions.

## Test/Build Signals
No explicit DejaGnu directive appears in the body, so the default `gcc.c-torture/execute` harness behavior supplies the compile-and-run coverage. A standalone `main` is present, confirming this is meant to produce an executable rather than only compile-time diagnostics. The pass/fail signal is runtime assertion based: the file aborts on divergence and otherwise returns normally.
