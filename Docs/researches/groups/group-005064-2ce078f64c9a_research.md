## `sources/llvm-project/clang/test/CIR/CodeGen/vector-ext.cpp`
Purpose: exhaustive CIR codegen coverage for Clang `ext_vector_type` vectors, checked against both CIR-lowered LLVM IR and the legacy Clang LLVM path (`OGCG`) on `x86_64-unknown-linux-gnu`.

Important symbols/configuration: typedefs like `vi4`, `vi6`, `uvi4`, `vf4`, `vd2`, `vh4`; globals `vec_a`..`vec_e`; functions `foo`..`foo24`, logical helpers, and `ternary_expression_with_vec_cond`. The test exercises `cir.alloca`, `cir.const_vector`, `cir.vec.create`, `cir.vec.extract`, `cir.vec.insert`, `cir.shift`, `cir.vec.cmp`, `cir.vec.shuffle`, `cir.vec.shuffle.dynamic`, `cir.cast`, `cir.vec.splat`, `cir.vec.ternary`, and volatile-free vector boolean lowering.

Dependencies/integration role: depends on `FileCheck`, `%clang_cc1`, CIR emission, CIR-to-LLVM lowering, and the LLVM vector ISA model. It acts as a semantic parity suite between ext-vector frontend semantics and CIR lowering.

Risks: this file intentionally records backend mismatches, so it is a regression surface for parity bugs. Visible examples include `undef` vs `poison` in dynamic shuffle construction, and the final vector-conditional `OGCG` path using `icmp slt` against zero while CIR/LLVM use `icmp ne` against zero. `_Float16` arithmetic is widened to `float` then truncated, so legalization changes can easily break checks.

Study notes: the file is organized by feature families: global initialization, local init forms, indexing and element assignment, unary/binary/compare ops, shuffles, builtin conversions, scalar shift splats, logical operators, `!`, `__extension__`, and vector-valued ternary selection. `ext_vector_type(3)` and `(6)` also make it useful for odd-lane alignment and non-power-of-two shuffle behavior.

## `sources/llvm-project/clang/test/CIR/CodeGen/vector.cpp`
Purpose: the same broad vector codegen matrix as `vector-ext.cpp`, but for GNU-style `vector_size` types instead of `ext_vector_type`.

Important symbols/configuration: typedefs `vus2`, `vi4`, `vi6`, `uvi4`, `vf4`, `vd2`, `vll2`, `vh4`; globals `vec_a`, `b`, `c`, `d`; functions `foo`..`foo27`, logical helpers, and `ternary_expression_with_vec_cond`. Coverage includes fixed-width vector globals, aggregate/scalar/zero init, parameter passing, element extract/insert, arithmetic/bitwise ops, signed vs unsigned shifts, float compares, shuffles, `__builtin_convertvector`, `__builtin_vectorelements`, logical ops, half-precision widening, and vector ternaries.

Dependencies/integration role: same three-way check structure as the ext-vector test. It validates that CIR preserves Clang vector semantics for ABI-relevant `vector_size` types and maps them to stable LLVM vector operations.

Risks: this file also encodes known representation differences between CIR-lowered LLVM and OGCG, especially `undef` vs `poison` in dynamic shuffle construction. Since `vector_size` is ABI-facing, layout/alignment regressions on `<6 x i32>`, `<4 x half>`, and comparison result materialization (`sext <4 x i1> -> <4 x i32>`) are high-signal failure points.

