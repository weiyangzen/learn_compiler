## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.c`
- Purpose: exhaustive CIR codegen regression test for OpenACC `copy` on C scalars, globals, pointers, arrays, multidimensional arrays, pointer arrays, struct members, async clauses, device-type-specific async clauses, and data-slice syntax.
- Important configuration: single `RUN` line uses `%clang_cc1 -fopenacc -emit-cir -fclangir` and validates exact CIR/ACC op sequences with `FileCheck`; warning suppression indicates intentional coverage of ambiguous/self-conflicting async forms.
- Important symbols: `acc_compute`, `acc_compute_members`, `modifier_list`, global `int global`, local storage checked via `cir.alloca`, member access via `cir.get_member`, globals via `cir.get_global`, slices via `acc.bounds`, and data movement ops `acc.copyin`/`acc.copyout`.
- Dependencies and integration role: depends on Clang OpenACC parsing plus CIR lowering to ACC dialect ops (`acc.parallel`, `acc.serial`, `acc.kernels`, `acc.yield`, `acc.terminator`), CIR integer/float constants, and conversion casts for async/bounds operands. It is an end-to-end frontend regression test, not a unit test.
- Coverage highlights: verifies reverse-order copyout emission, duplicate operands when a variable appears in multiple `copy` clauses, modifier canonicalization (`always`, `alwaysin`, `alwaysout`, `capture`), async forms with plain/default/device-specific queues, and slice lowering for `a[i]`, `a[i:n]`, `a[:n]`, `a[i:]`, multi-rank slices, and member expressions.
- Risks: highly brittle by design because it locks exact op ordering, names, and some canonical modifier/device ordering; benign implementation refactors in CIR or ACC lowering can break it without semantic regressions.
- Study notes: this file is the main map of how C OpenACC `copy` should lower in CIR. The repeated patterns show the ownership model clearly: `copy` becomes `copyin` before region plus `copyout` after region, while slices are represented by explicit `acc.bounds` objects passed to both directions.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copy.cpp`
- Purpose: C++-specific regression test for `copy` lowering on implicit `this`, unqualified member references, explicit `this->` member references, nested struct members, and both inline and out-of-line member functions.
- Important configuration: same CIR OpenACC pipeline as the C tests, checked with `FileCheck`.
- Important symbols: `InnerStructTy`, `StructTy`, inline member `InlineFunc`, out-of-line member `OutlineFunc`, and `InlineUse`. The test checks `this` materialization through `cir.alloca`/`cir.store`/`cir.load`, then member lookup with `cir.get_member`.
- Dependencies and integration role: exercises C++ semantic analysis for member expressions inside OpenACC clauses and verifies CIR name rendering such as `"this->scalarMember"` and `"this->iSTy.Member"`. It complements the C file by proving the same ACC ops are emitted after C++ member-expression lowering.
- Coverage highlights: scalar member copy, array element copy, 2D array element copy, copying a nested struct as a whole, and copying nested array members through both implicit and explicit `this`.
- Risks: this test hard-codes member field indices in `cir.get_member` and stringified clause names, so record-layout or naming-format changes will require updates.
- Study notes: the interesting detail is that OpenACC clause names preserve C++ source spelling after semantic normalization, while the actual pointer base is always the loaded `this` pointer.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-copyin-copyout-create.c`
- Purpose: regression test for non-`copy` OpenACC data clauses in CIR: `copyin`, `copyout`, and `create`, including modifier handling and teardown differences.
- Important configuration: `RUN` line is identical in style; checks exact CIR op kinds and exit actions.
- Important symbols: `acc_compute`, locals `parmVar`, `localVar1`, `localVar2`, and emitted ops `acc.copyin`, `acc.create`, `acc.copyout`, `acc.delete`.
- Dependencies and integration role: validates clause-to-op selection in CIR lowering. `copyin` lowers to `acc.copyin` plus trailing `acc.delete`; `copyout` lowers to `acc.create` with `dataClause = acc_copyout` plus trailing `acc.copyout`; `create` lowers to `acc.create` plus trailing `acc.delete`.
- Coverage highlights: mixed clauses in one region, multiple constructs (`parallel`, `serial`, `kernels`), and modifier canonicalization across clause families (`capture`, `always`, `readonly`, `zero`).
- Risks: exact attribute placement is part of the contract here, so even harmless metadata reshuffling will fail checks. The test also assumes canonical modifier collapsing such as `always,capture`.
- Study notes: this file is useful for distinguishing lifecycle semantics. In this lowering, `copyin` is “enter then delete,” `copyout` is “create then write back,” and `create` is “create then delete,” with modifiers attached to both enter and exit ops when applicable.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause-templates.cpp`
- Purpose: template-instantiation regression test for OpenACC `firstprivate` recipe generation and use with dependent C++ types.
- Important configuration: `RUN` line targets x86_64 Linux triples and emits CIR directly to stdout for `FileCheck`.
- Important symbols: types `CopyConstruct`, `NonDefaultCtor`, `HasDtor`; generated `acc.firstprivate.recipe` symbols for each type and for `int`; template `dependent_version`; use-site `use`.
- Dependencies and integration role: depends on C++ special member semantics being reflected in CIR recipe generation. Copy constructors become `cir.call` in recipe `copy`; trivially copied/non-copy-ctor-driven cases use `cir.copy`; destructible types get a `destroy` region with destructor call.
- Coverage highlights: recipe definitions plus actual `acc.firstprivate` op emission inside a templated OpenACC region, using bound recipe symbols resolved from instantiated types.
- Risks: recipe symbol spelling is ABI-sensitive (`_ZTS...` typeinfo-style names), so mangling changes or recipe naming refactors will cascade into failures.
- Study notes: this file isolates the type-traits side of `firstprivate`. The important distinction is between recipe generation and recipe consumption: both are checked in one file, but only for scalar/object cases, not array slices.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.c`
- Purpose: C-language regression test for `firstprivate` lowering, especially recipe generation for scalars, structs without copy constructors, and bounded array sections.
- Important configuration: same x86_64 CIR OpenACC pipeline; `FileCheck` validates full recipe bodies and region uses.
- Important symbols: `struct NoCopyConstruct`, generated `acc.firstprivate.recipe` ops for `int`, `float`, `NoCopyConstruct`, and bounded arrays of each; function `acc_compute`.
- Dependencies and integration role: exercises CIR support for firstprivate recipes with `acc.data_bounds_ty`, `acc.get_lowerbound`, `acc.get_upperbound`, `cir.ptr_stride`, and loop-based element copying inside recipe `copy` blocks.
- Coverage highlights: scalar `firstprivate`, struct `firstprivate`, array-element and array-section `firstprivate`, and multi-variable regions combining different recipe kinds.
- Risks: array recipe checks are very structural and depend on exact loop shape, iterator type (`!u64i`), and conversion patterns. Any loop-lowering cleanup could require broad updates.
- Study notes: bounded-array recipes are the key artifact here. Instead of cloning whole arrays blindly, CIR recipes carry bounds operands and emit explicit elementwise copies over the computed lower/upper range.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.cpp`
- Purpose: C++ counterpart to the C `firstprivate` test, adding copy constructors, non-default constructors, destructors, and bounded arrays of class types.
- Important configuration: emits CIR to `%t.ll` first, then runs `FileCheck` on the saved file; otherwise same frontend flags.
- Important symbols: `NoCopyConstruct`, `CopyConstruct`, `NonDefaultCtor`, `HasDtor`, generated firstprivate recipes for each scalar/object/array case, and `extern "C" void acc_compute()`.
- Dependencies and integration role: validates that C++ object semantics flow into both scalar-object recipes and bounded-array recipes. Constructor calls appear in array-element copy loops for `CopyConstruct`; destructor loops appear in reverse for `HasDtor`; non-default constructors are used for private initialization but `firstprivate` copies use `cir.copy`.
- Coverage highlights: standalone object `firstprivate`, mixed multi-object regions, array-element and array-section firstprivate for each class kind, and destructor handling for array recipes.
- Risks: very high maintenance cost because it fixes exact constructor/destructor call placement, iteration direction for destruction, and mangled recipe names. Any ABI or CIR control-flow refactor can break many checks.
- Study notes: this is the most complete reference for how CIR models `firstprivate` on C++ aggregates and arrays. The destroy recipe for `HasDtor` is particularly instructive because it walks the privatized slice backwards before leaving the region.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause-templates.cpp`
- Purpose: template-instantiation regression test for OpenACC `private` recipe generation and use on dependent C++ types.
- Important configuration: same x86_64 CIR OpenACC compile path with direct `FileCheck`.
- Important symbols: `CopyConstruct`, `NonDefaultCtor`, `HasDtor`, generated `acc.private.recipe` symbols, template `dependent_version`, and `use`.
- Dependencies and integration role: validates type-driven private initialization semantics in CIR. `NonDefaultCtor` recipes explicitly call the default constructor in `init`; `HasDtor` recipes add a `destroy` block; trivial types only allocate storage.
- Coverage highlights: recipe definitions and actual `acc.private` use in one templated `parallel` region.
- Risks: as with firstprivate templates, recipe symbol names and exact constructor/destructor lowering are brittle.
- Study notes: `private` differs from `firstprivate` here by having no copy block at all; the recipe only describes initialization and optional destruction of the new private instance.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-private-clause.c`
- Purpose: C-language regression test for OpenACC `private` lowering on scalars, structs, and bounded array sections.
- Important configuration: x86_64 OpenACC CIR emission with `FileCheck`.
- Important symbols: `struct NoCopyConstruct`, generated `acc.private.recipe` ops for `int`, `float`, `NoCopyConstruct`, and their array-section forms; function `acc_compute`.
- Dependencies and integration role: checks CIR recipe generation for private storage, including bounded-array recipes that accept `acc.data_bounds_ty` operands even though no element copy occurs.
- Coverage highlights: scalar `private`, struct `private`, single-element and section syntax for arrays, and multi-variable combined `private` clauses across `parallel` and `serial`.
- Risks: the test encodes exact bounds construction and recipe symbol naming; it is sensitive to naming or bounds-lowering refactors even if semantics remain unchanged.
- Study notes: compared with the `firstprivate` C test, this file is intentionally simpler: array bounds are still computed and passed, but the recipe only allocates new storage for the privatized object or slice rather than cloning source values.
