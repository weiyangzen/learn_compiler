## `sources/llvm-project/clang/test/SemaCXX/builtin-get-vtable-pointer.cpp`
Purpose: negative and positive Sema coverage for `__builtin_get_vtable_pointer` in C++20. Important symbols: `Polymorphic`/`NonPolymorphic`, templated `Foo`, `Bar<T>::SubType`, `getThing`, `IncompleteTemplate`, and array / overloaded-function cases. Dependencies/config: `%clang_cc1 -fsyntax-only -verify -std=c++2a`. Integration role: locks the builtin’s requirements for pointer-ness, complete type, and polymorphism, including template instantiation diagnostics. Risks/study notes: stacked `expected-error` lines make this sensitive to diagnostic wording and instantiation order.

## `sources/llvm-project/clang/test/SemaCXX/builtin-invoke.cpp`
Purpose: exercises `__builtin_invoke` as the compiler primitive behind `std::invoke`-style semantics. Important symbols: `Callable`, homemade `std::reference_wrapper`, `pointer_wrapper`, `ExplicitObjectParam`, `invocable`, `test`, and the final constexpr block. Dependencies/config: `%clang_cc1 -verify -fsyntax-only -std=c++23`, with local stand-ins for parts of `std`. Integration role: covers free functions, variadics, lambdas, member function pointers, member data pointers, access control in `reference_wrapper`, `nodiscard`, `noexcept`, and constant evaluation. Risks/study notes: very diagnostic-sensitive around invalid `reference_wrapper` specializations and “builtin functions must be directly called”.

## `sources/llvm-project/clang/test/SemaCXX/builtin-is-bitwise-cloneable-fsanitize.cpp`
Purpose: checks `__is_bitwise_cloneable` under normal layout and ASan field-padding layout. Important symbols: `S`, `U`, `Derived`, `SANITIZER_ENABLED`. Dependencies/config: one run with `-fsanitize=address -fsanitize-address-field-padding=1`, one without, both on `x86_64-unknown-linux`. Integration role: ties trait results to ABI/layout details, especially sanitizer-added poisoned padding. Risks/study notes: `sizeof` assertions hard-code current sanitizer layout behavior.

## `sources/llvm-project/clang/test/SemaCXX/builtin-is-bitwise-cloneable.cpp`
Purpose: negative trait coverage for incomplete and invalid types. Important symbols: `DynamicClass`, `InComplete`, `Bar`, `Foo`, `ABC`. Dependencies/config: `%clang_cc1 -fsyntax-only -verify`. Integration role: ensures the trait works on dynamic classes, rejects incomplete operands, and does not crash on malformed member declarations. Risks/study notes: mainly a crash-resistance / diagnostic regression test.

## `sources/llvm-project/clang/test/SemaCXX/builtin-is-constant-evaluated.cpp`
Purpose: broad C++20 semantic coverage for `__builtin_is_constant_evaluated` and a minimal `std::is_constant_evaluated`. Important symbols: `fold`, `require_constexpr`, `test_if_constexpr`, `good_array_size`, `bad_array_size`, `GH99680`, and many constexpr contexts. Dependencies/config: `%clang_cc1 -std=c++2a -verify -fcxx-exceptions`. Integration role: validates behavior in conditionals, `switch`, `new[]`, `alignas`, `noexcept`, bitfields, enum initializers, narrowing, and in-class statics. Risks/study notes: couples heavily to constant-evaluation rules and note text.

## `sources/llvm-project/clang/test/SemaCXX/builtin-is-within-lifetime.cpp`
Purpose: exhaustive consteval coverage for `__builtin_is_within_lifetime` and the `std::is_within_lifetime` wrapper. Important symbols: minimal `std::construct_at` / `destroy_at` / `allocator`, `test_union`, `test_nested`, `test_dynamic`, `test_automatic`, `OptBool`, VLA cases, SFINAE/concept checks, and many dangling-pointer scenarios. Dependencies/config: C++20/23/26 runs, optional `INLINE_NAMESPACE`, VLA extension warnings enabled. Integration role: models lifetime tracking for unions, arrays, subobjects, temporaries, dynamic storage, null / one-past-end / function pointers, and standard-library wrapper constraints. Risks/study notes: extremely sensitive to constant-interpreter lifetime modeling and exact diagnostic phrasing.

