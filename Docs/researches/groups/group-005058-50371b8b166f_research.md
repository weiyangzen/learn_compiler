## `sources/llvm-project/clang/test/CIR/CodeGen/forrange.cpp`
- Purpose: exercises CIR lowering of C++ range-for across three iterator models: free `begin/end` on `Container`, member `begin/end` on `C2`, and class iterator protocol on `C3`; also checks per-iteration cleanup in `for_range4`.
- Important symbols: `for_range`, `for_range2`, `for_range3`, `for_range4`, `Iterator::{operator*,operator++,operator!=}`, `HasDtor`. The checks show synthesized temporaries `__range1`, `__begin1`, `__end1`, and loop variable `e`.
- Dependencies/integration: depends on Clang C++17 range-for desugaring and CIR ops such as `cir.for`, `cir.ptr_stride`, `cir.call`, `cir.cleanup.scope`. Confirms CIR chooses pointer stepping for raw-pointer iterators and method calls for class iterators.
- Risks/study notes: `for_range3` intentionally focuses on loop body/step calls and omits explicit checked stores of `begin()/end()` results, so it is more behavioral than exhaustive. `for_range4` is valuable for destructor ordering: body locals must clean up before advancing the iterator.

## `sources/llvm-project/clang/test/CIR/CodeGen/forward-decls.cpp`
- Purpose: validates CIR record-type materialization for incomplete, later-completed, self-recursive, mutually recursive, and deeply nested anonymous/named record graphs.
- Important symbols: split-file partitions `incomplete_struct`, `mutated_struct`, `recursive_struct`, `indirect_recursive_struct`, `complex_struct`; functions like `testRecursiveStruct` assert member access through completed recursive types.
- Dependencies/integration: uses `split-file`, `%clang_cc1 -fclangir -emit-cir`, and `FileCheck` against CIR type syntax `!cir.record<... incomplete>` and member ops like `cir.get_member`.
- Risks/study notes: recursive-type checks are brittle because they encode large canonicalized type spellings; comments note CIR currently expands indirect recursive types because type aliases in recursive types are not yet supported.

## `sources/llvm-project/clang/test/CIR/CodeGen/forward-enum.c`
- Purpose: checks that an `extern enum X x;` declaration before the enum definition still becomes a correctly typed external global in CIR and LLVM.
- Important symbols: `enum X`, global `x`, function `f`. CIR expects `@x : !u32i`, so the enum is represented via its underlying integer type at codegen level.
- Dependencies/integration: compares CIR, CIR->LLVM, and classic LLVM IR (`OGCG`) for parity on forward enum handling.
- Risks/study notes: this is narrow by design; it does not test non-default underlying types or ABI-sensitive enum size variation across targets.

## `sources/llvm-project/clang/test/CIR/CodeGen/fp-math-precision-opts.c`
- Purpose: tests when builtin `cosf` lowers to library calls versus IR intrinsics under `-fmath-errno`, `-ffast-math`, `-O1`, `#pragma float_control(precise, ...)`, and `__attribute__((optnone))`.
- Important symbols: `test_normal`, `test_precise`, `test_fast`, `test_optnone`. The key CIR op is `cir.cos`; LLVM parity is `@llvm.cos.f32` versus `@cosf`.
- Dependencies/integration: spans CIR emission, CIR->LLVM lowering, and classic codegen to ensure optimization and semantic flags propagate consistently.
- Risks/study notes: the file is specifically about precision/errno policy, not numeric correctness. `test_fast` shows optimization level matters: `precise off` alone is not enough without `-O1`.

## `sources/llvm-project/clang/test/CIR/CodeGen/function-target-features.c`
- Purpose: ensures CIR attaches per-function target CPU/features attributes when command-line target settings differ from defaults.
- Important symbols: only `foo`; checks for `"cir.target-cpu"` and `"cir.target-features"` on the function and matching LLVM `"target-cpu"`/`"target-features"` attrs.
- Dependencies/integration: depends on x86 target parsing, feature-string serialization, and CIR attribute lowering.
- Risks/study notes: coverage is attribute presence/order, not instruction selection. It also encodes a negative case: AVX feature alone should not force a `cir.target-cpu` attribute.

