# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-apply5.c

## Purpose
This file is a GCC `gcc.dg` testcase for `__builtin_apply*` calling-convention preservation across forwarded calls. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in foo, bar. DejaGnu directives further shape the scenario with dg-do: compile, dg-options: -O2 -Wmissing-noreturn -fgnu89-inline, dg-additional-options: -mno-mmx" { target { { i?86-*-* x86_64-*-*, dg-warning: 'noreturn' function does return.

## Important APIs/Data Structures
- Function definitions under test: foo, bar.
- Declared helper or external entry points: abort, foo, __builtin_apply_args.
- GCC-specific attributes exercised directly: noreturn.
- Compiler builtins referenced explicitly: __builtin_return, __builtin_apply, __builtin_apply_args.

## Control Flow
Control reaches the interesting behavior through foo, bar. Visible control constructs include 1 `if`, 2 `return` occurrences. Failure is signaled by `abort`/`__builtin_abort`, giving the testsuite an unambiguous runtime oracle. The interesting transfer of control is argument-frame capture and replay through `__builtin_apply*`, so call forwarding itself is the behavior under test.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: abort.
- GCC builtin dependencies: __builtin_return, __builtin_apply, __builtin_apply_args.
- Harness dependencies from directives: dg-do: compile, dg-options: -O2 -Wmissing-noreturn -fgnu89-inline, dg-additional-options: -mno-mmx" { target { { i?86-*-* x86_64-*-*, dg-warning: 'noreturn' function does return.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-apply5.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Attribute-driven behavior can drift when inlining, IPA, or target hook behavior changes, especially for `noipa` and layout-affecting annotations. Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. Diagnostic tests are sensitive to wording and phase changes: a correct compiler fix can still break the testcase if messages move or become more precise. `__builtin_apply*` exercises obscure calling-convention machinery that is historically target-fragile and easy to perturb with backend frame-layout changes.

## Test/Build Signals
Build/test signal summary: 23 source lines, 494 bytes, 4 directive categories, mode `compile`. Expected diagnostics are embedded inline, so the compile log is part of the oracle. Runtime assertion paths terminate with `abort`, which is the dominant failure signal for run tests.
