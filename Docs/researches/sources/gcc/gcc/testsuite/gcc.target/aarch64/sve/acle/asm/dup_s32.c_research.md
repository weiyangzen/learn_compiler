# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_s32.c

## Purpose
Provides wide constant-duplication coverage for `dup_s32.c` across plain, merge-predicated, zeroing, and don’t-care variants. It is designed to pin down which literals for `s32` vectors become direct `mov`, which need temporary vector construction plus `dup`, which need scalar register moves, and how predication changes the chosen sequence. The source also contains multiple `TODO: Bad code and needs fixing.` markers in masked and zeroing subcases, so the file intentionally documents current imperfect code generation rather than an ideal backend.

## Important APIs/data structures
Exercises `svdup_n_s32`, `svdup_s32`, and `_m`, `_z`, `_x` overloads through `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The important structures are the scalable destination vector, a dense set of boundary constants around backend immediate encodings, and one scalar argument arriving in `w0`.

## Control flow
The file is effectively four repeated sections: unpredicated constants, merge-predicated constants, zeroing-predicated constants, and don’t-care constants. Each section walks through boundary values near compact immediate encodings, values that need `movi`/`mvni` plus `dup`, and values that must be loaded into a scalar register before a lane move. Masked sections sometimes expect `sel` or `movprfx` when direct predicated immediates are unavailable.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. These files are tightly coupled to AArch64 immediate-materialization rules and predicated move lowering, so they reflect backend implementation detail more than API semantics.

## Integration points
They are a regression net for constant lowering in SVE scalar-to-vector dup builtins. The same frontend builtin can reach very different backend expanders depending on width, sign, literal range, and predication mode, and this suite tries to cover those branches explicitly.

## Risks
These are among the most churn-prone files in the set. Any change to constant-materialization heuristics, predicate-move combining, or immediate legality can break many regexes. The embedded TODO markers show known non-ideal codegen areas, so a backend cleanup could require coordinated test updates rather than indicating a real semantic bug.

## Test/build signals
Passing requires the GCC backend to reproduce the exact annotated assembly forms for dozens of wrapper functions. Because there are many cases and several acknowledged TODO regions, failures are useful as a fine-grained map of constant-lowering changes.
