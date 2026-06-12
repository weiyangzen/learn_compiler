# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/sibcall-1.c

## Purpose
This file is a GCC testsuite stack-alignment runtime regression for `sibcall-1.c`. It is driven by DejaGnu as a `run` testcase with the compiler contract encoded in inline `dg-*` directives. It stresses whether calling conventions, dynamic stack allocation, varargs handling, or non-local control transfers preserve the target stack alignment guarantees. The visible entrypoints or helper routines are ok, exit, gen_x86_64_shrd, gen_x86_shrd_1, ix86_split_ashr, main.

## Important APIs/data structures
- Functions declared or defined in the file: ok, exit, gen_x86_64_shrd, gen_x86_shrd_1, ix86_split_ashr, main.
- `extern` contracts relied on from the harness or libc: ok, exit, gen_x86_shrd_1, ix86_split_ashr.
- File-scope objects or declaration anchors: one.

## Control flow
Execution pressure flows through ok, exit, gen_x86_64_shrd, gen_x86_shrd_1, ix86_split_ashr, main. Visible statement structure includes 2 `return`. `main` acts as the harness-visible sink that sets up inputs, calls the reduced reproducer, and checks the observed result.

## Dependencies
The file expects companion definitions from the harness, runtime, or libc for ok, exit, gen_x86_shrd_1, ix86_split_ashr. The stack-alignment subtree also depends on target ABI behavior matching the assumptions encoded by alignment checks and calling convention attributes.

## Integration points
`dg-do` contributes run. The path `sources/gcc/gcc/testsuite/gcc.dg/torture/stackalign/sibcall-1.c` participates through the standard `gcc.dg/torture` harness, which compiles or runs the file according to its directives.

## Risks
Stack-alignment cases are especially vulnerable to ABI-specific behavior, calling convention differences, and backend frame-layout changes.

## Test/build signals
Build/test signal summary: 35 source lines, 491 bytes, 1 `dg-do` marker(s), ABI stack-alignment coverage.
