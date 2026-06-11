## `sources/llvm-project/clang/test/CIR/CodeGen/label-values.c`
- Purpose: validates GNU label-address / computed-goto lowering in CIR, CIR-to-LLVM, and direct LLVM for several control-flow shapes.
- Important symbols/configuration: functions `A`-`E`; key ops are `cir.block_address`, `cir.indirect_br`, `cir.label`, and LLVM `blockaddress`/`indirectbr`; runs use `-fclangir`, `-emit-cir`, and `-emit-llvm`.
- Dependencies/integration: exercises ABI-relevant pointer-to-label materialization and branch target lists, including repeated targets (`D`) and insertion-order preservation of blockaddresses (`E`).
- Risks/study notes: this file is mainly about CFG fidelity; the sharp edge is preserving exact indirect-branch destination sets and order, especially when labels are forward-declared, duplicated, or resolved at different times.

## `sources/llvm-project/clang/test/CIR/CodeGen/label.c`
- Purpose: checks ordinary label lowering without GNU computed goto, including labels in `if`, unreachable tails, and labels inside a scope with aggregate temporaries.
- Important symbols/configuration: functions `label`, `multiple_labels`, `label_in_if`, `after_return`, `after_unreachable`, `labelWithoutMatch`, `foo`; CIR checks rely on `cir.label`, `cir.br`, `cir.return`, `cir.unreachable`, and `cir.scope`.
- Dependencies/integration: compares CIR CFG construction against LLVM/OGCG block layout for reachable and unreachable labeled blocks.
- Risks/study notes: unreachable labeled code is intentionally still emitted in CIR/LLVM form; `foo` also checks that scoped temporaries and label placement coexist without dropping the aggregate temporary allocation path.

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-decomp-decl-captures.cpp`
- Purpose: verifies lambda capture lowering for C++20 structured bindings from arrays and structs, including nested lambdas.
- Important symbols/configuration: `array`, `Struct`, `StructNested`; capture fields named `first`, `second`, `third`, `fourth`; by-value captures become value fields, by-reference captures become pointer fields loaded then dereferenced.
- Dependencies/integration: depends on C++20 structured binding semantics and lambda closure layout; CIR uses `cir.get_member` with named fields and LLVM uses GEPs into anonymous closure records.
- Risks/study notes: the main semantic seam is value-vs-reference capture encoding for decomposition bindings, especially when nested lambdas must capture already-decomposed names rather than the original aggregate.

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-dtor-field.cpp`
- Purpose: checks destructor emission and EH cleanup ordering for lambdas that capture non-trivial objects.
- Important symbols/configuration: `struct S` with constructors/destructor; tests `capture_one`, `capture_two`, `capture_mixed`, `capture_local`, and `stmt_expr_return`; CIR explicitly models `cir.cleanup.scope` and active-flag guarded cleanup.
- Dependencies/integration: ties lambda field construction to closure destructor generation (`D1`/`D2`) and exception unwinding; compares CIR cleanups with LLVM `invoke`/`landingpad` structure and OGCG destructor emission order.
- Risks/study notes: the hardest case is `stmt_expr_return`, where a GNU statement expression can early-return during init-capture; correctness depends on deactivating only the cleanups that should be skipped on normal fallthrough.

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker-agg-return.cpp`
- Purpose: validates the static invoker generated for unary `+` conversion of a captureless lambda when `operator()` returns an aggregate.
- Important symbols/configuration: `struct S`, `make_s`, `agg_invoker`; CIR expects a private `__invoke` that allocates an unused capture object and returns `!rec_S` directly, while OGCG still uses `sret`.
- Dependencies/integration: covers ABI-sensitive differences between CIR/LLVM aggregate returns and direct OGCG lowering for function-pointer-compatible lambda invokers.
- Risks/study notes: this is a focused regression guard for avoiding extra temporary aggregate copies in the CIR path.

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker.cpp`
- Purpose: tests captureless lambda conversion to function pointers, including reference parameters and generic lambdas returning `void`.
- Important symbols/configuration: `g3` and `use_void_lambda`; key generated functions are lambda `operator()`, static `__invoke`, and conversion operators such as `cvPFiRKiEEv` / `cvPFDaT_EIiEEv`.
- Dependencies/integration: checks end-to-end flow from closure object to function pointer to invoker call; CIR uses `cir.get_global` for the invoker and stores function pointers in typed CIR function-pointer slots.
- Risks/study notes: emission order differs in OGCG, so the substantive invariant is symbol shape and call wiring, not source order; generic lambda conversion also stresses template-instantiated operator names.

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda.cpp`
- Purpose: broad coverage for lambda lowering: globals, locals, reference captures, returned closures, `[*this]` vs `[this]`, and invocation of returned closures.
- Important symbols/configuration: `global_lambda`, `fn`, `l0`, `g`, `g2`, `f`, `struct A`; CIR checks closure globals, closure field layout, `cir.copy` for `[*this]`, and pointer capture for `[this]`.
- Dependencies/integration: exercises closure object ABI, name mangling, memcpy-based copy capture, and return-value handling for closure objects versus OGCG’s pointer-coercion behavior in `g`/`g2`.
- Risks/study notes: the visible divergence is that CIR/LLVM return the closure aggregate for `g`/`g2`, while OGCG returns the captured pointer field; that makes this file useful for tracking ABI normalization work.

## `sources/llvm-project/clang/test/CIR/CodeGen/lang-c-cpp.cpp`
- Purpose: checks that the CIR module records the source language mode.
- Important symbols/configuration: same source compiled once as C++ and once as C; expects module attributes `cir.lang = #cir.lang<cxx>` and `cir.lang = #cir.lang<c>`.
- Dependencies/integration: verifies frontend language selection is preserved in CIR module metadata.
- Risks/study notes: very small test, but module-level language tagging can affect downstream interpretation of types and semantics.

