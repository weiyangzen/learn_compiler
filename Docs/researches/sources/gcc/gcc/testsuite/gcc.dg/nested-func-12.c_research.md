# Research: sources/gcc/gcc/testsuite/gcc.dg/nested-func-12.c

## Purpose
This file is a GCC testsuite testcase for nested-function semantics. It validates that compiled code executes with the expected semantics on the selected target configuration. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `fn`, `fn2`, `__builtin_abort`, `foo`. Named aggregate/type declarations: `struct S`. Builtin interfaces under test include `__builtin_abort`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. Execution flow uses `if` guards to drive the runtime assertion path, typically ending in `abort` or a value check when GCC miscompiles the testcase. Nested scopes are part of the control-flow contract, so the testcase is also checking how GCC threads outer lexical state into inner function bodies and scope exits.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-Ofast --param ipa-cp-eval-threshold=0 -fno-guess-branch-probability -fno-inline-small-functions"). The testcase also depends on GCC builtin expansion rather than only library calls, which makes it sensitive to front-end folding and middle-end canonicalization. Because this is a `dg-do run` style test, it depends on the execution environment matching the target assumptions encoded in the directives.

## Integration Points
The runtime integration point is the process exit path: miscompilation converts directly into `abort`, which is the only observable API the harness needs.

## Risks
Runtime tests can be target-sensitive because alignment, FP model, ABI width, or profiling support may differ across ports, even when the core bug is fixed.

## Test/Build Signals
Primary harness mode: `run`. Compiler flag signal: `"-Ofast --param ipa-cp-eval-threshold=0 -fno-guess-branch-probability -fno-inline-small-functions"`. Runtime pass/fail signal is whether execution reaches the end without calling `abort`.