## `sources/llvm-project/clang/test/CIR/CodeGen/function-to-pointer-decay.c`
- Purpose: verifies function-to-pointer decay, casts between function pointer types, and indirect/direct call lowering.
- Important symbols: `f`, `f1`, `f2`, `test_lvalue_cast`. `f1` checks unused cast decay; `f2` checks dereference-and-call; `test_lvalue_cast` checks typed bitcast then call with `42`.
- Dependencies/integration: uses CIR function pointer types `!cir.ptr<!cir.func<...>>` and `cir.cast`, then compares against LLVM direct call behavior.
- Risks/study notes: the casted call is intentionally ABI-sketchy in source terms, so the test is about preserving Clang’s accepted semantics, not language safety.

## `sources/llvm-project/clang/test/CIR/CodeGen/generic-selection.c`
- Purpose: checks compile-time `_Generic` selection in C and that only the chosen arm’s constant is emitted.
- Important symbols: local `a`, result `r`, `_Generic(a, ... int: 3 ...)`.
- Dependencies/integration: confirms CIR constant folding before lowering; LLVM and OGCG both reduce to `store i32 3`.
- Risks/study notes: only the lvalue `int` case is covered; no qualifiers, arrays, or default-arm-only behavior are exercised.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-array-dtor.cpp`
- Purpose: isolates global array destructor registration and lowering, especially `__cxa_atexit` emission for a sole array-dtor case.
- Important symbols: `ArrayDtor`, global `arrDtor[16]`, helper `__cxx_global_array_dtor`, init thunk `__cxx_global_var_init`, module init `_GLOBAL__sub_I_*`.
- Dependencies/integration: exercises CIR pre-lowering dtor regions (`cir.array.dtor`), lowering to reverse iteration with `cir.ptr_stride`, and runtime registration via `__cxa_atexit`.
- Risks/study notes: comments note classic codegen uses `ptr null` and references `@arrDtor` directly inside the helper, so CIR parity is semantic rather than textual.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-constant-storage.cpp`
- Purpose: checks constant-storage detection for globals with constructors but no effective mutability/destruction, and insertion of `llvm.invariant.start` at `-O1`.
- Important symbols: types `A`, `A2`, `B`, `C`; globals `a`, `a2`, `b`, `c`; init thunks `__cxx_global_var_init*`.
- Dependencies/integration: covers CIR before/after LoweringPrepare, CIR `call_llvm_intrinsic "invariant.start"`, and LLVM/OGCG optimized IR parity.
- Risks/study notes: the discriminator is semantic: mutable member in `B` blocks constant-storage marking, while `constexpr` destructor in `A2` does not. This test is a good map of CIR’s constant-storage policy.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-constant.c`
- Purpose: ensures simple `const` globals are emitted as true constants and remain addressable when used.
- Important symbols: `global_no_use`, `global_used`, `get_float_ptr`.
- Dependencies/integration: compares `cir.global constant` with LLVM `constant` globals.
- Risks/study notes: minimal coverage; it does not test linkage differences or section placement for constants.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-ctor-dtor.cpp`
- Purpose: verifies lowering of `constructor`/`destructor` function attributes, including priority values, into CIR module metadata and LLVM global ctor/dtor arrays.
- Important symbols: `foo`, `foo2`, `foo3`, `foo4`, external `bar`, module attrs `cir.global_ctors` and `cir.global_dtors`.
- Dependencies/integration: checks pre-LoweringPrepare function attrs (`global_ctor`, `global_dtor`) and post-lowering module-level aggregation, matching LLVM `@llvm.global_ctors/dtors`.
- Risks/study notes: does not test execution order beyond encoded priority numbers; function bodies are intentionally trivial.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-decomp-decls.cpp`
- Purpose: tests global structured bindings backed by globals, temporaries, references, and destructor-bearing types.
- Important symbols: `Type`, `DtorType`, `t`, `dt`, bindings `t1/t2/t3`, `t11/t12/t13`, `dt1/dt2/dt3`, and `use()`.
- Dependencies/integration: verifies synthesized backing globals with mangled `_ZDC...` names, copy/memcpy initialization, reference backing storage `_ZGR...`, and destructor registration via `__cxa_atexit`.
- Risks/study notes: binding storage ABI is visible and mangled-name-sensitive, so the test is useful for tracking CIR ABI surface. `use()` also checks later field access shape from those synthesized globals.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-dtor-union-narrowed.cpp`
- Purpose: checks destructor emission when a global’s storage is narrowed to an anonymous union-containing subrecord type.
- Important symbols: `S::Rep`, union `shortbuf/longrep`, global `g`.
- Dependencies/integration: CIR must `bitcast` the narrowed global pointer back to `!rec_S` before calling `S::~S`; LLVM/OGCG parity is checked through global/init/dtor registration.
- Risks/study notes: this covers an easy-to-miss type-mismatch bug in destructor regions when constant initialization narrows storage layout.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-init.cpp`
- Purpose: broad regression suite for global initialization/destruction: ctor-only, dtor-only, ctor+dtor, complex-number init, FP-to-int init, and array destructor registration.
- Important symbols: `NeedsCtor`, `NeedsDtor`, `NeedsCtorDtor`, `ArrayDtor`, globals `needsCtor`, `needsDtor`, `needsCtorDtor`, `num`, `a`, `fp`, `i`, `arrDtor`.
- Dependencies/integration: shows CIR before/after LoweringPrepare, helper generation `__cxx_global_var_init*`, `__cxx_global_array_dtor`, `__cxa_atexit`, and aggregate `_GLOBAL__sub_I_*`.
- Risks/study notes: a central study file for CIR global-init lowering. Comments explicitly note differences from classic codegen around array-dtor helper shape and argument passing.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-ptr-init-negative-offset.c`
- Purpose: validates constant global pointer initializers with negative flat offsets, e.g. `&arr[-1]`.
- Important symbols: incomplete external array `arr[]`, globals `before` and `before_field`.
- Dependencies/integration: CIR uses `#cir.global_view<@arr, [-1 : i32]>`; LLVM uses byte-offset GEPs with negative offsets.
- Risks/study notes: source pattern is UB in standard C, but Clang accepts it as a constant expression; this test locks in codegen support rather than endorsing the construct.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-ptr-init.cpp`
- Purpose: checks constant initialization of an object with a vptr pointing into a vtable.
- Important symbols: polymorphic `B`, global instance `x`.
- Dependencies/integration: CIR models the vptr as a constant record field with `#cir.global_view<@_ZTV1B, [0, 2]>`; LLVM/OGCG show target-specific GEP forms.
- Risks/study notes: ABI-sensitive by nature; useful for vtable address-point handling, but only a single simple class layout is covered.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-section.c`
- Purpose: verifies section attributes on external globals, defined globals, and functions.
- Important symbols: `ext`, `glob`, `func_in_section`, sections `.shared` and `.custom_fn`.
- Dependencies/integration: checks CIR `section = "..."` attrs and LLVM section emission.
- Risks/study notes: no COMDAT/linkage interaction is covered; this is pure attribute propagation.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-dyn-init.cpp`
- Purpose: tests dynamic initialization of thread-local class objects, references to TLS objects, wrapper/alias generation, and thread-local destructor registration.
- Important symbols: `CtorDtor`, `tls_cd`, `tls_cd_dyn`, `tls_cd_ref`, `tls_cd_dyn_not_used`, guard `__tls_guard`, init hub `__tls_init`, wrappers `_ZTW*`, aliases `_ZTH*`.
- Dependencies/integration: exercises CIR `tls_dyn` globals with `dyn_tls_refs`, per-variable init helpers, `__cxa_thread_atexit`, and wrapper-based access in `uses()`.
- Risks/study notes: this is one of the more ABI-heavy tests. It also highlights classic-codegen differences: OGCG often uses globals directly where CIR/LLVM use `llvm.threadlocal.address`.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-simple-init.cpp`
- Purpose: covers simpler TLS cases: constant-initialized ints, dynamic int init, TLS references, self-initialization, extern TLS definitions, maybe-inited wrappers, and wrapper selection in uses.
- Important symbols: `tls_int`, `tls_int_dyn`, `tls_int_ref`, `tls_int_self_init`, `definitely_inited`, `definitely_inited_dyn`, `maybe_inited`, `__tls_init`, `_ZTW*`, `_ZTH*`.
- Dependencies/integration: validates wrapper emission strategy, null-check on maybe-present init functions, centralized guard-based init ordering, and wrapper calls in `uses()`.
- Risks/study notes: comments admit current CIR always uses wrappers even for trivially initialized TLS; that is intentional test coverage for current behavior, not necessarily final optimization policy.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-tls-templates.cpp`
- Purpose: tests TLS variable templates instantiated for scalar and destructor-bearing types, including COMDAT/linkonce_odr guards and wrappers.
- Important symbols: template `tls_templ<T>`, instantiations `tls_templ<int>` and `tls_templ<CtorDtor>`, guards `_ZGV...`, wrappers `_ZTW...`, aliases `_ZTH...`, `uses()`.
- Dependencies/integration: exercises per-instantiation TLS init functions, guard checks, constructor call plus `__cxa_thread_atexit` for `CtorDtor`, and weak/linkonce linkage handling.
- Risks/study notes: comments call out COMDAT inconsistencies between CIR and classic codegen; useful for tracking ABI/linkage convergence.

