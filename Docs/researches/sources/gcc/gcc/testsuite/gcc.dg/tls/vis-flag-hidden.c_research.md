# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/vis-flag-hidden.c

## Purpose
This file is a GCC testsuite case for `vis-flag-hidden.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as tls_model should be local-dynamic due to -fvisibility=hidden. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on reference. Compilation is shaped by options such as -O2 -fPIC -fdump-ipa-whole-program -fvisibility=hidden.

## Important APIs/data structures
- Functions declared or defined in the file: reference.
- File-scope objects or declaration anchors: x.

## Control flow
Control enters through reference when the testcase needs executable code. Statement-level control flow is intentionally shallow. Post-compile control is completed by scan directives such as Varpool flags: tls-local-dynamic.

## Dependencies
Compiler pipeline dependencies are selected with options such as -O2 -fPIC -fdump-ipa-whole-program -fvisibility=hidden. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fPIC -fdump-ipa-whole-program -fvisibility=hidden. `dg-require-effective-target` appears 2 time(s) to gate targets or verify the final artifact. `dg-final` appears 1 time(s) to gate targets or verify the final artifact. Dump streams or named pass outputs checked by the harness include whole-program. Assembler or dump integration is expressed through scan patterns such as Varpool flags: tls-local-dynamic. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/vis-flag-hidden.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 12 source lines, 385 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-require-effective-target` marker(s), 1 `dg-final` marker(s), artifact scan coverage, thread-local storage semantics.
