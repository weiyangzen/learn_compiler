# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-apply1.c

## Purpose
This file is a GCC `gcc.dg` testcase for `__builtin_apply*` calling-convention preservation across forwarded calls. Its primary harness contract is `compile`, so the file is meant to validate compiler behavior through successful translation or expected diagnostics rather than through reusable application logic. The executable surface is concentrated in objc_msg_sendv. The motivating note in the file is `PR 11184`. DejaGnu directives further shape the scenario with dg-require-effective-target: untyped_assembly.

## Important APIs/Data Structures
- Function definitions under test: objc_msg_sendv.
- Declared helper or external entry points: __builtin_apply.
- Compiler builtins referenced explicitly: __builtin_apply.

## Control Flow
Control reaches the interesting behavior through objc_msg_sendv. Visible control constructs include 1 `return`. For compile-only or diagnostic cases, control-flow structure is secondary to whether the front end or optimizer accepts and lowers the construct correctly. The interesting transfer of control is argument-frame capture and replay through `__builtin_apply*`, so call forwarding itself is the behavior under test.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: none beyond the implicit startup/runtime environment expected by the DejaGnu harness.
- GCC builtin dependencies: __builtin_apply.
- Harness dependencies from directives: dg-require-effective-target: untyped_assembly.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` acting as the primary execution mode. Target-gating directives make backend capability, ABI traits, or assembler support explicit prerequisites for meaningful results. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-apply1.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. `__builtin_apply*` exercises obscure calling-convention machinery that is historically target-fragile and easy to perturb with backend frame-layout changes.

## Test/Build Signals
Build/test signal summary: 10 source lines, 228 bytes, 1 directive categories, mode `compile`.
