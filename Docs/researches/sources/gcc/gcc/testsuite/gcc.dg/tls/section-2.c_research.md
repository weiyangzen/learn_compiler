# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/section-2.c

## Purpose
This file is a GCC testsuite case for `section-2.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile { target *-*-vxworks` testcase. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects.

## Important APIs/data structures
- Macro definitions that shape generated variants or assertions: A.
- GCC attributes under test: section(X.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Statement-level control flow is intentionally shallow.

## Dependencies
Preprocessor dependencies are encoded through local macros such as A. Attribute parsing and propagation matter through section(X. The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-do` contributes compile { target *-*-vxworks. `dg-error` contributes cannot be overridden. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/section-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 8 source lines, 293 bytes, 1 `dg-do` marker(s), 1 `dg-require-effective-target` marker(s), 1 `dg-error` marker(s), macro fixture coverage, attribute coverage, thread-local storage semantics.