## `sources/llvm-project/clang/test/CIR/CodeGen/launder.cpp`
- Purpose: verifies `__builtin_launder` lowering with and without `-fstrict-vtable-pointers`.
- Important symbols/configuration: `Base`, `Derived`, `VirtMem`, `use_derived`, `use_vm`; strict mode expects `cir.launder` / `llvm.launder.invariant.group.p0`, non-strict mode collapses to identity.
- Dependencies/integration: ties CIR builtin lowering to an LLVM invariant-group intrinsic only when the frontend flag enables the optimization contract.
- Risks/study notes: correctness here is flag-gated semantics; emitting launder unconditionally would be wrong, but skipping it under strict-vtable mode would lose aliasing/vptr guarantees.

## `sources/llvm-project/clang/test/CIR/CodeGen/libc.c`
- Purpose: placeholder coverage for libc-like builtins and math simplifications in CIR.
- Important symbols/configuration: `memcpy`, `memmove`, `memset` remain plain calls; `fabs`/`fabsf` become `cir.fabs`; `abs`/`labs`/`llabs` become `cir.abs` and `llvm.abs.*`; `-fwrapv` flips `min_is_poison`.
- Dependencies/integration: maps selected library calls to CIR/LLVM intrinsics while leaving others as ordinary calls until dedicated CIR libc ops exist.
- Risks/study notes: the key semantic toggle is poison behavior for signed absolute value; the test explicitly documents current “placeholder” status for memory routines.

## `sources/llvm-project/clang/test/CIR/CodeGen/linkage-spec.cpp`
- Purpose: checks linkage-spec handling and mangling under nested `extern "C"` / `extern "C++"` blocks.
- Important symbols/configuration: top-level and nested functions such as `TopLevelC`, `ExternCpp_C`, `ExternC_Cpp_Cpp`; CIR checks only symbol spellings.
- Dependencies/integration: purely frontend-to-symbol integration; verifies the selected language linkage determines whether names are mangled.
- Risks/study notes: nested linkage blocks are the main edge case; this file is a concise map of how local overrides should dominate enclosing linkage scopes.

## `sources/llvm-project/clang/test/CIR/CodeGen/local-const-aggregate-name-clash.cpp`
- Purpose: guards against collisions in compiler-generated constant globals for same-named local aggregates in different blocks.
- Important symbols/configuration: function `f(bool)` has two local `arr` declarations of different sizes; CIR/LLVM/OGCG each must materialize two distinct backing globals.
- Dependencies/integration: covers constant-global naming used for memcpy-style array initialization.
- Risks/study notes: the failure mode would be reusing one `@__const.<func>.<var>`-style symbol for incompatible array types or values; this is a quiet but serious IR typing bug if broken.

