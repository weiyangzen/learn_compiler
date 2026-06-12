# Research: sources/gcc/gcc/testsuite/gcc.dg/invalid-call-1.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `invalid-call-1.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. The source-level intent is summarized by: PR rtl-optimization/29841, Testcase by Khem Raj <raj.khem@gmail.com>. It focuses on front-end diagnostics for calls made through incompatible function pointer types. The visible code surface centers on bar, mar, foo. Scenario shaping options include -O2, -O2 -march=i586" { target { { i?86-*-* x86_64-*-*.

## Important APIs/data structures
- Functions declared or defined in the testcase: bar, mar, foo.
- `extern` contracts depended on by the testcase: bar, mar.
- File-scope objects or declaration anchors: cptr.

## Control flow
Execution and optimization pressure flow through bar, mar, foo. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase assumes definitions from the harness or companion objects for bar, mar. Compiler-pass dependencies are explicitly selected by options such as -O2, -O2 -march=i586" { target { { i?86-*-* x86_64-*-*. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2, -O2 -march=i586" { target { { i?86-*-* x86_64-*-*. `dg-warning` contributes function called through a non-compatible type" "non-compatible type. The path `sources/gcc/gcc/testsuite/gcc.dg/invalid-call-1.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
The contract depends on exact diagnostics or optimization remarks, so wording and site changes can break the testcase without changing user-visible semantics. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 17 source lines, 532 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 1 `dg-warning` marker(s).