Study notes: compare this file directly with `vector-ext.cpp` to isolate frontend-type spelling effects; most expected IR is intentionally parallel. Added cases `foo20`/`foo21`/`foo22`/`foo23` make ternary and shuffle semantics slightly clearer here than in the ext-vector variant.

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-destructor-calls.cpp`
Purpose: checks CIR handling of C++ destructor variants and vtable-driven deletion semantics on `aarch64-none-linux-android21` under `-std=c++20 -mconstructor-aliases -O0`.

Important symbols/configuration: classes `A`, `B`, `C`, `D`, `Member`, plus namespace `PR12798`. Key ABI names are the Itanium destructor variants `D0`/`D1`/`D2`. The test expects CIR aliases for complete destructors when there are no virtual bases, explicit base-class destruction order, deleting destructors calling `_ZdlPvm`, and a pure-virtual deleting destructor path lowering to `cir.trap` / `llvm.trap`.

Dependencies/integration role: depends on Itanium C++ ABI naming and Clang CIR C++ ABI lowering. It verifies that CIR models destructor aliasing, base adjustment (`cir.base_class_addr`), member destruction, qualified non-virtual destructor calls in templates, and pure virtual deletion behavior.

Risks: the header comments document current limitations: no proper LLVM IR dialect support for function-pointer globals, and TODO/FIXME notes around alias emission and `unnamed_addr`. This is a fragile ABI test because small linkage or alias policy changes will rewrite many checks.

Study notes: `B::~B()` and `C::~C()` are empty in source; the interesting behavior is synthesized by ABI lowering. `PR12798::f` is a focused regression test ensuring `p->A::~A()` remains a qualified base destructor call through template instantiation.

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-fn-calls-eh.cpp`
Purpose: validates virtual member call lowering when the call is inside a cleanup scope and exceptions are enabled (`-fcxx-exceptions -fexceptions`).

Important symbols/configuration: `struct B { ~B(); virtual void f(char); };` and `call_virtual_fn_in_cleanup_scope()`. The file checks raw CIR cleanup regions, flattened CIR CFG via `cir-opt --cir-flatten-cfg`, CIR `try_call`/EH tokens/cleanup tokens, and final LLVM `invoke` + `landingpad` lowering.

Dependencies/integration role: integrates CIR exception modeling with destructor cleanup emission and virtual call sites. It ensures the same source statement produces normal destruction on the fallthrough path and destruction plus `resume` on the unwind path.

Risks: EH CFG shape is sensitive to optimizer and lowering refactors. The flattened CIR form is particularly valuable but brittle because block structure, token threading, and cleanup boundaries are all explicit in checks.