## `sources/llvm-project/clang/test/CIR/CodeGen/local-vars.cpp`
- Purpose: checks local variable allocation, initialization, const marking, and simple value-init for scalar locals.
- Important symbols/configuration: `test` and `value_init`; CIR `cir.alloca` names include `init` and `const`; stores verify scalar literals and bool encoding; `int() == 0` becomes explicit compare.
- Dependencies/integration: baseline coverage for stack-slot typing/alignment in CIR and corresponding LLVM allocas/stores.
- Risks/study notes: this is foundational plumbing; if local names/flags/alignment drift, many other CIR tests become harder to interpret.

## `sources/llvm-project/clang/test/CIR/CodeGen/long-double-inc-dec.cpp`
- Purpose: verifies pre/post increment and decrement on `long double` across three target representations.
- Important symbols/configuration: compiled with `-mlong-double-64`, `-80`, and `-128`; functions `do_pre_inc`, `do_post_inc`, `do_pre_dec`, `do_post_dec`; CIR uses `cir.inc`/`cir.dec` on `!cir.long_double<!...>`.
- Dependencies/integration: couples frontend target options to CIR long-double type selection and LLVM `fadd` constants of the matching FP type.
- Risks/study notes: post-inc/post-dec must preserve original value in CIR via a return slot; OGCG often returns the SSA value directly, so this test also documents representation differences.

## `sources/llvm-project/clang/test/CIR/CodeGen/loop-cond-cleanup.cpp`
- Purpose: checks cleanup generation for temporaries created in loop conditions and steps under exceptions.
- Important symbols/configuration: `struct S` with destructor and `operator bool`; tests `while_cond_cleanup`, `do_while_cond_cleanup`, `for_cond_cleanup`, `for_step_cleanup`, `range_for_cond_cleanup`; CIR models cleanup around condition evaluation.
- Dependencies/integration: combines loop lowering with EH cleanup scopes and `invoke`/`landingpad` paths in LLVM.
- Risks/study notes: loop conditions are easy places to leak temporaries or destroy them at the wrong time; range-for adds an extra layer by routing comparison through overloaded `operator!=` returning `S`.

## `sources/llvm-project/clang/test/CIR/CodeGen/loop.cpp`
- Purpose: broad loop-lowering coverage for `for`, `while`, `do-while`, range-for, and unreachable code after `continue`/`break`.
- Important symbols/configuration: `l0`-`l5`, `test_do_while_false`, `test_empty_while_true`, `unreachable_after_continue`, `unreachable_after_break`; CIR uses structured loop ops `cir.for`, `cir.while`, `cir.do`, `cir.ptr_stride`, and explicit unreachable blocks.
- Dependencies/integration: validates structured CIR control-flow against lowered LLVM CFGs, including array-backed range-for initialization via constant globals and memcpy.
- Risks/study notes: range-for pointer arithmetic and unreachable tail blocks are the most informative pieces; the CIR form preserves more structure than LLVM, so equivalence is semantic rather than block-for-block.

## `sources/llvm-project/clang/test/CIR/CodeGen/mem-expr-fn.cpp`
- Purpose: verifies member-expression access to a static member function produces a function pointer, not an object-bound callable.
- Important symbols/configuration: `WithStaticMem::StaticMem`, `use(WithStaticMem m)`; CIR uses `cir.get_global` for `_ZN13WithStaticMem9StaticMemEv` and stores it in local `x`.
- Dependencies/integration: covers member-expression semantic resolution and function-pointer materialization.
- Risks/study notes: useful as a narrow regression test for distinguishing static member lookup from non-static member access in CIR codegen.

## `sources/llvm-project/clang/test/CIR/CodeGen/member-functions.cpp`
- Purpose: checks basic non-virtual member function definitions and calls.
- Important symbols/configuration: `struct C`, `C::f`, `C::f2`, and caller `test1`; CIR models implicit `this` as the first parameter and stack-allocates named parameter slots.
- Dependencies/integration: baseline C++ method ABI coverage in CIR, including mangled names and instance-call syntax lowering to ordinary calls with `this`.
- Risks/study notes: intentionally simple; good reference for reading more complex member-call tests elsewhere.

## `sources/llvm-project/clang/test/CIR/CodeGen/misc-attrs.cpp`
- Purpose: verifies selected function attributes and call-site attributes survive into CIR and LLVM IR.
- Important symbols/configuration: attributes tested include `returns_twice`, `cold`, `hot`, `noduplicate`, `convergent`, `no_caller_saved_registers`, `leaf`/`nocallback`, and `modular_format`; `caller()` checks call-site propagation.
- Dependencies/integration: bridges Clang attributes to CIR function attrs, CIR call attrs, and LLVM attribute groups/string attrs.
- Risks/study notes: some source spellings intentionally map to different internal names (`leaf` -> `nocallback`, `modular_format` -> LLVM `"modular-format"`); those translations are the real contract being tested.

