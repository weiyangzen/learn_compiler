## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-capture.cpp`
- Purpose: exhaustive CIR/FileCheck coverage for `#pragma acc atomic capture`, validating how Clang lowers read-before-write and write-before-read capture forms, both statement and block forms.
- Important symbols/configuration: `HasOps` supplies conversion and overloaded increment hooks; `use(int, int, float, HasOps)` exercises post/pre inc/dec, compound assignment, plain assignment, `if (...)` guarded capture, float-int casts, and user-defined conversion calls. The `RUN:` line drives `clang_cc1 -fopenacc -emit-cir -fclangir`.
- Dependencies: depends on OpenACC pragma parsing, CIR ops (`cir.alloca/load/store/cast/inc/dec/add/sub/mul/div/cmp`), OpenACC CIR ops (`acc.atomic.capture/read/update/write/yield`), and MLIR bridge ops like `builtin.unrealized_conversion_cast`.
- Integration role: this is a lowering contract test for CIR OpenACC atomic capture regions, especially operation ordering inside `acc.atomic.capture` and recipe block argument handling (`^bb0(%x_var)`).
- Risks: very brittle to formatting/op ordering changes; mixes semantic cases with exact SSA sequencing; user-defined conversions/calls inside atomic regions are only checked structurally, not for legality or side-effect restrictions.
- Study notes: the core distinction is whether the generated `acc.atomic.read` appears before or after `acc.atomic.update`; plain assignments may become `acc.atomic.write`, while arithmetic forms become `acc.atomic.update` blocks yielding the replacement value.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-read.cpp`
- Purpose: focused test for `#pragma acc atomic read` lowering, including type-converting reads and conditional `if (...)` reads.
- Important symbols/configuration: `use(int x, unsigned int y, float f)` checks `x = y;` lowering to `acc.atomic.read` and `f = y;` lowering under an `if (x == y)` condition after explicit compare/cast setup.
- Dependencies: CIR scalar allocas and casts, OpenACC `acc.atomic.read`, `cir.cmp`, and the conversion from `!cir.bool` to `i1` for the OpenACC `if` operand.
- Integration role: acts as the minimal regression test for atomic-read emission across differing source/destination scalar types.
- Risks: coverage is narrow; it assumes exact conversion shape (`integral`, `float`) and does not probe invalid forms, volatile cases, or more complex lvalues.
- Study notes: the test shows that the destination pointer type and value type in `acc.atomic.read` can differ from the source pointer type, with CIR expected to model the destination element type explicitly.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-update.cpp`
- Purpose: validates CIR lowering for `#pragma acc atomic update` across integer, unsigned, float, compound assignment, binary ops, method calls, and `if` clauses.
- Important symbols/configuration: `HasOps` provides `operator float()` and `thing()`; `use(...)` checks update regions for `++x`, `y++`, `f--`, `x += f`, `f /= y`, `y = y * ops.thing()`, `x = ops.thing() | x`, and guarded `f = f - ops`.
- Dependencies: CIR arithmetic ops with type-sensitive behavior (`cir.inc` signed vs unsigned, `cir.dec` on float, casts between ints/floats), `cir.call` for member/operator invocations, and `acc.atomic.update`/`acc.yield`.
- Integration role: broad semantic coverage for the “update recipe” form where OpenACC lowering creates an update block taking the old value and yielding the new one.
- Risks: exact SSA naming/order makes the test sensitive to canonicalization; one check references `%[[INT_TO_F]]` in the `x = ops.thing() | x` case from earlier context, so the test is structurally fragile if check scoping changes.
- Study notes: this file makes the update recipe pattern explicit: block arg -> temp alloca -> expression rewrite -> final `acc.yield`; conditional atomic update uses a prior `int_to_bool`/`unrealized_conversion_cast` pipeline.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/atomic-write.cpp`
- Purpose: checks `#pragma acc atomic write` lowering for computed RHS expressions, external calls, conditional writes, and user-defined scalar conversion.
- Important symbols/configuration: extern `condition` and `do_thing` are used to force call lowering; `ConvertsToScalar::operator float()` covers class-to-scalar assignment; `use(...)` tests `x = y * f`, `y = do_thing(f)`, guarded `f = do_thing(x)`, and `f = cts`.
- Dependencies: CIR call lowering, numeric casts across `u32i`, `float`, and `double`, OpenACC `acc.atomic.write`, plus `builtin.unrealized_conversion_cast` for the `if` clause.
- Integration role: isolates the pure write form from update/capture semantics and confirms RHS evaluation happens before emitting `acc.atomic.write`.
- Risks: does not explore aliasing or side-effect ordering beyond simple call structure; assumes precise cast op selection (`float_to_int`, `floating`) and exact statement order.
- Study notes: compared with `atomic-update.cpp`, this file demonstrates when lowering can avoid an update region entirely and emit a single `acc.atomic.write`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/cache.c`
- Purpose: validates lowering of `#pragma acc cache` into CIR/ACC cache metadata and bounds objects, especially only when the pragma appears in loop context.
- Important symbols/configuration: `acc_cache()` creates `iArr[10]` and `fArr[10]`; tests standalone cache pragmas that should do nothing, loop-contained cache pragmas that should lower, and combined `parallel loop` cases. `acc.bounds` and `acc.cache` are the main checked ops.
- Dependencies: OpenACC loop/parallel lowering, CIR array allocas, integer constants/casts, MLIR `arith.constant`, and `acc.cache` with `name`/`structured` attributes.
- Integration role: regression coverage for attaching cache operands to `acc.loop` and for rejecting/inhibiting cache lowering outside valid loop regions.
- Risks: only positive structured cases are checked; “does nothing” behavior is validated indirectly by surrounding output shape rather than explicit absence assertions; local loop-scoped data (`localArr[i]`) is intentionally omitted, so this test depends on non-lowering of unsupported cache operands.
- Study notes: the key pattern is `acc.cache` creation before `acc.loop`, then passing cache handles into `acc.loop cache(...)`; array section syntax becomes `acc.bounds` with lowerbound/extent/stride/startIdx fields.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.c`
- Purpose: large coverage test for combined compute constructs with `copy` clauses, including scalars, arrays, pointers, globals, struct members, array sections, async/device_type modifiers, and nested member/element addressing.
- Important symbols/configuration: `acc_compute`, `acc_compute_members`, `copy_member_of_array_element_member`, and `modifier_list` collectively exercise `parallel/serial/kernels loop copy(...)`. Key ops are `acc.copyin`, `acc.copyout`, `acc.bounds`, `cir.get_member`, `cir.get_element`, and `cir.get_global`.
- Dependencies: OpenACC combined construct lowering, CIR aggregate addressing for arrays/structs, ACC data-clause attributes/modifiers (`always`, `alwaysin`, `alwaysout`, `capture`), and async/device-type encoding into `acc.copyin/copyout` and enclosing constructs.
- Integration role: this is effectively the main matrix test for `copy` clause lowering in CIR, including cleanup ordering after combined regions and correct name rendering for complex designators like `outer.inner[2].b`.
- Risks: extremely brittle and expensive to maintain because it hard-codes operand order, cleanup order, and exact bounds construction; broad scope makes failures harder to localize; no negative/error-path checks.
- Study notes: `copy` lowers as `copyin` before region plus reversed-order `copyout` after region; `copyout` for array sections reuses the same computed `acc.bounds`; complex member expressions are materialized through chained `cir.get_member`/`cir.get_element`.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copy.cpp`
- Purpose: C++-specific companion to `combined-copy.c`, focused on member access through implicit/explicit `this` within inline and out-of-line member functions.
- Important symbols/configuration: `StructTy::InlineFunc` and `StructTy::OutlineFunc` check that unqualified members like `scalarMember` and explicit `this->arrayMember[2]` both lower to the same addressed members; `InnerStructTy iSTy` adds nested-member coverage.
- Dependencies: C++ method lowering to CIR (`this` alloca/load), OpenACC combined constructs with `copy`, `cir.get_member`, and array-section `acc.bounds`.
- Integration role: verifies that OpenACC data-clause name resolution and address computation work inside C++ instance methods, not just free functions/C structs.
- Risks: exact output is duplicated heavily between inline and outline methods, so any representation change requires many synchronized edits; test assumes canonical naming uses `this->...` even for unqualified member references.
- Study notes: the main thing to watch is how member lookup is normalized: both `scalarMember` and `this->scalarMember` are expected to produce the same pointer plus the same clause name string.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-copyin-copyout-create.c`
- Purpose: covers combined construct lowering for `copyin`, `copyout`, and `create` clauses, including cleanup semantics and modifier propagation.
- Important symbols/configuration: `acc_combined(int parmVar)` exercises `parallel/serial/kernels loop` with mixed `copyin`, `copyout`, `create`, and modifier lists such as `capture`, `always`, `readonly`, and `zero`.
- Dependencies: ACC data ops `acc.copyin`, `acc.create`, `acc.copyout`, `acc.delete`; combined region ops `acc.parallel/serial/kernels`; CIR allocas/stores; data-clause modifier attributes.
- Integration role: validates the non-`copy` data-clause lowering contract, especially that `copyout` is represented as `acc.create` before the region plus `acc.copyout` after, while `copyin`/`create` are finalized with `acc.delete`.
- Risks: modifier normalization is encoded into exact attribute strings, so reordering/canonicalization changes will break checks; cleanup ordering is part of the asserted ABI-like behavior but may be refactored internally.
- Study notes: this file makes the clause implementation strategy explicit: `copyin` allocates and later deletes device storage, `copyout` creates device storage without host copy-in, and `create` is create-plus-delete with no host transfer unless encoded by another clause.

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-firstprivate-clause.cpp`
- Purpose: comprehensive C++ firstprivate lowering test, including recipe generation for scalars, records with/without copy ctors, destructors, non-default ctors, and bounded array sections.
- Important symbols/configuration: top-level `CHECK` blocks validate emitted `acc.firstprivate.recipe` definitions for `int`, `float`, several structs, and array types. `acc_combined()` then checks `acc.firstprivate` use on scalars and slices like `someIntArr[1]` and `someIntArr[1:1]`.
- Dependencies: CIR record operations (`cir.copy`, ctor/dtor `cir.call`), array traversal helpers (`array_to_ptrdecay`, `ptr_stride`, `cir.for`), ACC recipe ops (`acc.firstprivate.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`), and combined region lowering.
- Integration role: this file defines the core recipe-generation contract for CIR OpenACC firstprivate semantics, including destruction of privatized objects and bounded subsection copying.
- Risks: the recipe checks are tightly coupled to current implementation strategy, especially explicit loops for array copying/destruction and exact constructor/destructor selection; wide scope means failures may reflect either recipe emission or use-site wiring.
- Study notes: the most important pattern is that firstprivate is split into reusable recipes plus per-use `acc.firstprivate ... recipe(...)`; array sections carry `acc.data_bounds_ty` into recipe init/copy/destroy blocks, enabling bounded element-wise copy and reverse-order destruction for destructible element types.
