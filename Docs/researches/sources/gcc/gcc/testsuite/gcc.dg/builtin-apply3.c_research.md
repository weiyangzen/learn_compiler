# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-apply3.c

## Purpose
This file is a GCC `gcc.dg` testcase for `__builtin_apply*` calling-convention preservation across forwarded calls. Its primary harness contract is `run`, so the file is meant to validate compiler behavior through runtime execution rather than through reusable application logic. The executable surface is concentrated in foo, bar, main. The motivating note in the file is `PR middle-end/12210`. DejaGnu directives further shape the scenario with dg-do: run, dg-require-effective-target: untyped_assembly, dg-xfail-run-if: can cause stack underflow" { amdgcn-*-*.

## Important APIs/Data Structures
- Function definitions under test: foo, bar, main.
- Declared helper or external entry points: abort, foo, __builtin_apply, bar.
- Preprocessor helpers shaping the testcase: INTEGER_ARG.
- Compiler builtins referenced explicitly: __builtin_apply, __builtin_apply_args.

## Control Flow
Control reaches the interesting behavior through foo, bar, main. Visible control constructs include 2 `if` occurrences, 1 `return`. Failure is signaled by `abort`/`__builtin_abort`, giving the testsuite an unambiguous runtime oracle. The interesting transfer of control is argument-frame capture and replay through `__builtin_apply*`, so call forwarding itself is the behavior under test.

## Dependencies
- Header dependencies: none; the source relies on builtin syntax, implicit declarations in the testsuite style, or locally declared helpers.
- Library-facing calls visible in the source: abort.
- GCC builtin dependencies: __builtin_apply, __builtin_apply_args.
- Harness dependencies from directives: dg-do: run, dg-require-effective-target: untyped_assembly, dg-xfail-run-if: can cause stack underflow" { amdgcn-*-*.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `run` acting as the primary execution mode. A local `main` function makes the testcase self-driving, so code generation, runtime semantics, and the pass/fail oracle are all packaged in one translation unit. Target-gating directives make backend capability, ABI traits, or assembler support explicit prerequisites for meaningful results. The source path `sources/gcc/gcc/testsuite/gcc.dg/builtin-apply3.c` is itself a stable testsuite identity used by GCC regression infrastructure and by bug references embedded in comments.

## Risks
Direct builtin usage couples the testcase to front-end folding rules and backend expansion paths, so regressions may appear even when ordinary C code is unaffected. `__builtin_apply*` exercises obscure calling-convention machinery that is historically target-fragile and easy to perturb with backend frame-layout changes.

## Test/Build Signals
Build/test signal summary: 33 source lines, 612 bytes, 3 directive categories, mode `run`. A local driver confirms the testcase is self-checking rather than link-only. Runtime assertion paths terminate with `abort`, which is the dominant failure signal for run tests.
