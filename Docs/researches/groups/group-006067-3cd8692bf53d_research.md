## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-avx512f-builtins.cpp`
Purpose: constexpr regression coverage for AVX-512F intrinsics and builtin wrappers under `-fexperimental-new-constant-interpreter` with `+avx512f`. Important symbols are masked conversion/min/max/vector min/max tests, `ROUND_CUR_DIRECTION` / `ROUND_NO_EXC`, and helper matchers from `builtin_test_helpers.h`; the file checks both successful lane/mask semantics and rejection of inexact, NaN, infinity, subnormal, and invalid-rounding cases, often with exact notes sourced from `avx512fintrin.h`. Integration role is Sema/constant-evaluator validation for intrinsic headers; risk is high coupling to exact diagnostic text, note provenance, and header call structure.

## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-avx512fp16-builtins.cpp`
Purpose: constexpr sema coverage for AVX-512 FP16 scalar min/max and round-mask builtins with `+avx512fp16`. Key data types are `__m128h`, `__v8hf`, `_Float16`, and FP16 builtins such as `__builtin_nanf16` / `__builtin_inff16`; the tests distinguish valid rounding mode `4` from rejected `8` and `12`, and reject NaN, infinities, and denormals during constant evaluation. Integration is the FP16 analogue of the AVX-512F tests; study this beside the `avx512f` file to see how half-precision strict-eval rules are surfaced.

## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-avx512vl-builtins.cpp`
Purpose: constexpr tests for AVX-512VL masked `cvtpd_ps` forms on 128-bit and 256-bit vectors with `+avx512f +avx512vl`. Important cases exercise partial masks, masked-off inexact conversions that remain constexpr-safe, and masked-on or delegated conversions that still diagnose through `avx512vlintrin.h` or `avxintrin.h`. Integration role is ensuring smaller-width wrapper intrinsics preserve constant-evaluation and diagnostic behavior inherited from lower-level conversion helpers; risk is that wrapper implementation changes can shift note stacks.

## `sources/llvm-project/clang/test/SemaCXX/constexpr-x86-sse2-builtins.cpp`
Purpose: baseline constexpr coverage for SSE2 conversions and vector min/max with `+sse2`. Important symbols are `_mm_cvtsd_ss`, `_mm_cvtpd_ps`, `_mm_min/max_ps`, `_mm_min/max_pd`, plus NaN/Inf/subnormal/inexact inputs and helper matchers from `emmintrin.h`/`builtin_test_helpers.h`. Integration role is the non-AVX masked baseline for strict floating-point constant evaluation; compare it with the AVX-512 files to isolate extension-specific behavior from generic evaluator policy.

## `sources/llvm-project/clang/test/SemaCXX/constrained-special-member-functions.cpp`
Purpose: tests how constrained special member functions affect triviality, trivial copyability, eligibility, and constructor selection in C++20. Important symbols are the `C0/C1/C2` concepts, the `*Checker` templates, `ComplexConstraints`, and several regression namespaces (`GH57046`, `GH59206`, `GH60697`, `GH62555`) that pin current Clang behavior with `__is_trivial*`/`__is_trivially_copyable*` builtins. Integration role is core Sema/type-traits logic for constrained overload sets; risk is intentional dependence on current non-implemented DR behavior, documented by `FIXME` comments.

## `sources/llvm-project/clang/test/SemaCXX/constructor-initializer.cpp`
Purpose: broad negative test for constructor initializer syntax, base/member lookup, reorder warnings, union initialization rules, self-initialization warnings, and recovery from malformed initializer lists. Important coverage includes ambiguous/inaccessible bases, explicit initializer order notes, missing default constructors, anonymous unions, `field-is-uninitialized` warnings, and many historical PR regressions. Integration role is core constructor-initializer sema diagnostics; risk is substantial coupling to exact note ordering and standard-mode differences.

## `sources/llvm-project/clang/test/SemaCXX/constructor-recovery.cpp`
Purpose: minimal recovery test for illegal virtual constructors. `struct C { virtual C() = 0; }` must diagnose the invalid declaration, and later `C c;` must still produce a sane constructor-viability error instead of cascading badly. Integration role is parser/sema recovery on a single invalid constructor form.

