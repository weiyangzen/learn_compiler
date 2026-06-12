# Research: sources/gcc/gcc/testsuite/gcc.dg/globalalias-2.c

## Purpose
This file is a GCC testsuite input focused on symbol alias semantics, linker behavior, and local binding correctness. It is wired for `compile` in the DejaGnu harness, so its real contract is whether GCC accepts, rejects, executes, or post-processes this translation unit exactly as the inline expectations demand. The source-level motivation is stated directly in the opening comment: `This call must bind locally.`. The main executable surface is concentrated in test, tt rather than in reusable library code. Harness metadata also encodes target, option, or diagnostic expectations through dg-require-alias: "".

## Important APIs/Data Structures
- Function definitions under test: test, tt.
- Declared entry points or external hooks: abort, __attribute, test, test2.
- File-scope state involved in the oracle: test2count.
- GCC-specific attributes exercised directly: weak,noinline.

## Control Flow
Control enters the interesting path through test, tt. The visible control constructs are 1 `if`. Runtime failure is normally expressed by `abort` or `__builtin_abort`, giving the harness a crisp pass/fail signal.

## Dependencies
- Direct includes: none; the testcase leans on GCC builtins, forward declarations, or testsuite conventions instead.
- Library-facing calls in the body: abort.
- Harness-side dependencies encoded in directives: dg-require-alias: "".

## Integration Points
The source integrates with GCC's `gcc.dg` DejaGnu driver through embedded directives, with `compile` defining the primary harness phase. Target gating and option directives make backend capabilities, ABI properties, or system-header availability explicit prerequisites. The stable testsuite identity is the path `sources/gcc/gcc/testsuite/gcc.dg/globalalias-2.c`, which is how GCC regression tracking and bug references keep this scenario anchored over time.

## Risks
Attribute-sensitive coverage can drift when GCC changes how declarations are merged, inherited, or canonicalized across prototypes and definitions.

## Test/Build Signals
Primary build/test signals: 21 source lines, 336 bytes, mode `compile`, and 1 captured directive categories. The report target is derived mechanically as `Docs/researches/sources/gcc/gcc/testsuite/gcc.dg/globalalias-2.c_research.md`, preserving a one-to-one mapping from source testcase to research artifact.