## `sources/llvm-project/clang/test/CIR/CodeGen/global-var-template-ctor.cpp`
- Purpose: regression test that variable templates with non-constexpr constructors no longer crash CIR region verification.
- Important symbols: `FixedInt<N>`, variable template `fix<N>`, `test()`.
- Dependencies/integration: checks that instantiated globals `_ZL3fixILi1EE` and `_ZL3fixILi2EE` are emitted and usable from `test`.
- Risks/study notes: intentionally shallow on behavior; the main value is protecting the ctor-region verifier from malformed multi-block construction.

## `sources/llvm-project/clang/test/CIR/CodeGen/globals.cpp`
- Purpose: verifies constant initialization of globals from object addresses, function addresses, multi-dimensional array element addresses, and boolean scalars/arrays.
- Important symbols: `var`, `constAddr`, `f`, `constFnAddr`, `arr`, `constArrAddr`, `bool_global`, `boolArr_global`.
- Dependencies/integration: CIR uses `#cir.global_view` offsets; LLVM parity shows raw pointer constants and byte-offset GEPs.
- Risks/study notes: array-address test is useful for offset computation; it also highlights that LLVM’s constant folder may infer flags (`inbounds`, `nuw`) not present textually in CIR.

## `sources/llvm-project/clang/test/CIR/CodeGen/gnu-null.cpp`
- Purpose: checks lowering of GNU `__null` as integer zero and null pointer, depending on destination type.
- Important symbols: locals `a` and `b` in `gnu_null_expr`.
- Dependencies/integration: verifies CIR chooses `#cir.int<0>` for `long` and `#cir.ptr<null>` for pointer target, matching LLVM/OGCG stores.
- Risks/study notes: this is GNU-extension coverage only; no overload-resolution or template interaction is exercised.

