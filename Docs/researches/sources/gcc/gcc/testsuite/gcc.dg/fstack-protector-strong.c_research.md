# Research: sources/gcc/gcc/testsuite/gcc.dg/fstack-protector-strong.c

## Purpose
This file is a GCC testsuite input focused on `-fstack-protector-strong` function selection and emitted canary checks. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `Test that stack protection is done on chosen functions.`. The main executable surface is concentrated in foo1, foo2, foo3, foo4, foo5, foo6, and 6 more rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile { target i?86-*-* x86_64-*-* rs6000-*-* s390x-*-*, dg-options: "-O2 -fstack-protector-strong", dg-require-effective-target: nonpic, dg-final: { scan-assembler-times "stack_chk_fail" 12, dg-warning: "writing 105 bytes into a region of size 100".

## Important APIs/Data Structures
- Function definitions under test: foo1, foo2, foo3, foo4, foo5, foo6, and 6 more.
- Declared entry points or external hooks: goo, hoo, memcpy, global2, global3.
- Aggregate or enum types that carry layout or type-checking expectations: ArrayStruct, AA, BB, B.
- File-scope state involved in the oracle: g0.
- Builtins referenced explicitly: __builtin_alloca.

## Control Flow
Control enters the interesting path through foo1, foo2, foo3, foo4, foo5, foo6, and 6 more. The visible control constructs are 3 `for`, 11 `return`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: memcpy.
- GCC builtin dependencies: __builtin_alloca.
- Harness-side dependencies encoded in directives: dg-do: compile { target i?86-*-* x86_64-*-* rs6000-*-* s390x-*-*, dg-options: "-O2 -fstack-protector-strong", dg-require-effective-target: nonpic, dg-final: { scan-assembler-times "stack_chk_fail" 12, dg-warning: "writing 105 bytes into a region of size 100".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. `dg-final` directives tie the file into dump-file or assembler scanning, which means the expected compiler output shape matters in addition to compilation success. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/fstack-protector-strong.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Inline diagnostic matching is brittle: wording, caret locations, or the compiler phase that emits a message can change without altering the underlying semantic behavior. Builtin-based tests are tightly coupled to GCC internals, so parser, folder, or expander changes can break the oracle even if ordinary user code still works.

## Test/Build Signals
Primary build/test signals: 159 source lines, 2501 bytes, mode `compile`, and 5 captured directive categories. Post-build scan directives mean the final assembler or dump output is part of the oracle. Expected diagnostics embedded in comments make the compiler log a first-class success criterion. Assembly or RTL scanning shows that emitted code shape, not just semantic acceptance, is being regression-tested. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/fstack-protector-strong.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