## `sources/llvm-project/clang/test/SemaCXX/builtin-object-size-cxx14.cpp`
Purpose: verifies `__builtin_object_size` in constexpr contexts and in `enable_if`-driven overload selection. Important symbols: `bos0`..`bos3`, `copy5CharsInto`, `copy5CharsIntoStrict`, `LargeStruct`, `SmallStruct`, `InvalidBase`, `bos_new`. Dependencies/config: C++14, C++20, and C++2b runs. Integration role: checks folding for all object-size modes, interaction with array/subobject initialization, invalid base expressions, and the C++14-vs-C++20 `new` constant-expression split. Risks/study notes: relies on EvalMode distinctions between object-size kinds and on mode-specific constexpr rules.

## `sources/llvm-project/clang/test/SemaCXX/builtin-operator-new-delete.cpp`
Purpose: Sema coverage for `__builtin_operator_new` / `__builtin_operator_delete` overload resolution. Important symbols: replaceable, placement, aligned, sized, and explicitly non-usual `operator new/delete` overload sets; `ConvertsToTypes`; `test_dependent_call`. Dependencies/config: multiple standards, `-f(no-)sized-deallocation`, optional aligned allocation. Integration role: ensures the builtin only selects usual allocation/deallocation functions, diagnoses non-usual selections, preserves return types and `const` warnings, and handles dependent calls. Risks/study notes: highly coupled to feature macros like `__cpp_aligned_new` and `__cpp_sized_deallocation`.

## `sources/llvm-project/clang/test/SemaCXX/builtin-overload-resolution.cpp`
Purpose: regression for `__builtin_addressof` and ODR-use bookkeeping. Important symbols: local `static constexpr int Value` inside `test_odr_used`. Dependencies/config: emits an object file. Integration role: prevents a past crash involving `MaybeODRUseExprs`. Risks/study notes: minimal semantic surface; mostly a non-crash regression.

## `sources/llvm-project/clang/test/SemaCXX/builtin-ptrtomember-ambig.cpp`
Purpose: tests ambiguity in built-in `operator->*` when both `A*` and `const A*` conversions are viable. Important symbols: `R`, `B`, `C`, `foo`. Dependencies/config: C++11 verify test. Integration role: locks overload-resolution notes for built-in pointer-to-member candidates. Risks/study notes: exact candidate-note text matters.

## `sources/llvm-project/clang/test/SemaCXX/builtin-ptrtomember-overload-1.cpp`
Purpose: covers `operator->*` overload resolution through multiple conversion bases. Important symbols: `R`, `S`, `B`, `C`, `B1`, `C1`, member pointers into `A` and `E`. Dependencies/config: C++11 verify test. Integration role: distinguishes valid conversion paths from ambiguous ones, especially where both bases offer `E*`. Risks/study notes: sensitive to conversion ranking and ambiguity wording.

## `sources/llvm-project/clang/test/SemaCXX/builtin-ptrtomember-overload.cpp`
Purpose: positive regression for built-in `->*` with conversion operators and cv-qualified member pointers. Important symbols: `B`, `C`, `D`, `DPtr`, `foo`, `test`. Dependencies/config: C++11 with expected-no-diagnostics. Integration role: confirms valid member-pointer overload resolution without false ambiguities. Risks/study notes: low-risk happy-path test.

## `sources/llvm-project/clang/test/SemaCXX/builtin-std-move-nobuiltin.cpp`
Purpose: checks when Clang should stop treating `std::move` family as compiler builtins. Important symbols: local `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `addr`, and macro-controlled `BUILTIN`. Dependencies/config: runs with builtin enabled, with `-fno-builtin`, with targeted `-fno-builtin-std-*`, and in freestanding mode. Integration role: proves the front-end either preserves user definitions or rewrites to builtin semantics based on flags. Risks/study notes: tightly bound to library-name recognition policy.

## `sources/llvm-project/clang/test/SemaCXX/builtin-std-move.cpp`
Purpose: extensive builtin interception coverage for `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `as_const`, and addressof functions. Important symbols: namespace `std` overload set with `static_assert(T::moveable)` tripwires, `A/B/C/D`, `placement_new`, and the bad-signature override at the end. Dependencies/config: C++17/C++20, optional `NO_CONSTEXPR`, optional experimental constant interpreter. Integration role: ensures builtin lowering avoids instantiating the library templates in direct-call contexts, enforces non-addressability, preserves `const` warnings, and diagnoses unsupported signatures. Risks/study notes: mixes constexpr behavior, addressability rules, and library-builtin recognition, so it is fragile by design.