## `sources/llvm-project/clang/test/CIR/CodeGen/gnu-ptr-math.c`
- Purpose: tests GNU pointer arithmetic on `void*` and function pointers, including add/sub/inc/dec forms.
- Important symbols: typedefs `vptr`, `fptr`; functions `vptr_add/sub/inc/dec` and `fptr_add/sub/inc/dec`.
- Dependencies/integration: CIR uses `cir.ptr_stride` even for `void*` and function pointers; LLVM lowers to byte-based GEP on `i8`.
- Risks/study notes: these are GNU extensions, not portable C. Postfix/prefix increment cases are specifically checked for whether the updated or original value is stored/returned.

## `sources/llvm-project/clang/test/CIR/CodeGen/goto.cpp`
- Purpose: exercises CIR CFG construction for `goto`, labels, labels inside `switch`, multiple labels/gotos in a row, and self-loop labels.
- Important symbols: `shouldNotGenBranchRet`, `shouldGenBranch`, `severalLabelsInARow`, `severalGotosInARow`, `multiple_non_case`, `case_follow_label`, `default_follow_label`, `g3`.
- Dependencies/integration: relies on CIR ops `cir.goto`, `cir.label`, `cir.br`, `cir.switch`, `cir.case`, `cir.break`; compares structure to LLVM/OGCG blocks.
- Risks/study notes: a control-flow normalization test more than a semantic one. Several checks are about avoiding unnecessary branches or preserving reachable label placement.

