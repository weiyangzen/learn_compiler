## `sources/llvm-project/clang/test/CodeGenCXX/builtin-constant-p.cpp`
- Purpose: regression test for `__builtin_constant_p` in C++ CodeGen, especially non-scalar arguments, GNU statement expressions, and cases with nominal side effects.
- Key pieces: `is_constant<T>`, wrapper type `numeric<T>`, `with_dtor`, `do_not_call`, and `bcp*` functions; dual RUN lines also exercise `-fexperimental-new-constant-interpreter`.
- Integration / risks / study notes: verifies CodeGen folds to constants without emitting destructor calls or VLA-bound side effects; brittle around `CHECK-NOT` expectations and exact `ret i1 false` lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-dump-struct.cpp`
- Purpose: checks IR generation for `__builtin_dump_struct` over bases, members, private fields, and formatting callbacks.
- Key pieces: layout types `A`, `B`, `X`, `C`, variadic `format`, side-effect function `f()`, and entry points `g(C&)` / `h(X&)`; many `CHECK-DAG` constants validate emitted format strings.
- Integration / risks / study notes: ensures field traversal, base adjustment, and callback sequencing are correct; highly layout-sensitive because checks hard-code GEP indices, null-adjust branches, and string emission order.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-get-vtable-pointer.cpp`
- Purpose: exhaustive CodeGen coverage for `__builtin_get_vtable_pointer` across plain, multiple, and virtual inheritance, plus Apple pointer-authentication modes.
- Key pieces: namespace `test1`, hierarchy `A/B/Z/C/D/E`, helper `same_type`, accessors `a/b/c/...`, array tests, and `test()`; RUN matrix covers unauthenticated, type-discriminated, address-discriminated, and combined ptrauth.
- Integration / risks / study notes: validates pointer adjustment, virtual-base offset reads, TBAA on vptr loads, and insertion of `llvm.ptrauth.auth` / `llvm.ptrauth.blend`; brittle to ABI offsets (`8`, `-32`), discriminator `48388`, and target-specific IR details.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-invoke.cpp`
- Purpose: tests lowering of `__builtin_invoke` for ordinary functions, functors, builtin-recognized libc calls, and member-function pointers.
- Key pieces: `call1`, `call_memptr`, `Callable`, and `std::reference_wrapper`; `memcpy` is declared as C linkage to check folding to `llvm.memcpy`.
- Integration / risks / study notes: confirms direct-call emission and member-pointer dispatch CFG shape; the member-pointer check is sensitive to virtual/nonvirtual lowering structure even though this specific member is nonvirtual.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-is-constant-evaluated.cpp`
- Purpose: broad semantic regression test for `__builtin_is_constant_evaluated` / `std::is_constant_evaluated` in functions, globals, arrays, new-expressions, references, IR folding, and destructor contexts.
- Key pieces: `f()`, `foo()`, globals `p/p2/q/b/c/a/ir`, array/new tests, `DestructorBCE`, and `test_dtor_bce_*`; `CONSTINIT` uses `require_constant_initialization`.
- Integration / risks / study notes: checks constant vs dynamic initialization boundaries, VLA/static allocation choices, and when destructor code should exist at all; brittle because it depends on exact ctor/dtor elision and global-init lowering decisions.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-launder.cpp`
- Purpose: verifies when `__builtin_launder` is a plain identity and when it lowers to `llvm.launder.invariant.group`.
- Key pieces: positive cases with polymorphic / virtual-base / virtual-member-containing types, negative cases with plain structs, references, recursion, arrays, and template wrappers like `WithMember` / `WithBase`.
- Integration / risks / study notes: dual RUN lines distinguish strict-vtable mode from non-strict mode; important study point is that Clang only launders when LLVM actually models useful invariants, leaving several standard-theoretic cases intentionally as no-ops.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-operator-new-delete.cpp`
- Purpose: tests builtin allocation/deallocation expressions `__builtin_operator_new` / `__builtin_operator_delete` and their selected overload attributes.
- Key pieces: replaceable global `operator new/delete` declarations, template overload to stress overload resolution, `std::align_val_t`, `std::nothrow_t`, and tests for basic, aligned, and sized delete paths.
- Integration / risks / study notes: ensures builtins still hit replaceable operators, preserve `noalias`/`builtin`/`nobuiltin` attributes, and respect `-faligned-allocation` / `-fsized-deallocation`; brittle to mangled operator names and attribute spelling.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-source-location.cpp`
- Purpose: validates `__builtin_source_location` and related source-location builtins across globals, locals, default arguments, constructors, aggregates, templates, constexpr init, and path remapping.
- Key pieces: custom `std::source_location` with required `__impl` layout, many `#line` directives, `SL::current`, `bad_current`, `TestInit*` structs, and `test_template`.
- Integration / risks / study notes: checks whether Clang synthesizes the right `__impl` constants at the right call sites and preserves filename remapping; extremely brittle because line numbers, file strings, function-name strings, and constexpr-vs-runtime initialization all matter.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-stackaddress.cpp`
- Purpose: smoke test for `__builtin_stack_address` lowering.
- Key pieces: `S::a()` and lambda-based `two()` both return the builtin result; checks use `llvm-cxxfilt` to match demangled names.
- Integration / risks / study notes: verifies the builtin maps to `llvm.stackaddress.p0` both in a member function and inside a closure call operator; low risk, mostly guarding intrinsic plumbing.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-std-move.cpp`
- Purpose: tests frontend recognition of `std::move`-family builtins without emitting calls to library templates in normal use.
- Key pieces: custom `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `as_const`, global reference initializers, runtime `test(T&)`, address-taking in `use_address`, and a non-builtin overload `move(U,U,T)`.
- Integration / risks / study notes: confirms constant initialization and runtime forwarding both collapse to reference casts, while taking the function address still forces instantiation and emission; main risk is accidental overmatching or undermatching of recognized standard names.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin_FUNCTION.cpp`
- Purpose: checks `__builtin_FUNCTION()` behavior in globals, functions, default arguments, and template-dependent contexts.
- Key pieces: `test_default_arg`, `global/global_two/global_three`, `test_func_one/two`, `do_default_arg_test`, and template `use_decltype_template`.
- Integration / risks / study notes: verifies empty string at global scope, proper function-name strings in function scope, and `const char*` type in `decltype`; brittle to exact emitted strings and mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/builtin_LINE.cpp`
- Purpose: validates `__builtin_LINE()` capture points in globals, constexpr/non-constexpr defaults, in-class member initializers, constructors, and ordinary calls.
- Key pieces: `get_line*`, `InClassInit` constructors with tags `Tag1..Tag4`, `get_line_test`, and array initializer `foo()`.
- Integration / risks / study notes: main study point is evaluation-site sensitivity, especially through nested default arguments and default member initializers; very brittle because exact line numbers are part of the oracle.

## `sources/llvm-project/clang/test/CodeGenCXX/builtins-arm-exclusive.cpp`
- Purpose: ensures ARM/AArch64 exclusive access builtins lower to the correct target intrinsics.
- Key pieces: `__builtin_arm_ldrex`, `__builtin_arm_strex`, and ARM-only `__builtin_arm_ldrexd` / `__builtin_arm_strexd`; globals `b` and `c`.
- Integration / risks / study notes: validates target split between `llvm.arm.*` and `llvm.aarch64.*`, including 64-bit pair packing/unpacking on 32-bit ARM; target-specific and ABI-sensitive.

## `sources/llvm-project/clang/test/CodeGenCXX/builtins-eh-wasm.cpp`
- Purpose: checks WebAssembly exception-handling builtins inside `try` regions use EH-aware call lowering.
- Key pieces: `throw_in_try` uses `__builtin_wasm_throw`, `rethrow_in_try` uses `__builtin_wasm_rethrow`; RUN line enables wasm EH features explicitly.
- Integration / risks / study notes: asserts `invoke` to `llvm.wasm.throw` / `llvm.wasm.rethrow` rather than plain calls; tightly coupled to wasm target-feature configuration.

## `sources/llvm-project/clang/test/CodeGenCXX/builtins-systemz-zvector.cpp`
- Purpose: regression test for constexpr scalar-to-zvector conversions using correct element widths.
- Key pieces: `testInts(vector int)` and `testFloats(vector double)`, with several constexpr initializers cast from integer and floating scalar literals; result consumed via vector compare indexing.
- Integration / risks / study notes: guards against malformed constant vector element typing, which previously produced wrong-width IR constants; target-specific to SystemZ zvector support.

## `sources/llvm-project/clang/test/CodeGenCXX/builtins.cpp`
- Purpose: mixed regression bucket for builtin lookup, constant folding, generic builtins, and namespace / linkage edge cases.
- Key pieces: namespaced `__builtin_fabs*`, builtin `abs`, `addressof` variants, `__builtin_char_memchr`, `__builtin_sadd_overflow`, `__builtin_structured_binding_size`, `__builtin_bswapg`, and `__builtin_bitreverseg` on ordinary and `_BitInt` types.
- Integration / risks / study notes: verifies recognized builtins still work through odd declarations and that generic byte-swap / bit-reverse lower to the right LLVM intrinsics by width; broad coverage means changes can fail many unrelated checks.

## `sources/llvm-project/clang/test/CodeGenCXX/c-linkage.cpp`
- Purpose: exercises C linkage mixed with C++ constructs.
- Key pieces: `extern "C"` namespace `N` with virtual method definition `X::f`, overloaded internal `test2_f`, `test2_use`, and `operator==` inside `extern "C"`.
- Integration / risks / study notes: checks that language linkage does not erase required C++ mangling for methods, overloads, and operators; useful for studying where C linkage stops applying.

## `sources/llvm-project/clang/test/CodeGenCXX/c99-variable-length-array.cpp`
- Purpose: tests C++ CodeGen for VLAs with object lifetimes and a past crash in templated multidimensional VLAs.
- Key pieces: `f(int argc, const char* argv[])` with `X`, VLA `argv2`, and `Y`; namespace `PR11744` template `f<T>(int)`.
- Integration / risks / study notes: verifies `llvm.stacksave/stackrestore` cleanup order relative to destructors and ensures no use-after-free-style crash in the template case; cleanup sequencing is the critical risk.

## `sources/llvm-project/clang/test/CodeGenCXX/call-arg-zero-temp.cpp`
- Purpose: assembly-level regression for passing a zero-initialized temporary aggregate by value.
- Key pieces: POD `obj`, `foo(obj)`, `main()` calling `foo(obj())`; dual RUN lines cover LP64 and LP32 Darwin.
- Integration / risks / study notes: only checks the call survives with the right symbol name, so it is a narrow ABI smoke test rather than full calling-convention validation.

## `sources/llvm-project/clang/test/CodeGenCXX/call-conv-thru-alias.cpp`
- Purpose: verifies destructor aliases preserve Windows `thiscall` ABI and static-destruction registration.
- Key pieces: `Base` / `Derived` virtual destructors, `Derived::inst`, alias expectations for `"??1Derived@@UAE@XZ"`, and generated init/fini helpers.
- Integration / risks / study notes: important for alias-based constructor/destructor emission on i686 Windows; failure mode is ABI breakage via wrong calling convention on aliased destructors.

## `sources/llvm-project/clang/test/CodeGenCXX/call-with-static-chain.cpp`
- Purpose: tests `__builtin_call_with_static_chain` on several return/ABI forms.
- Key pieces: extern C functions `f1..f4`, structs `A/B`, `_Complex float`, reference return, and `test()`; both 32-bit and 64-bit are checked.
- Integration / risks / study notes: validates injection of the hidden `nest` argument without disturbing scalar, `sret`, complex, or reference returns; strongly ABI-dependent.

## `sources/llvm-project/clang/test/CodeGenCXX/captured-statements.cpp`
- Purpose: validates code generation for `#pragma clang __debug captured`, including helpers, capture records, template instantiations, and debug info.
- Key pieces: `TestClass::MemberFunc`, `test1..4`, templated `template_capture_var`, `Val`, `template_capture_lambda`, and `test_captured_linkage`; checks also cover artificial DI locals `this` and `__context`.
- Integration / risks / study notes: confirms Clang builds synthetic helper functions and capture structs correctly, handles static local guards, and preserves linkage semantics; brittle to helper naming, DI emission, and capture-layout details.