## `sources/llvm-project/clang/test/CIR/CodeGen/mms-bitfields.c`
- Purpose: validates Microsoft-compatible record layout for bitfields under `-fms-layout-compatibility=microsoft`.
- Important symbols/configuration: records `s1`, `s2`, `s3`, packed `Inner`, and packed union `HEADER` with nested `struct A`; checks only resulting CIR/LLVM record shapes, not accesses.
- Dependencies/integration: driven by target layout and `#pragma pack`; relevant to ABI/binary layout since field storage units and zero-width bitfield splitting determine emitted record members.
- Risks/study notes: these tests are layout-only but critical; wrong record decomposition here would corrupt all later field access and interop behavior.

## `sources/llvm-project/clang/test/CIR/CodeGen/module-asm.c`
- Purpose: checks module-scope inline assembly collection in CIR.
- Important symbols/configuration: two top-level `__asm` statements should appear as `cir.module_asm = [".globl bar", ".globl foo"]`.
- Dependencies/integration: module-level metadata path from frontend asm declarations into CIR.
- Risks/study notes: ordering matters; this is effectively a serialization test for accumulated module asm strings.

## `sources/llvm-project/clang/test/CIR/CodeGen/module-filename.cpp`
- Purpose: verifies CIR module naming preserves the source filename.
- Important symbols/configuration: expects module name matching `module-filename.cpp` with wildcarded path.
- Dependencies/integration: module identity/diagnostic metadata rather than executable semantics.
- Risks/study notes: tiny but useful for tooling that keys on module filenames.

## `sources/llvm-project/clang/test/CIR/CodeGen/ms-barriers-intrinsics.c`
- Purpose: checks lowering of Microsoft barrier intrinsics to fence operations.
- Important symbols/configuration: `_ReadWriteBarrier`, `_ReadBarrier`, `_WriteBarrier` lower to single-thread `seq_cst` fences; `__faststorefence` lowers to system-scope `seq_cst` on `__x86_64__`.
- Dependencies/integration: depends on MS compatibility flags plus target architecture; CIR uses `cir.atomic.fence`, LLVM uses `fence`.
- Risks/study notes: scope selection is the key detail; `single_thread` versus system-wide fence changes semantics materially.

## `sources/llvm-project/clang/test/CIR/CodeGen/ms-intrinsics.c`
- Purpose: validates a small set of Microsoft intrinsics that expose return-address information.
- Important symbols/configuration: `_ReturnAddress` becomes `cir.return_address(0)` / `llvm.returnaddress.p0`; `_AddressOfReturnAddress` becomes `cir.address_of_return_address` plus bitcast / `llvm.addressofreturnaddress.p0`.
- Dependencies/integration: gated by freestanding/MS compatibility setup and, for `_AddressOfReturnAddress`, by target architecture macros.
- Risks/study notes: these are ABI- and backend-sensitive intrinsics; the important part is direct intrinsic lowering rather than any surrounding control flow.

## `sources/llvm-project/clang/test/CIR/CodeGen/multi-vtable.cpp`
- Purpose: checks multiple-inheritance vtable layout and constructor vptr initialization without RTTI.
- Important symbols/configuration: classes `Mother`, `Father`, `Child`; globals `_ZTV5Child`, `_ZTV6Mother`, `_ZTV6Father`; `Child::Child()` uses `cir.base_class_addr`, `cir.vtable.address_point`, and `cir.vtable.get_vptr`.
- Dependencies/integration: ABI-heavy test for record layout, vtable constant shape, address-point selection, and base-subobject vptr stores; built with `-mconstructor-aliases -fno-rtti`.
- Risks/study notes: multiple inheritance means the secondary base (`Father`) gets its own address point and negative offset entry; this is one of the more binary-layout-sensitive CIR tests in the group.

