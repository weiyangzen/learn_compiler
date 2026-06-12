# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/init-1.c

## Purpose
This file is a GCC testsuite case for `init-1.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. Top-level source comments describe the intent as Invalid initializations.. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects.

## Important APIs/data structures
- `extern` contracts relied on by the testcase: i.
- File-scope objects or declaration anchors: i.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Statement-level control flow is intentionally shallow.

## Dependencies
The testcase expects external definitions or ABI contracts for i. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-error` contributes initializer element is not constant. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/init-1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 5 source lines, 168 bytes, 1 `dg-require-effective-target` marker(s), 1 `dg-error` marker(s), thread-local storage semantics.