## `sources/llvm-project/clang/test/CIR/CodeGen/if-consteval.cpp`
- Purpose: validates compile-time elimination of `if consteval` / `if !consteval` branches in non-constant evaluation context.
- Important symbols: single function `f`, assignments `10/20/30/40/50/60`.
- Dependencies/integration: CIR, LLVM, and OGCG all must emit only the runtime-relevant branches, with negative checks ensuring discarded arms vanish.
- Risks/study notes: intentionally runtime-context only; no constexpr function or immediate-function context is covered.

## `sources/llvm-project/clang/test/CIR/CodeGen/if.cpp`
- Purpose: general `if` lowering coverage: early return, `if/else`, nested `if`, and C++17 `if` with initializer.
- Important symbols: `if0`, `if1`, `if2`, `if_init`.
- Dependencies/integration: checks CIR `cir.if`, integer-to-bool casts, scoped variable lifetime for `if_init`, and LLVM/OGCG CFG parity.
- Risks/study notes: `if_init` is especially useful because it proves the initializer variable remains visible in both arms, matching C++ scope rules.

## `sources/llvm-project/clang/test/CIR/CodeGen/implicit-return-zero.c`
- Purpose: ensures `main` implicitly returns `0` when control falls off the end, and that CIR initializes the return slot up front.
- Important symbols: split-file partitions `empty_body.c` and `nonempty_body.c`, global `g` in the second case.
- Dependencies/integration: compares CIR’s explicit return-slot initialization with LLVM/C classic codegen behavior.
- Risks/study notes: this is specifically about `main`; it should not be generalized to arbitrary functions.

## `sources/llvm-project/clang/test/CIR/CodeGen/implicit-value-init-expr.cpp`
- Purpose: tests zero/value-initialization in placement `new`, complex types, and aggregate members inside a constructor.
- Important symbols: placement `operator new`, `test`, `test_complex`, `S`, `Foo`, `Foo::Foo()`, `test_aggregate`.
- Dependencies/integration: CIR uses zero constants for scalars, complexes, and arrays; LLVM parity differs slightly because OGCG sometimes emits `memset` instead of aggregate `zeroinitializer` stores.
- Risks/study notes: strong reference for how CIR models implicit value initialization directly rather than via library/runtime helpers.

## `sources/llvm-project/clang/test/CIR/CodeGen/inherited-ctors.cpp`
- Purpose: covers inherited constructors, variadic inherited constructor calls, virtual-base constructor forwarding, VTT/vptr setup, and delegating constructor argument emission.
- Important symbols: `Base`, `Derived`, `VirtDerived`, `VirtualDelegatingCtor`, plus `emitDelegateCallArgs`, `cannotEmitDelegateCallArgs`, `fallsthrough`.
- Dependencies/integration: exercises `cir.base_class_addr`, `cir.vtt.address_point`, `cir.vtable.address_point`, and constructor call ABI shapes.
- Risks/study notes: comments document a real CIR vs classic-codegen mismatch: OGCG passes an extra unused argument in one virtual ctor path. This file is highly ABI-sensitive and valuable for constructor lowering study.

