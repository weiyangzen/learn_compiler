# Research: sources/gcc/gcc/testsuite/gcc.dg/funcorder.c

## Purpose
This file is a GCC testsuite input focused on function emission ordering and section/layout stability. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `In unit-at-time the functions should be assembled in order e q t main, so we realize that they are pure.`. The main executable surface is concentrated in main, t, e, q rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: compile, dg-options: "-O2 -funit-at-a-time", dg-final: { scan-assembler-not "link_error".

## Important APIs/Data Structures
- Function definitions under test: main, t, e, q.
- Declared entry points or external hooks: link_error, e, q, t.
- File-scope state involved in the oracle: mem.
- GCC-specific attributes exercised directly: noinline.

## Control Flow
Control enters the interesting path through main, t, e, q. The visible control constructs are 3 `if`, 4 `return`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- Harness-side dependencies encoded in directives: dg-do: compile, dg-options: "-O2 -funit-at-a-time", dg-final: { scan-assembler-not "link_error".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. A local `main` makes the testcase self-driving, so code generation and the test oracle live in the same translation unit. `dg-final` directives tie the file into dump-file or assembler scanning, which means the expected compiler output shape matters in addition to compilation success. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/funcorder.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 39 source lines, 664 bytes, mode `compile`, and 3 captured directive categories. Post-build scan directives mean the final assembler or dump output is part of the oracle. Because the file defines `main`, it can usually self-validate at runtime without a separate harness shim. Assembly or RTL scanning shows that emitted code shape, not just semantic acceptance, is being regression-tested. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/funcorder.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