## `sources/llvm-project/clang/test/CIR/CodeGen/namespace.cpp`
- Purpose: exercises namespace mangling and lookup for anonymous namespaces, named/nested namespaces, `using namespace`, using-declarations, and namespace aliases.
- Important symbols/configuration: globals/functions `g1`/`f1`, `test::g2`/`f2`, `test::test2::g3`/`f3`, plus `f4`-`f8`; checks focus on mangled symbol names and emitted global/member access.
- Dependencies/integration: frontend name lookup and mangling feed directly into CIR `cir.get_global`/`cir.call`.
- Risks/study notes: the comment notes a known naming quirk around namespace contribution during mangling; that makes this file partly a regression record for current behavior, not just ideal behavior.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-cookie.cpp`
- Purpose: verifies array-new cookie layout for non-trivially-destructible elements.
- Important symbols/configuration: `struct S` with destructor, `allocArray(int)`; CIR stores an element count cookie at the raw allocation address, then advances the data pointer by 8 bytes using byte-pointer arithmetic.
- Dependencies/integration: ABI-relevant array allocation lowering; checks raw allocator call `_Znam`, cookie store type, and exact pointer adjustment.
- Risks/study notes: the key bug class is scaling the cookie offset by pointer size or element size instead of treating it as a fixed byte count.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-in-ternary.cpp`
- Purpose: tests array-new inside ternary expressions, including EH cleanup for array construction/destruction paths.
- Important symbols/configuration: `DoubleAPFloat::DoubleAPFloat()` and `pickRef(bool)`; CIR uses `cir.ternary` and, under exceptions, active flags and nested `cir.cleanup.scope` to selectively run destructors and `delete[]`.
- Dependencies/integration: combines conditional-expression lowering with array cookie/data-pointer semantics and exception-safe cleanup ordering.
- Risks/study notes: this file is valuable because the array-new branch is embedded in an expression, so cleanup state must survive SSA/phi-style merging without leaking or double-deleting.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-size-conv.cpp`
- Purpose: verifies CIR handles pre-C++14 array-new size conversion itself when Sema does not implicitly convert to `size_t`.
- Important symbols/configuration: `t_new_signed_size(int)` for `new double[n]` and `t_new_signed_size_char(int)` for `new char[n]`; CIR uses explicit sign extension, integral casts, overflow ops, and `select` to produce all-ones on invalid size.
- Dependencies/integration: directly tied to allocation-size computation before calling array `operator new[]`.
- Risks/study notes: there are two code paths: multiplier != 1 uses overflow-aware multiply, while byte-sized elements can detect negatives via signed compare alone.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-delete-deactivation.cpp`
- Purpose: checks deactivation of cleanup delete paths after successful placement of a newly constructed object.
- Important symbols/configuration: `A`, `B`, `makeB`, and tests `deact_simple`, `deact_if`, `deact_ternary`, `deact_while_cond`, `deact_switch`; CIR allocates `cleanup.isactive` flags around `new`/constructor regions.
- Dependencies/integration: integrates object construction, EH cleanup, control-flow constructs, and conditional delete emission for replaceable global `new`/`delete`.
- Risks/study notes: the active-flag protocol is the central invariant; if the flag is cleared too early or too late, exceptions will leak or double-delete.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-delete.cpp`
- Purpose: general coverage for scalar `new` with constructors that may throw, including global versus class-specific allocation functions and conditional new/delete cleanup.
- Important symbols/configuration: functions `a`, `b`, `c`, plus conditional cases for `C` and `D`; CIR distinguishes builtin global `_Znwm`/`_ZdlPv` from class-specific `B::operator new/delete`, and tracks saved ptr/size/tag for conditional-expression EH cleanup.
- Dependencies/integration: core C++ allocation ABI and EH lowering; includes placement delete, sized delete, and array delete selection in conditional branches.
- Risks/study notes: this is a dense regression file. The important seam is choosing the correct delete function and arguments on exceptional construction paths, especially when the `new` appears inside a ternary.

## `sources/llvm-project/clang/test/CIR/CodeGen/new-null.cpp`
- Purpose: verifies null-checking for `nothrow` new before initialization and cleanup.
- Important symbols/configuration: custom `std::nothrow_t`, `operator new(size_t, const nothrow_t&)`, `operator delete(void*, const nothrow_t&)`, `struct S`; tests `test_nothrow_new` and `test_nothrow_new_init`.
- Dependencies/integration: connects nothrow allocation semantics to constructor/store suppression on null and to delete-on-exception only for non-null allocations.
- Risks/study notes: this is a correctness guard against constructing into or storing through null; CIR expresses the result as a `cir.select` between the loaded allocated pointer and typed null.
