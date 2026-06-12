# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/opt-11.c

## Purpose
This file is a GCC testsuite case for `opt-11.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on abort, memset, __attribute__, main.

## Important APIs/data structures
- Functions declared or defined in the file: abort, memset, __attribute__, main.
- `extern` contracts relied on by the testcase: abort, memset.
- Struct types exposed to parsing or optimization: A.
- Typedef aliases that pin ABI, builtin typing, or parser behavior: size_t.
- File-scope objects or declaration anchors: size_t, a.
- GCC attributes under test: noinline.

## Control flow
Control enters through abort, memset, __attribute__, main when the testcase needs executable code. Visible statement structure includes 1 `if`, 2 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
Attribute parsing and propagation matter through noinline. The testcase expects external definitions or ABI contracts for abort, memset. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes run. `dg-add-options` contributes tls. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/opt-11.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 36 source lines, 520 bytes, 1 `dg-do` marker(s), 1 `dg-add-options` marker(s), 1 `dg-require-effective-target` marker(s), attribute coverage, thread-local storage semantics.