## `sources/llvm-project/clang/test/SemaCXX/builtin-structured-binding-size.cpp`
Purpose: semantic and constexpr coverage for `__builtin_structured_binding_size`. Important symbols: many aggregate/union/array/vector examples, `is_destructurable`, tuple-like `std::tuple_size` specializations, `tag_of_t`. Dependencies/config: C++2c, with and without the new constant interpreter. Integration role: encodes the compiler’s notion of decomposability for aggregates, arrays, vectors, tuple-like types, inheritance edge cases, access control, incomplete types, and constraints/SFINAE. Risks/study notes: very sensitive to structured-binding rules and the exact “cannot be bound” diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/builtin_objc_msgSend.cpp`
Purpose: tiny C++ smoke test for calling Objective-C runtime messaging declarations. Important symbols: `SEL`, `id`, `objc_msgSend`, `TCFReleaseGC`. Dependencies/config: `%clang_cc1 %s -fsyntax-only -verify`, expected no diagnostics. Integration role: ensures a plain `objc_msgSend` declaration works from inline C++ code. Risks/study notes: ABI-sensitive only in the shape of the ObjC typedefs.

## `sources/llvm-project/clang/test/SemaCXX/builtin_templates_invalid_parameters.cpp`
Purpose: negative testing for builtin templates such as `__type_pack_element` and `__make_integer_seq`. Important symbols: `error_expansion`, `too_many_args`, `too_few_args`, `bis`. Dependencies/config: C++11 verify test. Integration role: checks argument-count validation, illegal pack expansion into non-pack parameters, and error recovery after invalid aliases. Risks/study notes: explicitly guards against hidden-source crashes / bad recovery.

## `sources/llvm-project/clang/test/SemaCXX/builtin_vectorelements.cpp`
Purpose: tests `__builtin_vectorelements` for fixed-size vectors and AArch64 SVE sizeless vectors. Important symbols: alias templates `VecT`, `FooT::VecT`, fixed vector aliases, `consteval_elements`. Dependencies/config: x86_64 runs plus aarch64 `+sve` runs, with and without the new constant interpreter. Integration role: validates type acceptance, fixed-size constexpr folding, and rejection of sizeless-vector constant evaluation. Risks/study notes: target-feature dependent; SVE diagnostics intentionally capture multiple constant-expression notes.

## `sources/llvm-project/clang/test/SemaCXX/builtins-arm.cpp`
Purpose: ARM-specific `va_arg` constness regression. Important symbols: `test1(const __builtin_va_list &ap)`. Dependencies/config: `-triple armv7`. Integration role: ensures `__builtin_va_arg` requires a mutable `va_list` object under ARM AAPCS representation. Risks/study notes: ABI-specific to ARM’s struct-like `va_list`.

## `sources/llvm-project/clang/test/SemaCXX/builtins-elementwise-math.cpp`
Purpose: verifies that elementwise math builtins do not propagate `const` qualifiers into result types. Important symbols: minimal `is_const`, many `test_builtin_elementwise_*` functions, and deprecation coverage for floating `max/min`. Dependencies/config: C++17, pedantic, Darwin triple. Integration role: broad smoke test across integer, floating, and saturating builtins, with special warning coverage for deprecated names. Risks/study notes: large API surface, but each assertion is intentionally shallow.

## `sources/llvm-project/clang/test/SemaCXX/builtins-overflow.cpp`
Purpose: constexpr coverage for arithmetic overflow builtins and carry/borrow builtins. Important symbols: `Result`, `CarryResult`, generic `add/sub/mul`, specialized `uadd/usub/umul`, `sadd/ssub/smul`, `addcb/subcb`. Dependencies/config: C++17, with and without the new constant interpreter. Integration role: checks compile-time evaluation across signed/unsigned, `_BitInt`, `bool`, lambdas, and current carry semantics when carry input exceeds 1. Risks/study notes: some assertions intentionally freeze current extension behavior rather than only standard behavior.

## `sources/llvm-project/clang/test/SemaCXX/builtins-va_arg.cpp`
Purpose: freestanding variadic-function smoke test using standard `va_list` / `va_arg`. Important symbols: `test_vprintf`, `test_printf`, integer and double accumulators. Dependencies/config: freestanding runs across several 32/64-bit and ARM/MIPS triples. Integration role: confirms basic C varargs support in C++ source and cross-target ABI headers. Risks/study notes: no diagnostics expected; failures would usually indicate target ABI lowering or header integration regressions.

## `sources/llvm-project/clang/test/SemaCXX/builtins.cpp`
Purpose: broad miscellaneous builtin regression suite. Important symbols: `CFSTR`/`NSSTR`, `equal<&__builtin_strcmp>`, `__builtin_addressof`, `__builtin_function_start`, `test_launder` helpers, `test_builtin_complex`, optional `_MSC_VER` `__noop` block. Dependencies/config: C++11 and C++1z, exceptions, pointer-auth intrinsics, platform conditionals. Integration role: covers direct-call restrictions, opaque constant-address behavior in constexpr, launder typing/diagnostics, invalid Microsoft builtin usage on non-MS targets, complex builtin argument validation, and several crash regressions. Risks/study notes: this is a “grab bag”; many unrelated behaviors are frozen in one file, so small frontend changes can surface here first.

## `sources/llvm-project/clang/test/SemaCXX/c99-variable-length-array-cxx11.cpp`
Purpose: VLA-extension diagnostics in C++11 for POD-like and non-POD element types. Important symbols: `StillPOD`, `StillPOD2`, `NonPOD`, `POD`, `vla(int N)`. Dependencies/config: C++11 with `-Wvla-extension`. Integration role: validates extension warnings and constructor diagnostics for VLA element initialization. Risks/study notes: depends on POD/default-construction classification.

## `sources/llvm-project/clang/test/SemaCXX/c99-variable-length-array.cpp`
Purpose: broader C++ VLA extension coverage, including templates and invalid uses of variably modified types. Important symbols: `vla`, `vla_in_template`, `X0`, `X1`, `accept_array`, `local_classes`, and many PR namespaces. Dependencies/config: VLA-extension warnings, with and without the new constant interpreter. Integration role: ensures VLAs warn in templates, cannot appear in template args, non-type template params, local classes, or `new` of typedef’d VLA types, and interact correctly with deduction. Risks/study notes: combines extension warnings with template-instantiation diagnostics, so note locations are important.

## `sources/llvm-project/clang/test/SemaCXX/c99.cpp`
Purpose: C99/GNU extension diagnostics inside C++ source. Important symbols: static array parameter syntax, flexible array member `Point::z`, designated initializers, nested designators, and non-trivial partial override cases in `T`. Dependencies/config: C++17 and C++20 pedantic runs. Integration role: checks warnings for designated-initializer extensions and errors when a later designator would partially override an already-initialized non-trivially destructible subobject. Risks/study notes: language-mode split matters, especially for designated-init warnings.

## `sources/llvm-project/clang/test/SemaCXX/call-with-static-chain.cpp`
Purpose: validates argument restrictions for `__builtin_call_with_static_chain`. Important symbols: free function `f`, member `A::f`, typedef `I`. Dependencies/config: verify test. Integration role: accepts a non-member call expression as the first operand and rejects member-call and pseudo-destructor forms. Risks/study notes: narrow parser/Sema coverage only.

## `sources/llvm-project/clang/test/SemaCXX/calling-conv-compat.cpp`
Purpose: large Windows/MS-ABI compatibility matrix for free-function, reference, member-function, member-pointer, lambda, and template interactions with calling conventions. Important symbols: many `free_func_*`, `cb_*` callbacks, `NonVariadic`, `Variadic`, `MultiChunkDecls`, `MemberPointers`, `Lambdas`, `D50526`. Dependencies/config: Win32 i686 and x86_64 with `-fms-extensions`, with many 32-bit-only expectations. Integration role: locks conversion and overload rules for `__cdecl`, `__stdcall`, `__fastcall`, `__thiscall`, including inheritance and declarator-chunk edge cases. Risks/study notes: very target-specific; expected results differ materially between 32-bit and 64-bit.

## `sources/llvm-project/clang/test/SemaCXX/captured-statements.cpp`
Purpose: tests `#pragma clang __debug captured` semantics and recovery. Important symbols: nested lambdas, `test_obj_capture`, `test_this_capture`, `template_capture_var`, `Val`, `captured_sum`. Dependencies/config: C++11 with `-fblocks`. Integration role: checks variable/object/`this` capture rules, mutability diagnostics inside non-mutable lambdas, template instantiation recovery, variadic recursion, and invalid attribute placement before captured statements. Risks/study notes: pragma-driven paths are niche and diagnostic wording is part of the value here.

