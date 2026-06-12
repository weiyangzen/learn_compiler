# Research: sources/gcc/gcc/testsuite/gcc.dg/tls/diag-6.c

## Purpose
This file is a GCC testsuite case for `diag-6.c` focused on thread-local storage semantics. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. Top-level source comments describe the intent as Invalid tls_model attributes. PR 35435.. It probes parsing, relocation model selection, visibility handling, initialization rules, and optimizer interactions for `__thread` objects. The visible callable surface centers on __attribute__, f.

## Important APIs/data structures
- Functions declared or defined in the file: __attribute__, f.
- GCC attributes under test: tls_model("initial-exec", tls_model(1, tls_model("unknown".

## Control flow
Control enters through __attribute__, f when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute parsing and propagation matter through tls_model("initial-exec", tls_model(1, tls_model("unknown". The file depends on target TLS support, relocation models, and assembler/linker cooperation when the harness enables those paths.

## Integration points
`dg-warning` contributes attribute ignored. `dg-error` contributes .tls_model. argument not a string, .tls_model. argument must be one of. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/tls/diag-6.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TLS cases are especially sensitive to target ABI, code model, and visibility-specific relocation decisions.

## Test/build signals
Build/test signal summary: 8 source lines, 592 bytes, 1 `dg-require-effective-target` marker(s), 3 `dg-warning` marker(s), 2 `dg-error` marker(s), attribute coverage, thread-local storage semantics.
