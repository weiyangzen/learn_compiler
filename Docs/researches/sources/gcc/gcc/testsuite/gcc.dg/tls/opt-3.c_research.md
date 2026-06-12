# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/opt-3.c

## Purpose
This file is a GCC testsuite case for `opt-3.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on bar, foo. Compilation is shaped by options such as -O2 -fpic, -O2 -fpic -mregparm=3" { target { { i?86-*-* x86_64-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: bar, foo.
- `extern` contracts relied on by the testcase: k, bar.
- File-scope objects or declaration anchors: k.

## Control flow
Control enters through bar, foo when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase expects external definitions or ABI contracts for k, bar. Compiler pipeline dependencies are selected with options such as -O2 -fpic, -O2 -fpic -mregparm=3" { target { { i?86-*-* x86_64-*-*. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fpic, -O2 -fpic -mregparm=3" { target { { i?86-*-* x86_64-*-*. `dg-require-effective-target` appears 2 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/opt-3.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 12 source lines, 340 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), thread-local storage semantics.
