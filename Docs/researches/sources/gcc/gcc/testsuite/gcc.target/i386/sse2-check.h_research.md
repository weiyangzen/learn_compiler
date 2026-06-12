# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-check.h

## Purpose
This header is the shared runtime harness for SSE2 execution tests in this directory. It gates execution on CPUID support, calls the per-test `sse_test`/`sse2_test` entry point, and pulls in union-based check helpers from `m128-check.h`.

## Important APIs/Data Structures
- Headers: `stdlib.h`, `cpuid.h`, `m128-check.h`, `sse-os-support.h`.
- Local entry points/helpers: `__attribute__`, `main`.

## Control Flow
- `main` queries CPUID leaf 1, checks the relevant feature bit, calls `sse_os_support()`, and dispatches to `do_test()` only when the host can execute the instructions.

## Dependencies
- Dependencies are expressed mostly through the intrinsic headers and DejaGnu directives embedded in the file.

## Integration Points
- Included by many `dg-do run` SSE/SSE2 tests that define `sse_test` or `sse2_test` locally and rely on this harness for CPUID gating and process startup.

## Risks
- Because this is shared support code, a small local change can fan out across many unrelated runtime tests in the same directory.

## Test/Build Signals
