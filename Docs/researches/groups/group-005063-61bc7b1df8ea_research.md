## `sources/llvm-project/clang/test/CIR/CodeGen/try-catch-non-trivial-copy.cpp`
Purpose: end-to-end EH codegen test for catches that bind by value to non-trivially copied exception objects, including one copy ctor with defaulted extra args.

Important symbols/configuration: `MyException`, `WithDefault`, `test_non_trivial_exception_copy`, `test_copy_ctor_extra_args`; runs CIR emission, CFG flattening, EHABI lowering, CIR->LLVM, and classic LLVM CodeGen comparison. The key CIR op is `cir.construct_catch_param non_trivial_copy`, initially referencing synthesized helper thunks like `@__clang_cir_catch_copy__ZTS11MyException` tagged `cir.eh.catch_copy_thunk`.

Dependencies/integration: exercises `mayThrow`, typeinfo globals (`_ZTI...`), `__cxa_get_exception_ptr`, `__cxa_begin_catch`, `__cxa_end_catch`, and `__clang_call_terminate`. It validates that pre-lowering CIR models catch binding explicitly, flattening preserves the catch-copy reference, and EHABI lowering inlines/removes the thunk and converges toward classic LLVM EH shape.

Risks/study notes: this file is mainly about correctness of catch-object lifetime and cleanup ordering. Watch the duplicated `__cxa_end_catch` on unwind paths, the terminate landing pad for copy-ctor failure, and the preservation of default arguments (`42`) when thunk bodies are cloned into lowered catch handlers.

## `sources/llvm-project/clang/test/CIR/CodeGen/try-catch.cpp`
Purpose: broad coverage test for CIR C++ `try`/`catch` codegen across empty tries, `catch (...)`, typed catches, references, arrays, complex types, aggregates, member pointers, cleanup in try bodies, and catch-parameter initialization.

Important symbols/configuration: many small functions such as `call_function_inside_try_catch_all`, `call_function_inside_try_catch_with_exception_type`, `cleanup_inside_try_body`, `init_catch_param_with_type_int`, and record types `S`, `CustomError`, `Record`. The file checks CIR structural ops like `cir.try`, `cir.begin_catch`, `cir.init_catch_param {scalar|reference|pointer|trivial_copy}`, cleanup scopes, and explicit `cir.resume`.

Dependencies/integration: compares CIR against both CIR->LLVM and classic CodeGen (`OGCG`) using the Itanium EH runtime model: `__gxx_personality_v0`, `landingpad`, `llvm.eh.typeid.for`, `__cxa_begin_catch`, `__cxa_end_catch`. It also documents where CIR keeps more source-structured regions while LLVM CFG is already flattened into dispatch, resume, and cleanup blocks.

Risks/study notes: this is a key semantic map for catch parameter categories. Note the distinction between trivial aggregate copies, by-reference binding, pointer/array decay behavior, and cleanup ordering when local destructors execute before entering catch handlers. Several tests also expose current shape differences: CIR keeps higher-level intent; OGCG often materializes explicit temp slots and ABI-specific address adjustments.

## `sources/llvm-project/clang/test/CIR/CodeGen/try-no-throwing-calls.cpp`
Purpose: regression test for `TryOp` flattening when a `try` block contains catch handlers but no potentially throwing calls.

Important symbols/configuration: `nonThrowing() noexcept` and `test()`. The checked property is that the try-body `cir.call` and store remain in CIR/LLVM output instead of being dropped just because no unwind edge exists.

Dependencies/integration: targets the CIR flattening/lowering path rather than EH runtime behavior. The LLVM and OGCG sides both reduce to a normal `call` + `store`, confirming that EH scaffolding is optimized away without corrupting the original side effects.

Risks/study notes: the failure mode described is a crash when handler regions reference values from an inlined try body. This file is useful when studying CIR canonicalization around “degenerate EH”: syntax says `try`, CFG says plain straight-line code.

## `sources/llvm-project/clang/test/CIR/CodeGen/tune-cpu.c`
Purpose: verifies propagation of target tuning metadata from frontend flags into CIR and LLVM IR.

Important symbols/configuration: `baz(int)` compiled with `-triple i686-linux-gnu -target-cpu i686 -tune-cpu nehalem`. CIR checks function attributes `"cir.target-cpu"`, `"cir.target-features"`, and `"cir.tune-cpu"`; LLVM checks matching `"target-cpu"`, `"target-features"`, and `"tune-cpu"` attributes.

Dependencies/integration: small single-function test with no runtime dependencies; its role is build/config plumbing validation between driver/frontend options and per-function IR attributes.