## `sources/llvm-project/clang/test/CIR/CodeGen/init-list-lvalue.cpp`
- Purpose: checks brace-init of references and structured bindings from lvalues, including typedef/functional-cast spelling.
- Important symbols: `Struct`, `test1`, `test2`, `test3`, `test4`, references `refI`, `refS`, structured binding `auto& [sb1, sb2]`.
- Dependencies/integration: verifies CIR stores addresses of existing objects rather than materializing temporaries, except where constant aggregate init for `s` is needed.
- Risks/study notes: combines several front-end forms that should collapse to the same lvalue-reference binding semantics.

## `sources/llvm-project/clang/test/CIR/CodeGen/initializer-list-size-cleanup.cpp`
- Purpose: regression around initializer-list construction plus cleanup, specifically ensuring the `len` field is stored correctly in a cleanup-wrapped path.
- Important symbols: custom `std::initializer_list<T>`, `Elem`, `Container`, `build_container`.
- Dependencies/integration: checks that inside `cir.cleanup.scope`, CIR still writes `len = 3` to the second member.
- Risks/study notes: narrow by design; it is guarding a placement/order bug rather than full initializer_list lowering.

## `sources/llvm-project/clang/test/CIR/CodeGen/initializer-list-two-pointers.cpp`
- Purpose: tests initializer_list ABI/layout when represented by begin/end pointers instead of pointer+size.
- Important symbols: custom `std::initializer_list<int>` with `__begin_` and `__end_`, function `initalizer_list_with_two_pointers_layout`.
- Dependencies/integration: CIR writes three int elements, stores array start into `__begin_`, and stores one-past-end into `__end_`; LLVM/OGCG parity follows layout.
- Risks/study notes: layout-specific and therefore ABI-sensitive; complements the pointer+size layout tests elsewhere.

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-asm.c`
- Purpose: extensive coverage of CIR inline asm lowering: module asm, empty asm, memory/register constraints, tied operands, multiple outputs, function/address operands, named operands/modifiers, clobbers, and special constraints.
- Important symbols: file-scope `__asm__("foo*")` module asm plus functions `empty1`..`empty6`, `add1`..`add5`, `mov`, `t1`..`t34` (with some skipped cases).
- Dependencies/integration: centered on `cir.asm` op shape: `out`, `in`, `in_out`, constraint strings, side-effect flags, struct return packing, and later LLVM inline-asm calls.
- Risks/study notes: one of the densest ABI/IR-surface tests in this set. Comments document intentional CIR-vs-classic differences such as extra allocas and a possible classic-codegen sign/zero-extension bug in `t11`/`t24`.

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-attributes.cpp`
- Purpose: verifies function inlining attributes map into CIR and LLVM: `always_inline`, `inline_hint`, `noinline`, and default none.
- Important symbols: `always_inline_function`, `inline_hint_function`, `noinline_function`, `regular_function`, and global function pointers forcing emission.
- Dependencies/integration: checks CIR function attrs (`always_inline`, `inline_hint`, `no_inline`) and LLVM function attribute strings.
- Risks/study notes: this is emission-only; it does not test that any caller is actually inlined.

## `sources/llvm-project/clang/test/CIR/CodeGen/inline-cxx-func.cpp`
- Purpose: checks emission of an inline C++ member function and call generation from a user function.
- Important symbols: `S::InlineFunc`, member `Member`, `use()`.
- Dependencies/integration: verifies CIR record/member access and that `use()` emits a normal call to `_ZN1S10InlineFuncEv`; LLVM/OGCG parity is checked.
- Risks/study notes: simple but useful baseline for method emission ordering; OGCG defines the inline method after `use()`, illustrating that order is not semantically important.

## `sources/llvm-project/clang/test/CIR/CodeGen/instantiate-init.cpp`
- Purpose: validates initializer_list materialization for constructor calls and matching cleanup/destructor emission.
- Important symbols: custom `std::initializer_list<int>`, `Vector`, `init_vec_using_initalizer_list`.
- Dependencies/integration: CIR builds the backing `[3 x i32]`, fills `data` and `size`, passes the loaded aggregate to `Vector` ctor, then wraps the object in `cir.cleanup.scope` calling `VectorD1`.
- Risks/study notes: good companion to the initializer_list layout tests because it checks end-to-end consumption by a user-defined constructor.

