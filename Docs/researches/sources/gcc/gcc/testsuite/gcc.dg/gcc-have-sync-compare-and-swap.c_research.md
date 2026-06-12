# Research: sources/gcc/gcc/testsuite/gcc.dg/gcc-have-sync-compare-and-swap.c

## Purpose
This file is a GCC testsuite input focused on availability of legacy `__sync` compare-and-swap builtins. It is wired for `link` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `MIPS only supports these built-in functions for non-MIPS16 mode, and -mflip-mips16 will change the mode of some functions to be different from the command-line setting.`. The main executable surface is concentrated in f1, f2, f4, f8, f16, main rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-do: link, dg-skip-if: "" { mips*-*-*.

## Important APIs/Data Structures
- Function definitions under test: f1, f2, f4, f8, f16, main.
- Declared entry points or external hooks: __sync_bool_compare_and_swap, f1, f2, f4, f8, f16.
- GCC-specific attributes exercised directly: __mode__ (__QI__, __mode__ (__HI__, __mode__ (__SI__, __mode__ (__DI__, __mode__ (__TI__), aligned (16.
- Builtins referenced explicitly: __sync_bool_compare_and_swap.

## Control Flow
Control enters the interesting path through f1, f2, f4, f8, f16, main. The visible control constructs are 2 `if`, 1 `for`, 1 `return`. For compile-only cases, the meaningful branch is whether GCC emits the expected warning, error, dump pattern, or assembly pattern rather than what the runtime would do.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: none beyond the implicit startup/runtime model used by the harness.
- GCC builtin dependencies: __sync_bool_compare_and_swap.
- Harness-side dependencies encoded in directives: dg-do: link, dg-skip-if: "" { mips*-*-*.

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `link` defining the primary harness phase. A local `main` makes the testcase self-driving, so code generation and the test oracle live in the same translation unit. Atomic builtin probes integrate frontend name resolution with backend support for compare-and-swap patterns. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/gcc-have-sync-compare-and-swap.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions. Builtin-based tests are tightly coupled to GCC internals, so parser, folder, or expander changes can break the oracle even if ordinary user code still works.

## Test/Build Signals
Primary build/test signals: 62 source lines, 1612 bytes, mode `link`, and 2 captured directive categories. Because the file defines `main`, it can usually self-validate at runtime without a separate harness shim. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/gcc-have-sync-compare-and-swap.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