## `sources/llvm-project/clang/test/CodeGenCXX/cast-conversion.cpp`
- Purpose: checks that C-style, functional, and `static_cast` syntax all trigger the same user-defined conversion chain.
- Key pieces: `A(int)`, `B(A)`, and `main()` with `(B)10`, `B(10)`, and `static_cast<B>(10)`.
- Integration / risks / study notes: simple constructor-sequence regression; low complexity and low brittleness beyond ctor call ordering.

## `sources/llvm-project/clang/test/CodeGenCXX/cast-to-ref-bool.cpp`
- Purpose: regression for reading a `bool` through a casted lvalue reference.
- Key pieces: `main(int,char**)` forms `bool b = (bool &)argv[argc][1];`.
- Integration / risks / study notes: ensures CodeGen normalizes the loaded byte with `icmp ne 0` instead of treating raw memory as already-valid bool; useful study note for bool representation handling.

## `sources/llvm-project/clang/test/CodeGenCXX/castexpr-basepathsize-threshold.cpp`
- Purpose: compile-only stress case ensuring deep template-instantiation paths do not crash `CastExpr` handling.
- Key pieces: recursive template `d`, `g::h`, member `i::f`, and `i::j()` taking `const void *k{f.f};`.
- Integration / risks / study notes: no FileCheck oracle beyond successful compilation; this is a non-crash regression near the frontend’s recursive-template depth threshold.