## `sources/llvm-project/clang/test/SemaCXX/constructor.cpp`
Purpose: checks constructor declaration rules and out-of-line definition matching, including invalid return types, `static`/`virtual` constructors, malformed copy constructors, odd parenthesized declarators, and several recovery regressions. Important symbols are `Foo`, namespace `A::S`, and regression namespaces `PR38286` and `GH121706`. Integration role is parser plus semantic classification of constructor declarations; risk is mainly around exotic declarator spelling and recovery quality.

## `sources/llvm-project/clang/test/SemaCXX/conversion-delete-expr.cpp`
Purpose: tests how `delete` chooses conversion-to-pointer functions and when ambiguity is diagnosed. Important cases cover base/derived conversion operators, const-vs-nonconst pointer results, hiding of template conversion operators, and the rule that template pointer conversions are skipped when selecting a conversion for `delete`. Integration role is delete-expression overload resolution; study the `X1`, `Derived`, and `DD` cases for the precise ranking rules.

## `sources/llvm-project/clang/test/SemaCXX/conversion-function.cpp`
Purpose: exhaustive syntax and overload-resolution coverage for conversion operators across C++98 through C++23. Important symbols include illegal global/static conversion functions, redeclaration through typedefs, useless self/base/`void` conversions, ambiguous conversion-vs-constructor cases, dependent lookup tests, and many PR regressions. Integration role is parser/sema for conversion-function declarations and their use in overload resolution; risk is high because diagnostics are version-gated and many tests depend on exact candidate-note behavior.

## `sources/llvm-project/clang/test/SemaCXX/conversion-incomplete-type.cpp`
Purpose: verifies that conversion to a forward-declared destination type is rejected cleanly. Both member and static-member call paths pass `string` to a function taking `const StringPiece&`, and Clang must emit “no viable conversion … to incomplete type” plus forward-declaration notes. Integration role is incomplete-type handling during implicit conversion sequence formation.

## `sources/llvm-project/clang/test/SemaCXX/conversion.cpp`
Purpose: warning-focused coverage for `-Wconversion`, especially narrowing/truncation and NULL/nullptr-to-scalar conversions. Important cases include pointer-difference precision loss, bit-field truncation, macro-source-location hygiene checked with `FileCheck`, template instantiation of default arguments, and contexts where NULL-like conditions should or should not warn. Integration role is diagnostics quality, not language acceptance; risk is warning multiplicity and macro-expansion note suppression.

## `sources/llvm-project/clang/test/SemaCXX/convert-to-bool.cpp`
Purpose: tests contextual conversion to `bool`, especially interaction with explicit conversion operators. `ConvToBool`, `ConvToInt`, `ExplicitConvToBool`, and `ExplicitConvToRef` cover `if`/loop conditions, negation, logical operators, direct-init versus copy-init, and function argument passing. Integration role is explicit-conversion semantics; risk is standard-version extension warnings in pre-C++11 modes.

## `sources/llvm-project/clang/test/SemaCXX/converting-constructor.cpp`
Purpose: checks converting constructors versus explicit constructors in copy-initialization and overload resolution. Important symbols are `X`, `Y`, `Z`, `FromShort`, and `FromShortExplicitly`; the file also includes a regression where `1` binds through `X1(const char&)`. Integration role is constructor candidate selection for implicit conversions.

## `sources/llvm-project/clang/test/SemaCXX/copy-assignment.cpp`
Purpose: exercises assignment-operator viability with ordinary objects, const objects, conversion operators to object/reference forms, and overloaded builtin-like assignment on scalars. Important symbols are `B::operator=(B&)`, the overload sets in `C`, and conversion helper structs such as `ConvertibleToConstBref`. Integration role is overload resolution for `=` and `+=`; study the C++11-only `operator const A()` case for temporary materialization differences.

## `sources/llvm-project/clang/test/SemaCXX/copy-constructor-error.cpp`
Purpose: verifies classification diagnostics for malformed copy constructors and accidentally-default constructors created by default arguments on out-of-line definitions. Important cases are `S(S)`, `foo::foo(foo&, int = 0)`, and the PR6064/PR10618 regressions. Integration role is constructor semantic reclassification after parsing the full definition.