## `sources/llvm-project/clang/test/SemaCXX/cast-conversion.cpp`
Purpose: conversion-diagnostic regression tests for functional-style, C-style, `static_cast`, and `reinterpret_cast`. Important symbols: `R`, `A`, `B`, `make_X0`, ambiguous `f0`, integer-to-pointer casts, `AmbiguousCast`, `PR16680`. Dependencies/config: C++11 on x86_64. Integration role: ensures consistent “no matching conversion” diagnostics, warns on small-int to pointer casts, and rejects invalid float-to-int `reinterpret_cast`. Risks/study notes: overload-note ordering and ambiguity ranking are important.

## `sources/llvm-project/clang/test/SemaCXX/cast-explicit-ctor.cpp`
Purpose: confirms explicit constructors are usable via cast syntax and direct functional construction. Important symbols: `B(bool)`, `f()`. Dependencies/config: no-diagnostics verify test. Integration role: tiny regression on explicit-constructor semantics. Risks/study notes: none beyond parser/Sema correctness.

## `sources/llvm-project/clang/test/SemaCXX/cast-lvalue-to-rvalue-reference.cpp`
Purpose: smoke test for casting an lvalue object to unrelated reference types. Important symbols: `S`, `x`, `y1`, `y2`, `z1`. Dependencies/config: C++11 no-diagnostics test. Integration role: preserves existing acceptance of these cast forms. Risks/study notes: this is mostly a regression pin for current behavior.

