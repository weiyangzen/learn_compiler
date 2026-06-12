# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/diag-2.c

## Purpose
This file is a GCC testsuite case for `diag-2.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. Top-level source comments describe the intent as Invalid __thread specifiers.. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on foo, f1, f2, f3, f4, bar.

## Important APIs/data structures
- Functions declared or defined in the file: foo, f1, f2, f3, f4, bar.
- `extern` contracts relied on by the testcase: g1, l3, f2.
- Typedef aliases that pin ABI, builtin typing, or parser behavior: g4.

## Control flow
Control enters through foo, f1, f2, f3, f4, bar when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase expects external definitions or ABI contracts for g1, l3, f2. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-error` contributes '__thread' before 'extern', '__thread' before 'static', duplicate, '__thread' used with 'typedef', implicitly auto and declared '__thread', and 5 more. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/diag-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 22 source lines, 1105 bytes, 1 `dg-require-effective-target` marker(s), 13 `dg-error` marker(s), thread-local storage semantics.