Risks/study notes: useful for spotting divergences between CIR attribute naming and LLVM attribute naming. It only covers one target/feature set, so it is a narrow regression pin rather than a full target-feature matrix.

## `sources/llvm-project/clang/test/CIR/CodeGen/typedef.c`
Purpose: verifies local typedefs to anonymous structs produce stable CIR/LLVM record allocation code.

Important symbols/configuration: `local_typedef` defines `typedef struct { int a; } Struct;` and allocates `Struct s;`. CIR expects `!rec_Struct`; LLVM/OGCG expect `%struct.Struct`.

Dependencies/integration: this is a naming/type-lowering test, not a behavior test. It checks that local typedef-created record types survive into backend-visible type nodes with correct alignment and stack allocation.

Risks/study notes: the important detail is identity and naming, not field access. Good minimal reference when debugging anonymous-record typedef lowering.

## `sources/llvm-project/clang/test/CIR/CodeGen/unary-expr-or-type-trait.cpp`
Purpose: checks compile-time lowering of `sizeof` and `alignof` expressions for scalar, array, and vector/ext-vector types.

Important symbols/configuration: `foo()` covers `sizeof`; `foo2()` covers `alignof`; all checks are `cir.const #cir.int<...> : !u64i`. Cases include `bool`, `int`, `long`, `float`, `double`, fixed arrays, `vector_size(4)`, and `ext_vector_type(4)`.

Dependencies/integration: frontend constant evaluation feeds directly into CIR constants; no LLVM comparison here, only CIR text on stderr/stdout.

Risks/study notes: this file is a quick map of target-dependent layout assumptions for x86_64 Linux. The vector cases are especially useful because `vector_size` and `ext_vector_type` differ in both size and alignment expectations.

## `sources/llvm-project/clang/test/CIR/CodeGen/unary.cpp`
Purpose: large coverage test for unary operator lowering in CIR, CIR->LLVM, and classic CodeGen across integer, floating, `_Float16`, char-promotion, increment/decrement, bitwise/logical not, and vector-like promotion-sensitive cases.

Important symbols/configuration: functions `up0`, `um0`, `un0`, `inc*`, `dec*`, `fp*`, `fp16*`, `chars`, `test_logical_not`, `f16NestedUPlus`, `f16NestedUMinus`. Core CIR ops are `cir.minus`, `cir.not`, `cir.inc`, `cir.dec`, and casts such as `integral`, `floating`, `int_to_bool`, `float_to_bool`, `ptr_to_bool`, `bool_to_int`, `bool_to_float`.

Dependencies/integration: shows how CIR preserves source-level operator categories while LLVM canonicalizes to `sub`, `xor`, `fneg`, `fadd`, `icmp`, `fcmp`, `zext`, `uitofp`, `fpext`, and `fptrunc`. The file also cross-checks OGCG differences in emitted patterns.

Risks/study notes: the subtle areas are overflow flags and promotions. `char` increment/decrement intentionally avoid `nsw`; `_Float16` unary ops promote to `float` and truncate back; logical not on different source types becomes a bool conversion plus xor-not. The post-inc/post-dec tests also pin evaluation order by checking old-value capture before store-back.

## `sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.c`
Purpose: validates aggregate initialization and return of unions/records containing unions in C mode, including zero-padding behavior.

Important symbols/configuration: `vec3`, `needs_padding`, `outer`, `ret_vec3`, `ret_outer`. CIR checks field-by-field stores for designated union init and a full constant-record store for padded `struct outer`; OGCG references a materialized constant `@__const.ret_outer.o`.

Dependencies/integration: compares CIR aggregate construction against LLVM memory form (`alloca`, `getelementptr`, constant stores or `memcpy`). The main semantic point is that C mode zero-fills padding in the tested initializer form.

Risks/study notes: the C vs C++ padding difference is the reason this file exists. `ret_outer` is especially useful for ABI/layout study because it shows CIR emitting a structured constant including explicit trailing padding bytes, while OGCG prefers a constant global plus `memcpy`.

## `sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.cpp`
Purpose: companion to the C file, validating union aggregate initialization in C++ mode and highlighting different zero-initialization behavior.

Important symbols/configuration: `vec3`, `Trivial`, `ret_vec3`, `ret_trivial`. `ret_vec3` still stores explicit `x/y/z` values, but the file comment notes that C++ mode does not do the same zero-padding behavior as the C test. `ret_trivial` checks `{}` initialization of a trivial union member via store of zero to `a`.

Dependencies/integration: same CIR/LLVM/C++ CodeGen comparison style as the C file, but focused on C++ initialization semantics rather than padding via `memcpy` constants.