## `sources/llvm-project/clang/test/SemaCXX/cdtor-fn-try-block.cpp`
Purpose: diagnostics for referencing members inside constructor/destructor function-try-block handlers. Important symbols: classes `A` through `I`, `FileScope`, static-vs-non-static member accesses. Dependencies/config: C++14 with exceptions enabled. Integration role: warns on implicit use of non-static members in ctor/dtor handlers while permitting static members, types, enums, and nested ordinary `try` blocks. Risks/study notes: the core distinction is function-try-block handler vs ordinary catch block.

## `sources/llvm-project/clang/test/SemaCXX/char8_t.cpp`
Purpose: language and overload-resolution coverage for `char8_t` and UTF-8 literals. Important symbols: scalar/array initializations, pointer bindings, UDL overloads `operator""_a`, `check_values`, deduction tests, namespace `ambiguous`. Dependencies/config: `-fchar8_t` in C++17 and native C++20, with an additional unsigned-char configuration. Integration role: validates literal typing, invalid conversions to `char` / `signed char` pointers and arrays, UDL selection, template deduction, and an ambiguity between `char8_t[]` and `char[]` aggregate overloads. Risks/study notes: exact signedness/value assertions intentionally pin `char8_t`’s unsigned semantics.

## `sources/llvm-project/clang/test/SemaCXX/class-base-member-init.cpp`
Purpose: constructor-initializer diagnostics for duplicate base/member initialization and union-member conflicts. Important symbols: `D`, anonymous member init in `A`, template namespaces `Test1`..`Test3`, `test4`, `test5`, `rdar13185264`. Dependencies/config: C++11 verify test. Integration role: ensures duplicate initializers are diagnosed even through templates and `decltype(...)` aliases, and that multiple union members cannot be initialized at once. Risks/study notes: canonicalization of base names via `decltype` is a key behavior under test.

## `sources/llvm-project/clang/test/SemaCXX/class-layout.cpp`
Purpose: ABI/layout regression suite for object size, alignment, packing, virtual inheritance, and tail-padding reuse. Important symbols: `SA` macro, numerous namespace-specific layout scenarios, `CLANG_ABI_COMPAT` gates, packed/non-POD cases. Dependencies/config: many triples, many `-fclang-abi-compat` settings, with and without the new constant interpreter. Integration role: freezes layout behavior across target ABIs and historical Clang ABI compatibility modes, especially packed-base handling and tail-padding reuse. Risks/study notes: this is highly ABI-sensitive by design; even intentional layout-policy changes will trip many assertions here.

## `sources/llvm-project/clang/test/SemaCXX/class-names.cpp`
Purpose: tests class/function/enum name lookup across C++’s separate tag and ordinary identifier namespaces. Important symbols: `C`, `D`, `A`, `B`, `E`. Dependencies/config: basic verify test. Integration role: checks legal reuse, ambiguity points, and tag-kind mismatch errors. Risks/study notes: small but foundational name-lookup regression coverage.