## `sources/llvm-project/clang/test/CodeGenCXX/casts.cpp`
- Purpose: small regression around `reinterpret_cast` to self-reference and mutation through that reference.
- Key pieces: `PR5248::A`, `copyFrom`, `addRef`, assignment operator, and `test(PR5248::A*)`.
- Integration / risks / study notes: mostly guards against bad lvalue/reference handling during cast lowering; minimal dependencies.

## `sources/llvm-project/clang/test/CodeGenCXX/catch-implicit-integer-sign-changes-true-negatives.cpp`
- Purpose: UBSan regression suite for sign-change cases that should not be instrumented.
- Key pieces: `no_sanitize`-annotated functions `ignorelist_*`, explicit cast variants, functional casts, and `static_cast` variants inside `extern "C"`.
- Integration / risks / study notes: verifies sanitizer filtering honors `integer`, `implicit-conversion`, and exact `implicit-integer-sign-change` categories, while explicit casts remain true negatives; main risk is accidental sanitizer over-instrumentation.

## `sources/llvm-project/clang/test/CodeGenCXX/catch-implicit-integer-truncations.cpp`
- Purpose: UBSan regression for implicit truncation instrumentation, especially around nearby explicit casts.
- Key pieces: `explicit_cast_interference0/1`, explicit cast families to `unsigned/signed char`, typedef-based functional casts, `static_cast` versions, and template `b` used in `false_positive_with_MaterializeTemporaryExpr`.
- Integration / risks / study notes: checks that only the implicit conversion site is instrumented and that explicit casts suppress diagnostics even through `MaterializeTemporaryExpr`; the AST shape is the fragile part.