## `sources/llvm-project/clang/test/CIR/CodeGen/int-to-bool.cpp`
- Purpose: ensures integer-to-bool conversion lowers to `cir.cast int_to_bool` across several integer widths/signs.
- Important symbols: `f1`..`f4` for `unsigned char`, `short`, `unsigned`, `long`.
- Dependencies/integration: CIR normalizes the source-level cast; LLVM/OGCG checks show it ultimately becomes `icmp ne 0`.
- Risks/study notes: the first case also documents CIR->LLVM’s fuller load/store path, while OGCG often optimizes straight to `ret i1 %cmp`.

## `sources/llvm-project/clang/test/CIR/CodeGen/integer-overflow.c`
- Purpose: checks how signed-overflow semantics and `-fwrapv` affect CIR arithmetic flags and resulting LLVM IR.
- Important symbols: function `test1`, external volatiles `f11G`, `a`, `b`, `P`, and several `PR9350_*` variables.
- Dependencies/integration: key CIR ops are `cir.add/sub/mul/minus/inc/dec` with or without `nsw`; pointer increment is also checked to show `-fwrapv` does not control pointer GEP semantics.
- Risks/study notes: copied from classic codegen tests and explicitly missing sanitizer coverage. Small signed types intentionally never get overflow flags here because promotions/casts make overflow assumptions different.

## `sources/llvm-project/clang/test/CIR/CodeGen/invoke-attrs.cpp`
- Purpose: verifies that call-site attributes survive exception-capable lowering, especially through flattened `invoke`/`try_call` forms.
- Important symbols: `S::method`, `S::ref_return`, `S::ref_param`, test functions `test_this_ptr_attrs`, `test_ref_param_attrs`, `test_ref_return_attrs`.
- Dependencies/integration: checks plain CIR call attrs, flattened CIR `cir.try_call`, and LLVM/OGCG `invoke` attributes for `nonnull`, `noundef`, `align`, and `dereferenceable`.
- Risks/study notes: important for EH correctness because lost attrs on invoke sites can silently degrade optimization or violate ABI expectations.

## `sources/llvm-project/clang/test/CIR/CodeGen/keep-persistent-storage-variables.cpp`
- Purpose: checks `-fkeep-persistent-storage-variables` by forcing selected globals into `@llvm.compiler.used`.
- Important symbols: globals `g1`, `g2`, `g5`, `g6`, anonymous-namespace `s4`, `ST::s6`.
- Dependencies/integration: CIR emits an appending `llvm.compiler.used` array of `!cir.ptr<!void>` global views; LLVM uses metadata-section global array.
- Risks/study notes: this is retention/visibility plumbing, not runtime behavior. It is sensitive to mangled names and linkage classification.

## `sources/llvm-project/clang/test/CIR/CodeGen/keep-static-consts.cpp`
- Purpose: checks `-fkeep-static-consts` similarly preserves otherwise droppable static/const objects.
- Important symbols: `srcvers`, `b`, `srcvers2`, `N`.
- Dependencies/integration: same `llvm.compiler.used` mechanism as the persistent-storage test, but targeting static const data.
- Risks/study notes: valuable for toolchain/debug/link workflows where unreferenced constants still need emission.

## `sources/llvm-project/clang/test/CIR/CodeGen/kr-func-promote.c`
- Purpose: validates K&R function definition argument promotion and storage in CIR/LLVM, while also checking deprecation diagnostics.
- Important symbols: `foo(x) short x;` and `bar(f) float f;`.
- Dependencies/integration: CIR function signatures take promoted `int`/`double` args, then immediately cast/store to declared local types `short`/`float`; LLVM/OGCG parity matches.
- Risks/study notes: old-C compatibility corner case only. The embedded `expected-warning` lines show this is intentionally testing deprecated-but-supported syntax.