Study notes: the direct CIR expectation still shows a source-like `cir.cleanup.scope`; the `CIR-FLAT` block is the most useful one for understanding actual control-flow lowering. Compare this file with the non-EH sibling `virtual-function-calls.cpp` to separate plain cleanup lowering from unwind-aware lowering.

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-function-calls.cpp`
Purpose: baseline CIR coverage for vtable emission, constructor vptr initialization, direct virtual dispatch, and cleanup-scoped virtual calls without EH.

Important symbols/configuration: `struct A` with constructor and virtual `f(char)`, `struct B` with destructor and virtual `f(char)`, functions `f1` and `call_virtual_fn_in_cleanup_scope`. The constructor test checks `cir.vtable.address_point` and `cir.vtable.get_vptr`; virtual call tests check `cir.vtable.get_virtual_fn_addr` followed by indirect `cir.call`.

Dependencies/integration role: this is a core CIR C++ ABI smoke test for object model lowering. It bridges record metadata (`!cir.vptr`), private vtable globals, constructor initialization, and indirect call sequence generation.

Risks: address-point math is ABI-sensitive; the notes already call out that CIR and OGCG use equivalent but structurally different GEPs. If vtable layout, `inrange` GEP formation, or cleanup-scope lowering changes, this test will move quickly.

Study notes: `A::A()` is empty in source solely to force constructor emission and make the vptr store observable. `f1` is the cleanest minimal example of CIR virtual dispatch mechanics.

## `sources/llvm-project/clang/test/CIR/CodeGen/vla-pointer-arith.c`
Purpose: targeted test for pointer arithmetic on pointers-to-VLA types.

Important symbols/configuration: `test_vla_ptr_add`, `test_vla_ptr_inc`, `test_vla_ptr_dec`. CIR computes the runtime row width from `n`, scales the index, and uses `cir.ptr_stride`; LLVM/OGCG lower that to `getelementptr` on the flattened element type with runtime-scaled offsets.

Dependencies/integration role: depends on correct VLA size materialization and pointer arithmetic lowering. It is a narrow regression suite for the interaction between type-based VLA semantics and element-wise pointer math.

Risks: signedness handling is explicit and easy to regress. Addition/inc use unsigned VLA sizes; decrement converts to signed and negates before `cir.ptr_stride`. Any change to cast policy or VLA pointer representation will alter these checks.

Study notes: the key semantic point is that `int (*p)[n]` arithmetic is lowered as scaling by `n` elements, not by a compile-time array type. `test_vla_ptr_dec` is the best example of CIR preserving negative stride explicitly.

## `sources/llvm-project/clang/test/CIR/CodeGen/vla.c`
Purpose: broad CIR coverage for VLA allocation, cleanup, indexing, compound literals, parameter lowering, and complex-element VLAs.

Important symbols/configuration: functions `f0`..`f5`, `vla_subscript_expr`, `vla_param_2d`, and `complex_vla_cast`. Common patterns are `cir.stacksave`, dynamic `cir.alloca`, `cir.stackrestore`, size casts to `!u64i`, nested scope cleanups, and `cir.ptr_stride` for element/row addressing.

Dependencies/integration role: this is the main VLA lowering regression suite. It covers single- and multi-dimensional VLAs, VLA lifetimes inside loops, reading from VLA elements, VLA-typed parameter flattening, and casts involving `_Complex float` VLA typedefs.

Risks: visible divergences exist between CIR and OGCG integer-extension choices: CIR/LLVM often use signed extension from `int`, while OGCG checks frequently show `zext` plus separate debug-only `VLA_EXPR*` temporaries. Cleanup placement inside loops and stackrestore ordering are also fragile; the source even leaves one loop-break case disabled due to unrelated cleanup bugs.

Study notes: `f3` is the richest control-flow case because it nests per-iteration VLA lifetime inside a while loop. `vla_param_2d` shows that CIR lowers a VLA parameter as a flat pointer plus explicit row-stride math rather than preserving a first-class multidimensional array type.

## `sources/llvm-project/clang/test/CIR/CodeGen/volatile.cpp`
Purpose: verifies that volatile semantics survive through CIR for loads, stores, field accesses, bitfields, and volatile-qualified member functions.

Important symbols/configuration: `test_load`, `test_store`, `Foo` with volatile fields and a volatile bitfield `z:4`, field load/store helpers, and `struct A` with volatile-qualified `set_x`/`get_x`. CIR checks focus on `cir.load volatile`, `cir.store volatile`, `cir.get_member`, `cir.get_bitfield ... {is_volatile}`, and `cir.set_bitfield ... {is_volatile}`.

Dependencies/integration role: ties CIR memory-effect qualifiers to LLVM volatile memory ops and bitfield extraction/update sequences. It is important for ABI-visible object access semantics and optimizer barriers.

Risks: bitfield lowering is the sharp edge here because volatility must apply to the underlying byte load/store, not just the high-level field access. Any refactor of member-address or bitfield helpers can silently drop `volatile` and would be caught here.

Study notes: `test_load_field1` and `test_load_field2` intentionally prove both propagation directions: volatile through the pointer type and volatile from the field declaration itself. The member functions show that a `volatile this` qualifier effectively forces volatile access to ordinary field `x`.

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-emission.cpp`
Purpose: checks that defining a key function causes CIR to emit the class vtable, even with `-fno-rtti`.

Important symbols/configuration: `struct S { virtual void key(); virtual void nonKey() {} };`, out-of-line `S::key()`, and the emitted `_ZTV1S`. CIR expects a `#cir.vtable` constant with two null slots followed by `key` and `nonKey`; OGCG/LLVM check corresponding global constant layout.

Dependencies/integration role: this is a focused vtable-emission/linkage test. It also verifies that a vtable reference causes emission of the inline virtual `nonKey` body (`linkonce_odr` in CIR).