## `sources/llvm-project/clang/test/SemaCXX/copy-ctor-template.cpp`
Purpose: tests copy-constructor detection in class templates. `A(A<V, T>)` is only a forbidden copy constructor when the specialization matches the current type, while templated constructors in `B` must not count as copy constructors; the rvalue-returning `a()` case also checks non-const lvalue reference binding failure. Integration role is template-aware special-member classification.

## `sources/llvm-project/clang/test/SemaCXX/copy-initialization.cpp`
Purpose: covers copy-initialization edge cases: explicit copy constructors excluded from copy-init, constructor ambiguity for `0`, const-reference conversion regressions, DR5 cv-unqualified temporary behavior, and a C++20 deferred concept case. Important symbols are `X`, `PR6757::Foo/Bar`, `DR5::Ex1/Ex2`, and `GH149443::Deferred`. Integration role is copy-init overload resolution across standard modes; risk is note duplication and mode-specific behavior.

## `sources/llvm-project/clang/test/SemaCXX/coreturn-eh.cpp`
Purpose: verifies a coroutine using `co_return` inside `try`/`catch` compiles with exceptions enabled when the promise API is complete. Important symbols are `promise_void_return_value`, `VoidTagReturnValue::promise_type`, and the specialization of `std::coroutine_traits<void, T1>`. Integration role is EH-friendly coroutine formation rather than diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/coreturn.cpp`
Purpose: baseline coroutine return-semantics test for `co_await`/`co_return` with multiple promise shapes. Important symbols are the `promise_void`, `promise_void_return_value`, `promise_float`, and `promise_int` families and the `std::coroutine_traits` specializations that map function signatures to those promises; the file mainly checks warnings for non-void coroutines that fail to return on all paths. Integration role is semantic mapping from return type to required promise hooks.

## `sources/llvm-project/clang/test/SemaCXX/coro-lifetimebound.cpp`
Purpose: tests Clang’s coroutine lifetime analysis driven by `[[clang::coro_lifetimebound]]`, `[[clang::coro_return_type]]`, `[[clang::coro_wrapper]]`, and `[[clang::coro_disable_lifetimebound]]`. Important symbols are `Co<T>::promise_type`, `foo_coro`, wrapper functions, lambda cases, member-coroutine cases, and by-value safe cases; diagnostics flag temporaries or stack addresses whose lifetime would not outlive the coroutine handle. Integration role is coroutine-specific warning analysis; risk is subtle and intentionally depends on whether parameters are by-reference, by-value, or opt-out wrappers.

## `sources/llvm-project/clang/test/SemaCXX/coro-return-type-and-wrapper.cpp`
Purpose: enforces that types marked `[[clang::coro_return_type]]` can only be returned from true coroutines or functions explicitly marked `[[clang::coro_wrapper]]`. Important coverage includes alias templates, lambdas, `std::function` call operators, and a mismatched `coroutine_traits<Task, int>` specialization. Integration role is attribute-based semantic enforcement around coroutine wrapper construction; risk is note-heavy instantiation paths inside library-like templates.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-2.cpp`
Purpose: checks coroutine allocation-failure support when the promise declares `get_return_object_on_allocation_failure()` and a promise-local `operator new(size_t, nothrow_t)`. The only user-visible behavior here is rejection because the allocation function is not usable for the function signature of `f`. Integration role is allocation-hook signature matching under the allocation-failure path.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-3.cpp`
Purpose: same allocation-failure path as the previous file, but this time no suitable global `::operator new(size_t, nothrow_t)` exists. The test expects the more specific lookup failure diagnostic naming `f`. Integration role is fallback operator-new lookup diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-4.cpp`
Purpose: tests aligned coroutine allocation under `-fcoro-aligned-allocation`. Important symbols are `task` through `task6`, covering precedence of promise-local non-aligned versus global aligned `operator new`, explicit promise-local aligned forms, compiler-declared fallback aligned allocation, and the nothrow aligned form required when `get_return_object_on_allocation_failure()` exists. Integration role is allocator selection and warning quality for alignment-sensitive coroutine lowering.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-allocs.cpp`
Purpose: verifies promise `operator new` selection against coroutine function parameters and inherited ambiguity. `resumable::promise_type::operator new(std::size_t, Allocator&)` is matched against value, lvalue-ref, and rvalue-ref parameter forms, while `const` mismatches fail; `resumable2` checks ambiguous inherited `operator new` lookup. Integration role is parameter-to-allocation-call synthesis in coroutine sema.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-builtins.cpp`
Purpose: smoke test for builtin coroutine intrinsics. With `ERRORS` defined, `__builtin_coro_done`, `__builtin_coro_id`, and `__builtin_coro_alloc` must be undeclared; otherwise the same code must compile without diagnostics. Integration role is feature gating of builtin names.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-dealloc.cpp`
Purpose: regression coverage for multiple `operator delete` overloads in a promise type. `task::promise_type` and `generator::promise_type` ensure coroutine lowering accepts ordinary and sized delete sets without ambiguity or crashes. Integration role is deallocation-path robustness rather than detailed diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-final-suspend-noexcept.cpp`
Purpose: validates the rule that `co_await __promise.final_suspend()` must be non-throwing. Important symbols are the intentionally non-`noexcept` `std::suspend_always` members, `coro_t`, `correct_coro`, and `incorrect_coro`; diagnostics tie failures to `final_suspend()`, awaiter methods, or destructors lacking `noexcept`. Integration role is synthesized-final-suspend semantic checking.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-inherited-allocator.cpp`
Purpose: regression for promise types that inherit `operator new/delete` via `using` declarations from a base class. `Task::promise_type : PromiseBase` should compile cleanly and produce no diagnostics. Integration role is allocator/deallocator discovery through `UsingShadowDecl`.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-no-move-ctor.cpp`
Purpose: proves coroutine return-object handling does not require a move constructor when the promise returns a prvalue `invoker{}` and all copy/move operations are deleted. Integration role is ensuring coroutine object construction uses the promise-returned object model correctly. Risk is false positives from over-eager move/copy checks.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-no-valid-dealloc.cpp`
Purpose: checks the required diagnostic when a promise type declares `operator delete` members but none are suitable. `task::promise_type` only has a two-parameter delete overload, so `task f()` must fail with “no suitable member `operator delete`”. Integration role is mandatory deallocation validation.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-noreturn.cpp`
Purpose: warns that a coroutine function returning a coroutine handle-like object cannot be `[[noreturn]]` because it always returns a handle. `test2` shows a mere declaration with the same attribute is fine because it is not yet known to be a coroutine definition. Integration role is attribute diagnostics after coroutine classification.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-promise-ctor.cpp`
Purpose: AST-dump regression for promise-constructor selection and “used” marking inside a coroutine. `GH78290::Gen::promise_type` has a variadic explicit constructor, and `FileCheck` asserts the constructor plus `initial_suspend`/`final_suspend` are marked used when `CoroutineBody()` contains reachable `co_await`. Integration role is AST correctness rather than user-facing diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-rvo.cpp`
Purpose: tests value-category propagation from `co_return` into `promise_type::return_value`, including move-only values, reference returns, conversion operators, derived-to-base conversions, and generic `return_value(U&&)` deduction. Important symbols are `MoveOnly`, `NoCopyNoMove`, `task<T>`, `RetThis`, and `generic_task<T>`. Integration role is coroutine return forwarding and binding correctness; study this file for lvalue/rvalue/ref-return subtleties.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-seh.cpp`
Purpose: target-specific rejection of SEH `__try`/`__except` inside a coroutine on Windows MSVC when C++ exceptions are enabled. The coroutine is formed by `co_return` in `SEH_used()`, and the diagnostic points back to the coroutine use site. Integration role is platform-ABI restriction enforcement.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-traits-undefined-template.cpp`
Purpose: verifies that a forward declaration of `std::coroutine_traits<void>` is not enough to form a coroutine. `uses_forward_declaration()` must fail with a missing-definition diagnostic and a note on the forward declaration. Integration role is completeness checking for the traits specialization.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unevaluate.cpp`
Purpose: forbids `co_await` and `co_yield` in unevaluated contexts. Important cases are `decltype`, `sizeof`, and braced-init-list template arguments inside lambdas; all should diagnose despite otherwise valid coroutine scaffolding. Integration role is context checking for coroutine keywords before lowering.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unhandled_exception-warning.cpp`
Purpose: warning-only test for promises missing `unhandled_exception()` when exceptions are disabled. `promise_void` intentionally omits the member, and the warning is expected unless `-Wno-coroutine-missing-unhandled-exception` is passed via `DISABLE_WARNING`. Integration role is diagnostic gating by language options and warning group.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-uninitialized-warning-crash.cpp`
Purpose: regression that `-Wuninitialized` analysis does not crash on coroutines containing `co_return`, `co_yield`, and `co_await`, including a template parameterized awaitable. The file expects no diagnostics and exists for analyzer/CFG robustness. Integration role is warning-pass stability over coroutine lowering artifacts.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-unreachable-warning.cpp`
Purpose: checks `-Wunreachable-code` interaction with coroutine statements after a `noreturn` call. Ordinary expressions after `abort()` should warn, while coroutine statements themselves are treated specially and some warnings attach to the declaration containing `co_await`. Integration role is CFG/unreachable diagnostics over coroutine AST forms.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-vla.cpp`
Purpose: verifies VLAs are rejected inside coroutines and coroutine lambdas but accepted in ordinary functions. `foo` and the lambda each declare `int array[n]` before `co_return`, which should trigger the coroutine-specific VLA diagnostic. Integration role is enforcing VLA prohibition after coroutine detection.

## `sources/llvm-project/clang/test/SemaCXX/coroutine-win32x86.cpp`
Purpose: target-gated warning that coroutines are unsupported on 32-bit x86 MSVC ABI. The only interesting semantic event is `co_return` in `f()`, which triggers the warning rather than a hard error. Integration role is unsupported-target reporting.

## `sources/llvm-project/clang/test/SemaCXX/coroutine_handle-address-return-type.cpp`
Purpose: warns when a specialized `std::coroutine_handle<promise_type>::address()` returns something other than `void*`. The file then uses that handle type in an awaitable to ensure specialization participates in coroutine sema without crashing. Integration role is ABI/stdlib contract validation for handle specializations.

## `sources/llvm-project/clang/test/SemaCXX/coroutines.cpp`
Purpose: umbrella coroutine Sema test covering missing `coroutine_traits`, missing/ill-formed promise members, awaitable protocol validation, `co_yield`/`co_return` lookup, catch-handler restrictions, constexpr/deduced-return bans, operator `co_await` lookup in dependent and nondependent cases, allocator hooks, promise constructor selection, member-function `coroutine_traits` argument formation, and assorted warning behavior. Important symbols include the generic `coro<Promise>` return type, many `bad_promise_*` / `good_promise_*` structs, and FileCheck-based ordering checks. Integration role is the main regression net for coroutine semantics; risk is very high diagnostic coupling because many tests assert specific notes, access-control failures, and template-instantiation paths.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH10518.cpp`
Purpose: crash regression for invalid specialization syntax `class B<int>` on a primary class template plus dependent-base inheritance. Diagnostics are intentionally loose (`0-1` matches) because the real value is non-crash recovery. Integration role is parser/template recovery.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH121274.cpp`
Purpose: regression that `__PRETTY_FUNCTION__` in a lambda trailing-return `decltype` does not crash semantic analysis. The optional `__FUNCSIG__` branch covers the Microsoft spelling. Integration role is builtin string handling in lambda declarator contexts.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH170433.cpp`
Purpose: non-crash regression for overload resolution involving `_Atomic double` and a function template/default argument overload set. The file expects no diagnostics. Integration role is atomic type handling during overload resolution.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH173943.cpp`
Purpose: recovery test for C++98/03 parsing of explicit object parameter syntax and `constexpr`. The declaration of `f(this auto& self)` should trigger multiple legacy-mode diagnostics yet still leave a usable candidate note for `f();` in `g()`. Integration role is robust recovery from modern syntax in old language modes.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH49103-2.cpp`
Purpose: crash regression around `__make_integer_seq` with a forward-declared template argument. The diagnostic patterns are intentionally wildcarded. Integration role is builtin-template error recovery.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH67914.cpp`
Purpose: complex template-instantiation crash reproducer involving dependent aliases, masks, arrays, and static member calls. Important symbols are `Mask`, `Array`, `StaticArrayImpl`, `conditional_t`, and `load`; expected diagnostics are loose because the goal is stability under heavy dependent instantiation. Integration role is crash resistance in template sema.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH76228.cpp`
Purpose: regression for C++20 parenthesized initialization when members or bases are incomplete. `foo`, `bar`, arrays of `incomplete`, and derived aggregates all force incomplete-type diagnostics without crashing. Integration role is paren-init plus incomplete-type checking.