## `sources/llvm-project/clang/test/SemaCXX/class.cpp`
Purpose: wide-ranging class-member declaration and semantic diagnostics. Important symbols: class `C` with illegal storage classes, bitfields, invalid `virtual` data members, static initialization cases, mutable misuse, nested classes, and many PR namespaces. Dependencies/config: C++11 and C++98 mode variants with compatibility warnings. Integration role: covers member declaration grammar, use of `this`, in-class initializers, constant-expression failures, duplicate members, template recovery, and anonymous-member access. Risks/study notes: this file mixes many unrelated class rules; failures here often indicate broad Sema regressions.

## `sources/llvm-project/clang/test/SemaCXX/co_await-ast.cpp`
Purpose: AST-shape test for coroutine `co_await` lowering. Important symbols: `executor`, `awaitable`, `awaitable_frame`, `result_t`, `std::coroutine_traits<awaitable>`, `foo`. Dependencies/config: AST dump with `FileCheck`, C++20, optional Windows triple. Integration role: ensures the dumped `CoawaitExpr` preserves the written operand and shows the expected promise/await-transform/await_ready/await_suspend/await_resume subexpressions. Risks/study notes: extremely brittle to AST dump structural changes.

## `sources/llvm-project/clang/test/SemaCXX/co_await-range-for.cpp`
Purpose: Sema coverage for deprecated `for co_await` range-for lowering. Important symbols: `Awaiter`, `BeginTag`, `IncTag`, `CoawaitTag`, several promise types with tailored `await_transform`, and lookup tests in `NS`/`NS2`. Dependencies/config: C++20 with coroutine header input, blocks, Darwin target, deprecation warnings. Integration role: validates implicit `await_transform` on begin/increment expressions, deleted `operator co_await`, constexpr rejection, and ADL / namespace lookup behavior in templates. Risks/study notes: sensitive to Coroutine TS compatibility behavior and lookup timing.

## `sources/llvm-project/clang/test/SemaCXX/code-seg.cpp`
Purpose: Microsoft `__declspec(code_seg)` consistency diagnostics. Important symbols: `FooOne`, `FooTwo`, `Base1`..`Derived4`, templates `MB`/`MD`, duplicate/conflicting attribute examples. Dependencies/config: Win64 with `-fms-extensions`. Integration role: checks matching code segments across declarations, inheritance, overrides, and duplicate/conflicting attributes. Risks/study notes: pure MS-compat policy coverage; behavior is target-specific.

## `sources/llvm-project/clang/test/SemaCXX/code-seg1.cpp`
Purpose: additional `code_seg` coverage for multiple and virtual inheritance. Important symbols: several `Base*` / `Derived*` hierarchies. Dependencies/config: Win64 with `-fms-extensions`. Integration role: stresses cases where base code segments agree or disagree across multiple bases and virtual bases. Risks/study notes: complements `code-seg.cpp`; same MS-specific policy sensitivity.

## `sources/llvm-project/clang/test/SemaCXX/comma.cpp`
Purpose: regression for comma-operator value category preservation when binding references. Important symbols: `f`, `g`, `a`, `b`. Dependencies/config: expected no diagnostics. Integration role: ensures `(void(), expr)` can still bind to function and array references. Risks/study notes: tiny but catches subtle expression-category regressions.

## `sources/llvm-project/clang/test/SemaCXX/compare-cxx2a.cpp`
Purpose: exhaustive C++20 three-way-comparison (`<=>`) semantic and diagnostic coverage. Important symbols: `ASSERT_TYPE`, `ASSERT_EXPR_TYPE`, many integer/enumeration/pointer/nullptr/member-pointer/vector/complex tests, overload and user-conversion namespaces. Dependencies/config: x86_64 Darwin, `<compare>` input header, optional PCH path. Integration role: validates narrowing rules, result-category typing, self-comparison warnings, overload rewriting, user-defined conversions, and unsupported operand categories. Risks/study notes: large warning/error matrix; integer-size assumptions and exact diagnostics are central.

## `sources/llvm-project/clang/test/SemaCXX/compare-function-pointer.cpp`
Purpose: focused diagnostics for comparing function pointers with relational operators and `<=>`. Important symbols: `fp0_t`, `fp1_t`, externs `a`, `b`, `c`. Dependencies/config: C++20 verify test. Integration role: preserves warnings for ordered comparisons of function pointers, errors for distinct function-pointer types, and rejection of three-way comparison. Risks/study notes: small, warning-text-sensitive regression.