Risks/study notes: the contrast with `union-agg-init.c` is the main study value. Keep this pair together when reasoning about language-mode-dependent aggregate initialization.

## `sources/llvm-project/clang/test/CIR/CodeGen/union.c`
Purpose: validates CIR representation and access lowering for C unions, including incomplete unions, packed/padded layout, scalar member access, and array member access.

Important symbols/configuration: unions `U1`..`U4`, incomplete `IncompleteU`, global `p`, and functions `f1`, `f2`, `shouldGenerateUnionAccess`, `f3`, `f5`. CIR record forms encode `packed`/`padded`; member access uses `cir.get_member`, array indexing uses `cir.get_element`.

Dependencies/integration: this is a layout-plus-access test. LLVM/OGCG reduce unions to storage types of max size/alignment (`i32`, `double`, packed `{ i32, i8 }`, padded `{ i32, [4 x i8] }`) and often treat accesses as direct stores/loads at the same base address.

Risks/study notes: useful for understanding how CIR preserves all union members in type metadata even when LLVM storage collapses to one physical layout. Packed vs padded unions are the critical ABI-sensitive cases.

## `sources/llvm-project/clang/test/CIR/CodeGen/union.cpp`
Purpose: C++ union analogue of the C union access test, checking that all union members are preserved in CIR metadata and that accesses lower correctly.

Important symbols/configuration: union `U` with `bool`, `short`, `int`, `float`, `double`, and `shouldGenerateUnionAccess`. CIR checks multiple `cir.get_member` calls against the same union base; LLVM/OGCG flatten physical storage to `%union.U = type { double }`.

Dependencies/integration: mostly a type/access regression pin. Unlike the C file, it does not focus on packed/padded forms or incomplete types.

Risks/study notes: good minimal example of the distinction between logical member set in CIR and physical storage choice in LLVM. OGCG’s argument coercion/store path differs from CIR->LLVM, which is worth remembering when comparing frontend-generated IR.

## `sources/llvm-project/clang/test/CIR/CodeGen/unreachable-cycle.c`
Purpose: regression test ensuring unreachable cyclic CFG fragments are still lowered safely to LLVM.

Important symbols/configuration: `extern int x;`, `void g(void);`, function `f` with `goto end;`, label `lab:`, and dead `if (x) g();`. CIR checks presence of `cir.goto`, `cir.label`, and a surviving `cir.get_global @x`.

Dependencies/integration: the comment says the unreachable `g()` path must still be converted during CIR-to-LLVM lowering to avoid verifier errors. LLVM/OGCG both show a remaining load from `@x`, confirming dead-but-represented code is not mishandled.

Risks/study notes: this is about CFG robustness, not optimization quality. When studying CIR lowering, it marks a class of bugs where “unreachable” regions still need structurally valid IR.

## `sources/llvm-project/clang/test/CIR/CodeGen/var-arg-aggregate.c`
Purpose: validates `__builtin_va_arg` for an aggregate return type in CIR and compares lowered ABI behavior.

Important symbols/configuration: `struct Bar` and `varargs_aggregate(int count, ...)`. CIR uses `cir.va_start`, `cir.va_arg` returning `!rec_Bar`, temporary `vaarg.tmp`, `cir.copy`, and `cir.va_end`.

Dependencies/integration: depends on target `__va_list_tag` ABI and LLVM varargs intrinsics. CIR models aggregate fetch at a high level; LLVM emits `va_arg ptr ..., %struct.Bar`; OGCG exposes the ABI split between register and memory paths and copies 12 bytes with `llvm.memcpy`.

Risks/study notes: aggregate varargs are ABI-sensitive. The contrast between direct CIR `va_arg` of a record and OGCG’s explicit register/overflow handling is the main thing to study.

## `sources/llvm-project/clang/test/CIR/CodeGen/var_arg.c`
Purpose: comprehensive varargs builtin coverage for scalar `va_arg`, `stdarg_start`, `va_copy`, and a C23-style non-count first fixed parameter.

Important symbols/configuration: canonical `!rec___va_list_tag`, functions `varargs`, `stdarg_start`, `stdarg_copy`, and `varargs_new`. CIR uses `cir.va_start`, `cir.va_arg`, `cir.va_end`, and `cir.va_copy` after array-to-pointer decay of the local `__builtin_va_list`.

Dependencies/integration: compares CIR’s abstract vararg ops with LLVM intrinsic form and OGCG’s explicit SysV x86_64 ABI expansion using `gp_offset`, `overflow_arg_area`, and `reg_save_area`. `stdarg_start` checks that the frontend builtin variant maps to the same CIR/LLVM primitive.