## `sources/llvm-project/clang/test/CodeGenCXX/catch-nullptr-and-nonzero-offset-in-offsetof-idiom.cpp`
- Purpose: regression that null-member-address `offsetof` idioms fold to constants and do not trip pointer-overflow instrumentation.
- Key pieces: `S`, `T`, `Empty`, several `get_offset_*` variants using `nullptr`, integer zero, `void*`, `std::nullptr_t`, constexpr-null pointer, and `__builtin_offsetof`.
- Integration / risks / study notes: validates special handling for common offset idioms, nested member access, and `[[no_unique_address]]` zero-storage members; hard-coded offsets reflect visible layout only.

## `sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior.cpp`
- Purpose: large CodeGen regression matrix for UBSan/CFI-related undefined-behavior checks in C++.
- Key pieces: `reference_binding`, `member_access`, shifts, missing return, invalid bool/enum loads, downcasts, array/vector/string bounds, function sanitizer, virtual-base object-size checks, various CFI-adjacent cases, nothrow/throwing `new`, lambda `this` alignment, and `CopyValueRepresentation` cases.
- Integration / risks / study notes: this file is a core integration test for emitted checks, handler selection, cache-based vptr validation, alignment/objectsize logic, and suppression rules; very brittle to IR structure, handler names, target bit-width, and hash constants.

