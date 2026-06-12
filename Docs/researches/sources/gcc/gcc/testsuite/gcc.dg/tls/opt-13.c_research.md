# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/opt-13.c

## Purpose
This file is a GCC testsuite case for `opt-13.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on main. Compilation is shaped by options such as -O2.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- Builtin or TM-specific entry points referenced directly: __builtin_strcpy.

## Control flow
Control enters through main when the testcase needs executable code. Visible statement structure includes 1 `return`.

## Dependencies
Builtin semantics are required for __builtin_strcpy. Compiler pipeline dependencies are selected with options such as -O2. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/opt-13.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 16 source lines, 207 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), builtin or TM coverage, thread-local storage semantics.