Risks/study notes: OGCG exposes real ABI mechanics; CIR intentionally hides them. This file is a good reference for how much ABI detail the CIR layer abstracts away today.

## `sources/llvm-project/clang/test/CIR/CodeGen/variable-decomposition.cpp`
Purpose: checks structured binding lowering for a simple aggregate temporary.

Important symbols/configuration: `some_struct { int a; float b; }` and `function()` with `auto [a, b] = some_struct{1, 2.f};`. CIR materializes a private constant record, copies it into a stack slot, extracts members via `cir.get_member`, casts `int` to `float`, adds, and returns.

Dependencies/integration: LLVM/OGCG both lower the temporary aggregate materialization to `llvm.memcpy` from a private constant. The test shows CIR currently models structured bindings through normal aggregate storage and member loads, not a special decomposition IR node.

Risks/study notes: useful for seeing how decomposition declarations disappear into ordinary aggregate operations. It is also a clean example of constant aggregate materialization plus mixed-type arithmetic.

## `sources/llvm-project/clang/test/CIR/CodeGen/variable-template-specialization.cpp`
Purpose: verifies codegen for explicit variable template specializations and absence of codegen for partial specializations.

Important symbols/configuration: `template<int I> int var_template;`, explicit specializations for `<0>`, `<1>`, and `<2>` (the last as `some_struct`), plus partial specialization declarations named `partial_var_template_specialization_shouldnt_hit_codegen`. CIR checks globals `_Z12var_templateILi0EE`, `_Z12var_templateILi1EE`, `_Z12var_templateILi2EE`.

Dependencies/integration: target is `nvptx64-unknown-unknown`, but the file is mostly about template instantiation/codegen selection, not PTX-specific ABI. LLVM/OGCG both emit only the explicit specializations as globals.

Risks/study notes: the `-NOT` checks are the main regression guard. This file is valuable when debugging whether declaration-only or partial-specialization entities are being spuriously emitted.

## `sources/llvm-project/clang/test/CIR/CodeGen/vbase.cpp`
Purpose: tests CIR record layout and codegen for classes with virtual bases, including virtual dispatch, direct base calls, constructor vptr setup, and emitted vtable data.

Important symbols/configuration: `Base`, `Derived`, `DerivedFinal`, `A`, `B`, functions `f`, `g`, `ppp`, and constructor `_ZN1BC1Ev`. Key CIR ops include `cir.vtable.get_vptr`, `cir.vtable.address_point`, `cir.base_class_addr`, `cir.ptr_stride`, and explicit loads from vtable-adjustment slots.

Dependencies/integration: tied to Itanium C++ ABI concepts: vptr layout, address points, `_ZTV1B`, `_ZTI1B`, and constructor-side vtable installation. LLVM/OGCG comparisons show the same pointer arithmetic and vtable-address-point placement; the comment notes OGCG speculatively emits VTT/vtables not yet implemented in CIR.

Risks/study notes: this is ABI-heavy. The non-final `Derived` call path must compute the virtual base adjustment from the vtable, while `DerivedFinal` can use a direct base-class address. `B`’s constructor is the clearest low-level example of virtual-base-related vptr initialization.

## `sources/llvm-project/clang/test/CIR/CodeGen/vector-ext-element.cpp`
Purpose: extensive test of Clang ext-vector element/swizzle expressions in CIR, including scalar extraction, swizzle vectors, pointer bases, rvalue bases, lvalue stores through swizzles, and size-mismatched swizzle assignment.

Important symbols/configuration: typedefs `vi2`, `vi4`; functions like `element_expr_from_gl`, `element_expr_from_pointer`, `element_expr_from_rvalue_with_vec_result`, `array_subscript_expr_with_element_expr_base`, `store_src_dest_same_size`, `store_src_dest_not_same_size`, and `non_simple_base`. Core CIR ops are `cir.vec.extract`, `cir.vec.shuffle`, `cir.ptr_stride`, and ordinary vector `cir.add`.

Dependencies/integration: LLVM/OGCG lower to `extractelement`, `shufflevector`, and pointer GEPs. CIR keeps swizzle semantics explicit; for rvalue bases it materializes temporaries before extracting/shuffling, and for assignments it composes shuffle masks to merge new lanes with preserved old lanes.

Risks/study notes: the swizzle store tests are the most instructive. Same-size assignment is a straightforward rewrite; different-size assignment requires widening via poison lanes and then lane-selecting against the old destination vector. This file is a strong reference for ext-vector lvalue semantics.
