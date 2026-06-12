# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/packed-2.c

## Purpose
Validate packed layout and field access code generation so narrow alignment or bitfield packing optimizations do not change observable values.

## Important APIs/Data Structures
Named or anonymous aggregate types appear in the test, including struct s. Key callable entry points are `main`, with helpers separated from `main` only when the testcase needs a reusable predicate or checker.

## Control Flow
`main` is the harness entry point and drives the entire check sequence.

## Dependencies
The testcase is mostly freestanding and often forward-declares `abort`/`exit` itself instead of depending on broad libc headers. Non-portable dependencies are intentional: the file leans on GCC attributes to pin down GCC-specific code-generation behavior. There is no project-internal API dependency; this file is consumed directly by the GCC testsuite harness as an executable regression case.

## Integration Points
The source lives under `gcc.c-torture/execute`, so DejaGnu treats it as an end-to-end compile-and-run testcase rather than a unit within the GCC compiler proper. Its contract with the harness is simple: compile successfully under multiple optimization settings, run successfully on supported targets, and terminate without hitting an abort path. The generated report path mirrors the source path exactly, which lets higher-level research tooling reconcile this file one-to-one with `sources/gcc/gcc/testsuite/gcc.c-torture/execute/packed-2.c`.

## Risks
Packed or misaligned accesses can brush against target ABI details, making this file sensitive to backend alignment assumptions and undefined-behavior boundaries.

## Test/Build Signals
No explicit DejaGnu directive appears in the body, so the default `gcc.c-torture/execute` harness behavior supplies the compile-and-run coverage. A standalone `main` is present, confirming this is meant to produce an executable rather than only compile-time diagnostics.