## `sources/llvm-project/clang/test/SemaCXX/crash-GH78388.cpp`
Purpose: intentionally malformed source stressing parser and sema recovery across typedefs, class declarations, anonymous namespaces, conversion operators, and template arguments. Expected diagnostics are wildcarded heavily. Integration role is pure crash coverage.

## `sources/llvm-project/clang/test/SemaCXX/crash-auto-36064.cpp`
Purpose: recovery test for invalid `auto` static data member initialization combined with later `decltype(c)` use. The file expects both “expected expression” and “deduced type requires an initializer” before a follow-on parse error in the `decltype` line. Integration role is auto-deduction failure recovery.

## `sources/llvm-project/clang/test/SemaCXX/crash-lambda-12645424.cpp`
Purpose: crash regression for a template-heavy expression `on(0) >> [] {}` that should simply fail overload resolution. Important symbols are the nested metaprogramming helpers and `rvalue_builder::operator>>`. Integration role is generic-lambda overload resolution stability.

## `sources/llvm-project/clang/test/SemaCXX/crash-lambda-weak-attr.cpp`
Purpose: regression that comparing a pointer to a weak member function inside a lambda constant expression does not crash and correctly rejects constant evaluation. Important detail is the runtime-only note for comparison against `[[gnu::weak]]` member `Weak::weak_method`. Integration role is constant evaluator handling of weak symbols.