Risks: the test is explicitly staged around `-fno-rtti` to avoid unimplemented RTTI handling, so it will need revision once RTTI support lands. Even spelling changes to vtable record types or linkage attributes will affect the check shape.

Study notes: the file is small but important: it isolates “key function defined in this TU” from other C++ ABI concerns. The two leading null entries are part of the Itanium layout being modeled here in the no-RTTI configuration.

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-linkage-explicit-instantiation.cpp`
Purpose: validates vtable linkage decisions for templates with `extern template` declarations.

Important symbols/configuration: templates `Base<T>` and `KeyBase<T>`, explicit `extern template class Base<int>;` and `extern template class KeyBase<int>;`, plus `use`, `make_base`, and `use_key`. Checks assert external CIR/LLVM/OGCG vtable globals for both `_ZTV4BaseIiE` and `_ZTV7KeyBaseIiE`, and that `use` still performs virtual dispatch through the vtable helpers.

Dependencies/integration role: this is a template-instantiation/linkage policy test, not a vtable-layout test. It ensures CIR respects external instantiation boundaries while still lowering virtual use sites correctly.

Risks: `make_base()` deliberately constructs `Base<int>` in this TU, so the comments matter: emission pressure from construction must not override the `extern template` linkage choice recorded here. Key-function logic for `KeyBase<int>` is another sensitive point because the destructor is templated and out-of-line.

Study notes: the contrast between `Base` “no key function” and `KeyBase` “out-of-line virtual destructor key function” is the main teaching value. Both still resolve to external vtable linkage in this TU, but for different visible reasons.

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-null-func-ptr.cpp`
Purpose: checks CIR vtable constant emission for Itanium ABI cases where a vtable slot holds a null function pointer, including construction vtables.

Important symbols/configuration: diamond-like hierarchy `A`, `B : virtual A`, `C : virtual A`, `D : B, C`; `D::d()`. The file uses `-mmlir -mlir-print-ir-before=cir-cxxabi-lowering` and checks `_ZTV1D`, `_ZTC1D0_1B`, and `_ZTC1D16_1C` before and after lowering. Visible constant contents include null pointers, RTTI globals, thunk offsets encoded as integer-to-pointer constants, and `A::f` / `D::d` function pointers.

Dependencies/integration role: this is a specialized ABI-layout test for vtable and construction-vtable constants in complex inheritance. It ensures CIR can represent null function slots and non-function pointer entries in a single vtable object.

Risks: extremely layout-sensitive. Offsets like `-16` and `16`, sub-vtable partitioning, and null-slot placement are all ABI-canonical details; any inheritance-layout or constant-emission refactor will affect it.

Study notes: the “before=cir-cxxabi-lowering” run line matters because the test is partly about preserving these constants through the lowering pipeline, not just final LLVM IR equivalence.

## `sources/llvm-project/clang/test/CIR/CodeGen/vtable-nyi-nonconvertible-functype.cpp`
Purpose: covers a currently tricky vtable-emission case where virtual function signatures involve incomplete, non-convertible types in return or parameter position.

Important symbols/configuration: incomplete `Ret1` and `Param2`; classes `S1` and `S2` with virtual `badReturn()` and `badParam(Param2)`. CIR still emits `_ZTV2S1` and `_ZTV2S2` with function entries pointing at those methods, and declares the methods with CIR record types `!rec_Ret1` / `!rec_Param2`. LLVM checks intentionally split between CIR-lowered LLVM (`LLVMCIR`) and OGCG.

Dependencies/integration role: this file verifies that CIR can keep vtable constants well-typed enough for emission even when OGCG falls back to opaque or less-typed declarations. It is an ABI-constant test plus a declaration-lowering test.

Risks: the filename marks this area as “NYI”; it is likely under active transition. The contrast between CIR’s typed private declarations and OGCG’s looser `declare void ...` forms shows that backend compatibility here is delicate.

Study notes: `S1::key()` and `S2::key()` exist only to force vtable emission. The interesting part is not call lowering, but that the vtable can legally name methods whose full lowered LLVM function types are awkward because the source types are incomplete.