## `sources/llvm-project/clang/test/SemaCXX/compare-modules-cxx2a.cpp`
Purpose: module-reachability test for `<compare>` ordering-category definitions. Important symbols: `A`, `B`, `C`, imports of `compare.other`, `compare.cmp`, and an inline-built `compare2` module. Dependencies/config: modules enabled, explicit module map/cache setup. Integration role: ensures defaulted spaceship and raw `<=>` expressions require reachable `strong_ordering` definitions from the correct module. Risks/study notes: module reachability diagnostics are notoriously brittle.

## `sources/llvm-project/clang/test/SemaCXX/compare.cpp`
Purpose: pre-C++20 warning matrix for ordinary comparisons. Important symbols: signed/unsigned/enum/bool tests, template cases in `templates`, `tautological_enum`. Dependencies/config: x86_64 Darwin, `-Wsign-compare` plus `-Wtype-limits` / `-Wtautological-constant-in-range-compare`. Integration role: locks heuristics for signedness warnings, tautological constant-range warnings, pointer/integer comparisons, template instantiation behavior, and self-comparison. Risks/study notes: warning-policy changes commonly surface here.

## `sources/llvm-project/clang/test/SemaCXX/complete-member-pointers.cpp`
Purpose: tests `-fcomplete-member-pointers` requirement that the base class be complete. Important symbols: incomplete `S`, typedef `t`, `foo`, `S2`, templated `S3`. Dependencies/config: `-fcomplete-member-pointers`. Integration role: rejects member-pointer declarations rooted in incomplete non-dependent classes while allowing complete and dependent forms. Risks/study notes: flag-specific semantic gate.

## `sources/llvm-project/clang/test/SemaCXX/complex-conversion.cpp`
Purpose: enforces C++’s ban on implicit `_Complex` to real conversion. Important symbols: `func`, `take`, `_Complex float` / `_Complex double`, `B`. Dependencies/config: verify test using GNU complex extension syntax. Integration role: checks assignment, parameter passing, and explicit-cast escape hatches, while noting that conversion to `bool` is special. Risks/study notes: depends on Clang’s C99 complex extension behavior inside C++.

## `sources/llvm-project/clang/test/SemaCXX/complex-folding.cpp`
Purpose: constexpr folding regression suite for complex literals and arithmetic. Important symbols: many `static_assert`s, `InfC`, `InfInf`, real/imag builtins, divide-by-zero cases. Dependencies/config: C++17, with and without the new constant interpreter. Integration role: validates equality/inequality folding, arithmetic on complex/real mixes, infinity/NaN propagation, and constexpr diagnostics for zero divisors. Risks/study notes: numerically exact and interpreter-sensitive by design.

## `sources/llvm-project/clang/test/SemaCXX/complex-init-list.cpp`
Purpose: tests Clang’s extension allowing a two-element initializer list for `_Complex` values. Important symbols: `_Complex float valid1 = { 1.0f, 2.0f };`. Dependencies/config: pedantic verify test. Integration role: ensures the extension is accepted and warned about in C++. Risks/study notes: narrow extension-compatibility coverage only.

## `sources/llvm-project/clang/test/SemaCXX/complex-overload.cpp`
Purpose: overload-resolution coverage involving complex and real types. Important symbols: multiple `foo` overload sets, `promote_or_convert*`, `convert4`. Dependencies/config: verify test. Integration role: checks that complex overloads are preferred where appropriate, surprising implicit complex-to-real conversions remain rejected, and ambiguous promotion paths are diagnosed. Risks/study notes: conversion ranking between complex promotions and real conversions is the key study point.

## `sources/llvm-project/clang/test/SemaCXX/composite-pointer-type.cpp`
Purpose: tests composite pointer type formation for comparisons and conditional expressions. Important symbols: `Base`, `Derived1`, `Derived2`, `Matrix4`, `f0`, `f1`, `f2`, `f`, `f1(bool, void**, const void**)`. Dependencies/config: verify test. Integration role: accepts comparisons where a composite pointer type exists via base/cv qualification, rejects unrelated pointers, and covers multi-level pointers and array-parameter decay. Risks/study notes: useful for studying how pointer comparison differs from pointer convertibility.