## `sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior2.cpp`
- Purpose: focused UBSan regression ensuring optional-bool logic does not lower through a problematic `select`.
- Key pieces: `GetOptionalBool(bool*)` and `GetBool(bool)`.
- Integration / risks / study notes: tiny but useful to study how sanitizer-friendly control flow can constrain scalar lowering choices.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-cast.cpp`
- Purpose: tests CFI instrumentation for derived casts and unrelated casts, with strictness-sensitive metadata selection.
- Key pieces: hierarchy `A/B/C`, derived-cast functions `abp/abr/abrr`, unrelated-cast functions `vbp/vbr/vbrr`, and non-strict vs strict `vcp/bcp/bcp_call`.
- Integration / risks / study notes: verifies `llvm.type.test` metadata names and trap CFGs; key study point is that non-strict unrelated-cast checks may target a layout-compatible base type rather than the exact destination type.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-cross-dso.cpp`
- Purpose: validates cross-DSO CFI-vcall lowering on Itanium and MSVC ABIs.
- Key pieces: `A`, `caller(A*)`, anonymous-namespace `B`, and `g()`; checks for `llvm.type.test`, `__cfi_slowpath_diag`, and absence of bitset entry for anonymous `B`.
- Integration / risks / study notes: ensures public slowpath-based CFI works across DSOs and does not incorrectly expose local types; target-specific hash constants and vtable metadata are fragile.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-icall-noexcept.cpp`
- Purpose: verifies CFI-icall type metadata canonicalizes away `noexcept`.
- Key pieces: single function `f() noexcept` and its emitted `!type` metadata.
- Integration / risks / study notes: small but important ABI/canonicalization check; a mismatch would fragment identical function types across CFI.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-icall.cpp`
- Purpose: tests CFI-icall metadata generation for functions whose parameter types have internal linkage.
- Key pieces: anonymous-namespace `S`, internal `f(S)`, `g()` assigning it to a function pointer, and distinct unnamed metadata nodes.
- Integration / risks / study notes: confirms Clang does not require externally stable mangled names for hidden types and instead uses unnamed metadata nodes; this is mainly about metadata identity.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ignorelist.cpp`
- Purpose: checks sanitizer ignorelist matching for `cfi-vcall` and umbrella `cfi` sections.
- Key pieces: `S1`, `std::S2`, `s1f`, `s2f`, and RUN lines that synthesize ignorelist files.
- Integration / risks / study notes: verifies type-pattern `std::*` suppresses checks only for the intended CFI categories; useful study note for ignorelist scoping behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-incomplete.cpp`
- Purpose: tests CFI member-function-call checks when the class type is incomplete.
- Key pieces: forward declaration `struct S;` and `f(S*, void (S::*)())`.
- Integration / risks / study notes: confirms only the member-function-pointer type test is emitted, not object-type checks requiring a full class definition.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-nomerge.cpp`
- Purpose: compares unmerged and merged trap generation for repeated CFI-mfcall checks.
- Key pieces: `B1/B2/B3/S`, member-pointer call function `f`, and RUN lines toggling `-fsanitize-merge=cfi-mfcall`.
- Integration / risks / study notes: shows how the frontend/IR builder may deduplicate identical trap blocks under optimization without changing check semantics; very CFG-structure-sensitive.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall.cpp`
- Purpose: baseline CFI member-function-call instrumentation test, including hidden/default visibility and whole-program-vtables behavior.
- Key pieces: `B1/B2/B3/S` and `f(S*, void (S::*)())`; checks distinguish virtual member-pointer tests from nonvirtual metadata for bases `B1` and `B2`.
- Integration / risks / study notes: ensures correct use of `llvm.type.test` vs `llvm.public.type.test` and proper metadata names for both virtual and nonvirtual member pointers; visibility is the main integration switch.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-rtti.cpp`
- Purpose: MSVC-specific check for RTTI-related offset metadata used by CFI-vcall.
- Key pieces: `A` with out-of-line constructor; RUN lines compare normal RTTI data and `-fno-rtti-data`.
- Integration / risks / study notes: verifies metadata offset changes from nonzero to zero when RTTI data is suppressed; tightly tied to MS ABI representation.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-derived-cast.cpp`
- Purpose: tests MSVC CFI-derived-cast through a virtual base in templated code.
- Key pieces: abstract `foo`, template `bar<T> : virtual foo`, `baz : bar<baz>`, and `bar<T>::f()` performing `static_cast<T&>(*this)`.
- Integration / risks / study notes: checks that CodeGen performs vbtable/vbase-offset loads before the `llvm.type.test`; this is a good study case for MSVC virtual-base adjustment.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-nvcall.cpp`
- Purpose: MSVC CFI-nvcall test where a nonvirtual call is made through a type with a virtual base.
- Key pieces: `foo`, template `bar<T>`, `baz`, and `f(baz*) { z->g(); }`.
- Integration / risks / study notes: validates the same virtual-base address-adjustment machinery used before the type test on a nonvirtual member call; MS ABI details dominate the risk.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-multiple-inheritance.cpp`
- Purpose: regression for CFI-nvcall with multiple inheritance and secondary-base calls.
- Key pieces: interfaces `A1`, `A2`, concrete `B`, and `foo()` calling `static_cast<A2*>(&b)->f2()`.
- Integration / risks / study notes: ensures the check uses the complete-object vtable/type metadata rather than getting confused by the secondary base; failure here would indicate bad subobject selection.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-nvcall.cpp`
- Purpose: tests nonvirtual-call CFI with strict and non-strict cast rules.
- Key pieces: `A`, derived types `B` and `C`, and entry points `bg(B*)` / `cg(C*)`.
- Integration / risks / study notes: demonstrates the non-strict rule permitting layout-compatible base metadata for `C::g`, while strict mode requires exact type `C`; metadata choice is the core behavior under test.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-speculative-vtable.cpp`
- Purpose: ensures speculative `available_externally` vtables do not get CFI bitset entries.
- Key pieces: class `A` with out-of-line destructor and global `A a`.
- Integration / risks / study notes: narrow LTO/optimization regression preventing stale or misleading type metadata for speculative definitions.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-stats.cpp`
- Purpose: validates `-fsanitize-stats` instrumentation for several CFI categories.
- Key pieces: stats global, ctor calling `__sanitizer_stat_init`, hierarchy `A/B`, and entry points `vcall`, `nvcall`, `dcast`, `ucast`, `icall`.
- Integration / risks / study notes: checks each CFI mode reports a distinct slot/index through `__sanitizer_stat_report`; the magic constants and table layout are intentionally part of the contract here.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-check-after-args.cpp`
- Purpose: regression ensuring vcall CFI check happens after evaluation of call arguments.
- Key pieces: `A::f(int)`, side-effectful `g()`, and `f(A*) { a->f(g()); }`.
- Integration / risks / study notes: this is an order-of-evaluation test; changing check placement could incorrectly suppress side effects or alter observable behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-no-trap.cpp`
- Purpose: distinguishes full CFI-vcall instrumentation from whole-program-vtables-only assumptions.
- Key pieces: `S1` and `s1f(S1*)`; RUN lines toggle `-fsanitize=cfi-vcall`.
- Integration / risks / study notes: with CFI enabled, real checking remains; with only WPD/WPV, the frontend should emit `llvm.assume(llvm.type.test(...))` instead. Good study file for optimization-only type assumptions.

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-trap-recover-runtime.cpp`
- Purpose: comprehensive runtime-mode matrix for CFI-vcall handlers.
- Key pieces: `S1`, `s1f(S1*)`, and RUN variants for trap, abort, recover, minimal runtime, and preserve-all-regs minimal runtime.
- Integration / risks / study notes: validates whether Clang uses `llvm.type.checked.load` vs `llvm.type.test`, which handler symbol it calls, and whether control flow traps, aborts, or recovers; highly brittle but very valuable for runtime integration coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/char8_t.cpp`
- Purpose: ABI/mangling regression for `char8_t`.
- Key pieces: `f(char8_t)` and template `g` instantiated with `decltype(T() + u8"foo" + u8'r')`; RUN lines compare Itanium and MS ABI.
- Integration / risks / study notes: ensures `char8_t` participates in mangling and template type formation as a distinct fundamental type; ABI-sensitive by design.
