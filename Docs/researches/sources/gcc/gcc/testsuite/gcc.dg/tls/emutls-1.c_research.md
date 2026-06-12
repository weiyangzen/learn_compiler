# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/emutls-1.c

## Purpose
This file is a GCC testsuite case for `emutls-1.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `run { target *-wrs-vxworks` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on main.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- `extern` contracts relied on by the testcase: __tls__i, __tls__j.
- File-scope objects or declaration anchors: i, j, __tls__i, __tls__j.

## Control flow
Control enters through main when the testcase needs executable code. Visible statement structure includes 1 `if`, 1 `return`. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
The testcase expects external definitions or ABI contracts for __tls__i, __tls__j. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes run { target *-wrs-vxworks. `dg-add-options` contributes tls. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/emutls-1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 22 source lines, 409 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 1 `dg-require-effective-target` marker(s), thread-local storage semantics.
