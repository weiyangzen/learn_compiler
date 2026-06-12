# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/harness.h

## Purpose
- Provides the common runtime harness used by many VMX semantic tests in this directory.
- It standardizes how a test exposes its body (`test()`), reports failures (`check()`), and terminates the process (`main()`).

## Important APIs and Data Structures
- Global `failed` counts failing predicates.
- `check(int result, const char *name)` prints `fail <name>` and increments `failed` on false inputs, and `main()` calls the file-local `test()` then aborts if any failure was recorded.

## Control Flow
- A source that includes this header is expected to define `static void test(void)`.
- During execution the generated `main()` runs `test()`, inspects the accumulated failure count, and returns `0` only if every check passed.

## Dependencies
- It depends on `<stdlib.h>`, `<stdio.h>`, and `<altivec.h>` because many included tests use vector types and may abort on failure.
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.
- Uses `<stdlib.h>` for `abort()` or other runtime support.
- Uses `<stdio.h>` for diagnostic output.

## Integration Points
- The header integrates test bodies with the GCC testsuite by giving them a uniform, low-overhead entry point and failure protocol.
- Many files in this VMX subset rely on it instead of each defining their own `main()` or result formatting.

## Risks
- Because `failed` is a single static accumulator, tests that need richer diagnostics must encode them into the `name` strings passed to `check()`.
- The harness assumes exactly one `test()` definition per translation unit that includes it.

## Test and Build Signals
- The standard pass signal is silent completion; any `check()` failure prints a labeled line and ends with `abort()` in `main()`.
