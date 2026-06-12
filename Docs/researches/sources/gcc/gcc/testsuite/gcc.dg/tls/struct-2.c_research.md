# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/struct-2.c

## Purpose
This file is a GCC testsuite case for `struct-2.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `assemble` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on read_r.

## Important APIs/data structures
- Functions declared or defined in the file: read_r.
- Struct types exposed to parsing or optimization: pixel, line.
- File-scope objects or declaration anchors: L.

## Control flow
Control enters through read_r when the testcase needs executable code. Visible statement structure includes 1 `return`.

## Dependencies
The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes assemble. `dg-add-options` contributes tls. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/struct-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 21 source lines, 313 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 1 `dg-require-effective-target` marker(s), thread-local storage semantics.
