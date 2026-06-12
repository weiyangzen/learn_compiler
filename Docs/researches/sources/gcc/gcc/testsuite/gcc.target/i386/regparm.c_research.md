# Research: sources/gcc/gcc/testsuite/gcc.target/i386/regparm.c

## Purpose
This file is a GCC `gcc.target/i386` `regparm` calling-convention diagnostic test. It is consumed in `compile` mode, so success is driven by compiler diagnostics and/or emitted assembly. The main observable is the expected compiler diagnostic(s): `error: conflicting`; `message: note: previous`. The reproducer is intentionally small and concentrates the regression trigger inside `f`.

## Important APIs/Data Structures
- Primary defined functions: `f`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: attributes `regparm(3`, `regparm(2`.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior.

## Dependencies
- Headers: none explicitly included; the test relies on builtins, scalar C syntax, and DejaGnu directives.
- Harness/compiler dependencies: target options `-W -Wall`; effective-target gates `ia32`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Integration with GCC diagnostics is part of the contract; exact messages/warnings are used as the pass criterion for invalid combinations.

## Risks
- The test is sensitive to wording churn in diagnostics; changing message text without adjusting the directive will fail the test even if semantics stay correct.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: `-W -Wall`
- Effective-target requirements: `ia32`
- Expected diagnostics: `error: conflicting`; `message: note: previous`
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: no extra runtime oracle beyond successful compile/assemble or plain process exit.