## `sources/llvm-project/clang/test/SemaCXX/crashes.cpp`
Purpose: large miscellaneous crash/regression bucket for malformed templates, dependent bases, constructors, conversions, unknown names, and parser recovery. Important coverage spans old PRs like `_Rep` lookup, dependent base member access, invalid aggregate initializers, broken nested declarations, and malformed function bodies. Integration role is breadth-first non-crash protection across many Sema subsystems; study only case-by-case, since the file is not modeling one coherent feature.

## `sources/llvm-project/clang/test/SemaCXX/cstyle-cast.cpp`
Purpose: comprehensive semantic coverage for C-style casts, including the internal fallthrough between `const_cast`, `static_cast`, and `reinterpret_cast` behavior. Important symbols are deep typedef chains for qualifier-dropping, inheritance diamonds for base/derived conversions, member pointers, enum conversions, function pointers, and reference binding from null dereferences that intentionally warn for UB. Integration role is cast-classification correctness on LP64 targets; risk is ABI-sensitive diagnostics, especially for member-function pointer spellings.

## `sources/llvm-project/clang/test/SemaCXX/ctad-copy-init-list-narrowing.cpp`
Purpose: regression for class template argument deduction combined with nested `initializer_list` construction and narrowing checks. The custom `std::pair` / `std::map` scaffolding isolates that narrowing must still be diagnosed at the first relevant list-initialization layer, even when CTAD succeeds. Integration role is the interaction of deduction guides, aggregate-like list construction, and narrowing diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/ctad.cpp`
Purpose: CTAD regression suite covering parenthesized declarations, deduced class template specializations as NTTPs, alias-template CTAD, pack-based deduction guides, and non-type template parameters derived from values or `requires` expressions. Important namespaces are `GH39811`, `GH64347`, `GH123591*`, `GH127539`, `GH129077`, `GH129620`, `GH129998`, `GH136624`, and `GH131342`. Integration role is parser disambiguation plus deduction-guide generation across alias and NTTP contexts; risk is high for corner-case diagnostics like forming pointers to deduced specializations.

## `sources/llvm-project/clang/test/SemaCXX/cv-unqual-rvalues.cpp`
Purpose: verifies that non-class rvalues are not treated as cv-qualified for reference binding. The file feeds `const int` values produced by casts, `va_arg`, and non-type template parameters into `g(T_&)`, which must fail because the expressions are prvalues. Integration role is type-adjustment correctness for scalar prvalues.

## `sources/llvm-project/clang/test/SemaCXX/cxx-altivec.cpp`
Purpose: one-line target-specific attribute test for PowerPC AltiVec. A struct containing `__vector float` is annotated with duplicated `vecreturn`, and Clang must reject the repeated attribute. Integration role is attribute sema on an ABI-specific vector feature path.
