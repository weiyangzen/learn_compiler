## `sources/llvm-project/clang/test/SemaCXX/cxx1z-class-template-argument-deduction.cpp`
Purpose: broad C++17 CTAD semantic regression test, split by `#if ERRORS` so one mode exercises diagnostics and the other ensures no stray undefined-internal warnings. Important symbols are local stand-ins like `std::initializer_list`, `vector`, `tuple`, many explicit/implicit deduction guides, and issue-specific namespaces (`ambiguity`, `nondeducible`, `member_guides`, GH/PR namespaces). Integration role is front-end Sema coverage for deduction-guide selection, access control, dependent contexts, alias-template CTAD warnings, overload ambiguity, and crash regressions; risk areas are explicit-vs-copy-list init, dependent guide instantiation, access mismatches, and FIXMEs that mark behavior still under design.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-constexpr-lambdas.cpp`
Purpose: validates C++17 constexpr lambda rules across C++14/17/20 modes and the experimental constant interpreter, with `CPP14_AND_EARLIER` gating pre-C++17 behavior. Key coverage includes literal-type status of closures, implicit `constexpr` call operators, capture rules, conversion of captureless lambdas to function pointers, generic lambdas, structured-binding capture, and several GH/PR regressions. Integration role is semantic and constant-evaluation coverage; study the split diagnostics around `__cpp_constexpr` because the same construct intentionally changes from extension warning to valid behavior in later standards.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-copy-omission.cpp`
Purpose: checks guaranteed copy elision / materialization rules introduced in C++17, especially where deleted copy ctors or deleted dtors should still matter. Important symbols are `Noncopyable`, `Indestructible`, `Incomplete`, conversion wrappers, and expression forms like casts, conditionals, member/base/delegating construction, and `decltype`. Integration role is Sema validation for when prvalues avoid copies versus when xvalues, derived-to-base conversions, incomplete types, or cleanup requirements still force diagnostics; risk is subtle misclassification of materialization sites and temporary lifetime rules.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-decomposition.cpp`
Purpose: structured binding semantics test for C++17, including Clang extensions and many diagnostic edge cases. Key cases cover element-count checking, `_Complex` and vector decomposition extensions, constexpr/reference behavior, capture and scope rules, bit-fields, lambdas as binding targets, by-value array copies, and template instantiation paths. Integration role is Sema coverage for decomposition declarations; study notes are the extension-specific branches and the distinction between tuple-like/class/array decomposition diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-init-statement-template.cpp`
Purpose: minimal positive test that `if`/`switch` init-statements work inside templates. Important symbols are `Buffer<N>`, `parse`, and the two templated functions using `A a = parse(buffer)` in the init slot. Integration role is smoke coverage for templated parsing/sema of C++17 init-statements; low risk but useful as a parser/regression sentinel.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-init-statement-warn-unused.cpp`
Purpose: verifies uninitialized-value diagnostics for variables declared in `if` and `switch` init-statements. Important coverage is single and comma declarations versus assignment forms that should suppress warnings. Integration role is diagnostic plumbing between init-statement scoping and the uninitialized-analysis pass; risk is false positives/negatives when init declarations share syntax with comma expressions.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-init-statement.cpp`
Purpose: core C++17 init-statement semantics test for `if` and `switch`, including scope, redeclaration, constexpr evaluation, and lambda initializers. Important symbols are local redeclaration examples, `constexpr_if_init`, `constexpr_switch_init`, and scoping checks on names that must not escape. Integration role is parser+Sema+constant-evaluation coverage; study notes are that init-declaration scope extends through both arms / switch body and interacts with redeclaration errors.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-lambda-star-this.cpp`
Purpose: exercises C++17 `[*this]` capture semantics, cv-qualification propagation, nested lambdas, copy requirements, and delayed/MS parsing modes. Key symbols are `is_same`, multiple classes with deleted copy ctors, and nested lambdas that assert `decltype(this)` inside varying capture styles. Integration role is Sema coverage for synthesized closure fields and `this` semantics; risk is incorrect constness, accidental copies, and nested context propagation.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-noexcept-function-type.cpp`
Purpose: validates the C++17 change that exception specifications participate in function type, plus compatibility warnings in older modes. Important coverage includes redeclarations, function pointer assignment/deduction, dependent exception specs, ABI-compat mangling warnings, operator new/delete selection, and SFINAE on `throw(...)` / `noexcept(...)`. Integration role is type system + mangling + overload resolution coverage; study the `CompatWarning` and `OperatorDelete` namespaces for ABI and semantic consequences.

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-user-defined-literals.cpp`
Purpose: small system-header test for C++17 `string_view` literal suffix lookup. Important symbols are the injected `std::string_view` and `operator""sv`, then positive/negative uses under `using namespace std`. Integration role is literal-operator lookup and diagnostic coverage, especially interaction with system headers and suffix parsing.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-c99-designator.cpp`
Purpose: ensures `-Wc99-designator` controls both initializer-override and reorder diagnostics for C++20 designated initializers. Important symbols are trivial `struct X` examples intentionally overriding `.a` and reordering `.b` then `.a`. Integration role is warning-group wiring rather than deep semantics; risk is diagnostic-group drift.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-check-fptr-constraints.cpp`
Purpose: verifies that references to constrained functions fail when constraints are unsatisfied, even for function pointer formation and `decltype`. Key symbols are `S<T>::f(int) requires false` and uses through direct call, address-of, and `decltype(S<int>::f)`. Integration role is constrained lookup/Sema enforcement from P1972-style function references.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-constinit.cpp`
Purpose: one-line positive test that `constinit` can apply to a weak global. Important symbol is `constinit int a __attribute__((weak)) = 0;`. Integration role is a syntax/semantic smoke test for storage attributes plus `constinit`.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-ctad-type-alias.cpp`
Purpose: extensive C++20 alias-template CTAD test suite. Important symbols are many alias forms (`Bar`, `AliasXYpair`, `AFoo`, constrained aliases, alias chains, template-template arguments, NTTP aliases) plus explicit/implicit guides and expected-note scaffolding. Integration role is Sema coverage for synthesized alias deduction guides, constraints, explicit guides, aggregate guides, nested aliases, and crash regressions; risk is depth/index handling in transformed requires-clauses and guide generation for non-canonical alias RHS forms.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-decomposition.cpp`
Purpose: checks C++20 structured-binding capture category rules, especially how decomposed names behave when captured by copy or reference. Important symbols are `S`, tuple-like `tuple` with `std::tuple_size`/`tuple_element` specializations, and GH-specific ODR-use/capture regressions. Integration role is Sema coverage after C++20’s binding model changes; study the contrast between direct members, arrays, and tuple-like decomposition.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-default-compare.cpp`
Purpose: tests defaulted comparison operators in C++23 mode, mostly warning and overload-selection behavior. Important symbols are `Foo` with a `float` member triggering `-Wfloat-equal`, and GH102588 types that probe defaulted `==`/`<=>` interactions with const/non-const overload sets and explicit object parameters. Integration role is comparison synthesis and warning emission coverage; risk is picking the wrong subobject conversion/operator candidate.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-delayed-typo-correction-crashes.cpp`
Purpose: crash-regression test for delayed typo correction in the presence of coroutines and lambdas. Important symbols are `f2`, missing `task`, undeclared `v1`/`v2`, and the include of `std-coroutine.h`. Integration role is robustness of diagnostic recovery; the exact errors matter less than “do not crash while issuing them.”

## `sources/llvm-project/clang/test/SemaCXX/cxx20-designated-initializer-fixits.cpp`
Purpose: AST-diagnostic/fix-it test for reorder and duplicate designated initializer corrections. Important symbols are `CHECK:` lines consumed by `FileCheck`, plus aggregate examples with bit-fields, inheritance, and anonymous structs from prior aggregate tests. Integration role is diagnostic quality coverage: emitted fix-it ranges and replacements must match stable source locations.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-lambda-decltype-this.cpp`
Purpose: focused C++20 test for using `this` inside `decltype`/template parameter contexts within lambdas. Important symbols are the `PR45881` structs `A/B/C` and lambdas with dependent default NTTP/type expressions like `decltype(TT()(this))`. Integration role is parser/Sema correctness for dependent expressions involving `this` inside generic lambdas.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-p0388-unbound-ary.cpp`
Purpose: covers P0388 conversions between bounded and unbounded array references/pointers, comparing C++17 rejection with C++20 acceptance. Important symbols are overload sets in namespaces `One` through `Eight` that rank overloads involving `int(&&)[]`, `double(&&)[1]`, and nested array pointer types. Integration role is conversion ranking and list-initialization coverage; study the version-gated expected diagnostics to understand exactly what changed in C++20.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-using-enum.cpp`
Purpose: validates `using enum` across C++17 extension mode and C++20 proper. Important coverage includes namespace/class enums, incomplete/private/dependent enums, redeclarations, conflicts with other `using` declarations, and issue regressions like GH58057/GH147495. Integration role is lookup and access-control coverage; risk is name injection timing and dependent-type rejection.

## `sources/llvm-project/clang/test/SemaCXX/cxx20-warn-dangling-paren-list-agg-init.cpp`
Purpose: checks warnings for dangling references created by parenthesized aggregate initialization, contrasted with safe list-initialization lifetime extension. Important symbols are aggregates `A`, `B`, nested `C`/`D`, and calls/returns that intentionally produce dangling `int&&` or `const int&`. Integration role is warning analysis around C++20 paren-init aggregates; study the “same full-expression, so no warning” exceptions.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-assume-disabled.cpp`
Purpose: verifies `[[assume]]` is not compile-time-checked under `-fno-assumptions` or MSVC compatibility. Important symbol is `constexpr bool f(bool x) { [[assume(x)]]; }` plus `static_assert(f(false))`. Integration role is flag-controlled behavior gating.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-assume-print.cpp`
Purpose: AST printer test for `[[assume]]` spelling preservation. Important content is the `CHECK` script ensuring printed output contains `[[assume(true)]]`, `[[assume(2 + 4)]]`, and `[[assume(x == y)]]`. Integration role is pretty-printer stability.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-assume.cpp`
Purpose: main semantic test for the C++23 `[[assume]]` attribute, including extension warnings in C++20 mode and constant-evaluation behavior. Important symbols are templates/functions using `[[assume(cond)]]`, side-effectful expressions that must be ignored with warnings, constant-expression failures, concept interactions, parameter-pack rejection, and GH regressions. Integration role is attribute parsing, statement attachment, constexpr evaluation, and diagnostics; risk is distinguishing side-effectful assumptions from valid evaluable ones and preserving correct notes in template/constraint contexts.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-builtin-subscript.cpp`
Purpose: validates C++23 multi-argument subscript parsing/diagnostics for built-in types, vectors, matrices, enums, and MS `__declspec(property)` subscripts. Important symbols are `vec3`, `mat3`, `Prop::two/three`, and many bad forms like `p[1,2]` that should diagnose “expects exactly one argument.” Integration role is parser/Sema distinction between built-in, matrix, and property subscripting; risk is accidentally treating comma expressions as valid indices.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-init-statement.cpp`
Purpose: tests C++23 allowance of alias declarations in init-statements for `if` and both `for` forms. Important symbols are `using U = decltype([]{ return 42;})` as the positive case and `decltype([]{}.foo)` as an instantiation-triggered error. Integration role is parser/Sema coverage for the new init-statement grammar in templates.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-invalid-constexpr.cpp`
Purpose: covers P2448R2’s relaxed rule that a `constexpr` function may exist even if some executions can never be constant-evaluated, while still rejecting constexpr uses that actually take those paths. Important symbols are deliberately bad constexpr bodies (`2.0 / 0.0`, non-literal returns, non-constexpr member subobjects) and wrapper structs testing defaulted special members/`operator==`. Integration role is constant-evaluation and declaration-validity coverage; study which errors move from declaration time to use time.

## `sources/llvm-project/clang/test/SemaCXX/cxx23-static-callop-lambda-expression.cpp`
Purpose: checks C++23 `static` lambda call operators, especially conversion to function pointers and interaction with `consteval`. Important symbols are `lstatic` variants and assignments to `int (*)(void)`. Integration role is lambda lowering/Sema coverage; risk is incorrectly allowing address-taking of `static consteval` call operators.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-adl-only-template-id.cpp`
Purpose: exercises ADL-only template-id parsing and the ambiguity between template-id syntax and relational/comma expressions. Important symbols are namespace `N` overloads, calls like `f<int>(q)`, typo-correction examples, and invalid uses that force parser recovery. Integration role is parser+name-lookup coverage; study notes are that several diagnostics intentionally validate the chosen parse, not just lookup success.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-compat.cpp`
Purpose: C++17-vs-C++20 compatibility warnings for behavior changes around aggregates, UTF-8 literals, `explicit(bool)`, and `consteval` as a keyword. Important symbols are `A/B` aggregate examples, `u8` literal conversions, `explicit(C)(int)`, and `auto l = []() consteval {};`. Integration role is transition-warning coverage; risk is keeping feature-test macro behavior aligned with language mode.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-consteval-default-params.cpp`
Purpose: tests consteval/default-argument interaction, especially when lambdas hide immediate calls in default initializers or member initializers. Important symbols are undefined `consteval int undefined();`, `check_lambdas_used`, `InitWithLambda`, and GH62224/GH80630 regressions. Integration role is immediate-function propagation and default-argument evaluation timing; study the distinction between unused default initializers and ones forced by object/function construction.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-consteval.cpp`
Purpose: huge primary semantic suite for `consteval`. Important symbols include invalid declarations, address-taking restrictions, immediate invocation contexts, temporaries, allocation/lifetime, overrides, overloaded operators, default arguments, defaulted special members, lambdas, and many GH issue regressions. Integration role is central front-end coverage for immediate functions; risks cluster around “immediate context” detection, pointer-to-consteval rejection, constant-evaluation lifetimes/allocations, and special-member synthesis.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-constexpr-dynalloc-limits.cpp`
Purpose: checks constexpr dynamic-allocation resource limits using `-fconstexpr-steps=1024`. Important symbols are `std::allocator`, `std::construct_at`, `S<T>` allocating arrays, and `stack_array<N>()` to stress both heap and stack constant-eval limits. Integration role is evaluator limit enforcement and diagnostics; study the difference between oversized allocation rejection and step-limit exhaustion.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-constexpr-dynalloc.cpp`
Purpose: main constexpr dynamic-allocation semantics test for C++20/C++2c and both built-in and normal `operator new/delete`. Important symbols are a simplified `std::allocator`, `construct_at`, numerous bad allocation/deallocation/lifetime patterns, and GH regressions around temporary destruction and `if constexpr`. Integration role is constant evaluator object-lifetime and heap-model coverage; risk is mismatched deallocation kind, lifetime start/end, placement-new rules, and escape/leak detection.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-destroying-delete.cpp`
Purpose: validates C++20 destroying delete declaration rules, lookup, overload selection, accessibility, inheritance conversions, and delete-from-new behavior. Important symbols are `std::destroying_delete_t`, many `operator delete` signatures, and namespaces for conversion/selection/access regressions. Integration role is Sema coverage for a very specific ABI-affecting feature; study the required first-parameter type and optional extra parameters, since many diagnostics hinge on that exact signature shape.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-explicit-bool-deferred.cpp`
Purpose: regression test that `explicit(bool)` expressions in constrained constructors are instantiated only when needed. Important symbols are `same_as`, `do_not_instantiate`, and `T` with `explicit(do_not_instantiate<X>())`. Integration role is deferred-instantiation correctness; risk is premature template instantiation during overload set formation.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-explicit-bool.cpp`
Purpose: comprehensive test for `explicit(bool)` on constructors, conversion operators, and deduction guides across pre/post-C++20 parsing. Important symbols are many templated `A/B/C/...` cases, `enable_ifv`, `is_same`, pack folds, guide explicitness, and P1401 narrowing rules for converted constant expressions to `bool`. Integration role is parser, overload resolution, CTAD, and conversion-semantics coverage; study notes are the copy/direct/list-init distinctions and the many “not a candidate because explicit” expected notes.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-initializer-aggregates.cpp`
Purpose: large semantic suite for C++20 designated initializers and aggregate changes relative to C++17. Important symbols are aggregate vs user-declared-ctor examples, reorder/override/mixing diagnostics, base-class and union cases, overload resolution/SFINAE with designated inits, and GH-specific nested/anonymous-union ordering cases. Integration role is aggregate-init semantics plus warning-group behavior; risk is declaration-order enforcement, brace elision, and overload viability filtering for designators.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-default-ctor-assign.cpp`
Purpose: checks the C++20 rule that captureless lambdas get defaulted default construction/assignment, while capturing lambdas do not. Important symbols are `no_capture`, `capture_default`, and `explicit_capture` using `decltype(x)` construction/assignment. Integration role is closure special-member synthesis coverage.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-lambda-equals-this.cpp`
Purpose: tiny positive regression for `[=, this]` capture. Important detail is deleted copy ctor on `A`, ensuring `[=, this]` does not copy the object, while member access verifies the capture still binds correctly. Integration role is semantic smoke test for the C++20 capture syntax.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-ms-no-unique-address.cpp`
Purpose: tests MSVC-specific `[[msvc::no_unique_address]]` acceptance/rejection and cross-target behavior. Important symbols are invalid applications to globals/functions/types/bit-fields, duplicated attributes, `__has_cpp_attribute(no_unique_address)`, and layout-compatibility assertions. Integration role is target-conditional attribute handling; risk is inconsistent Windows-vs-non-Windows parsing and ABI/layout modeling.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-no-unique-address.cpp`
Purpose: same shape as the MSVC test but for standard `[[no_unique_address]]`, accepted on GNU targets and warned unknown on Windows in this test setup. Important coverage is valid member usage versus invalid globals/functions/bit-fields/type positions. Integration role is attribute appertainment diagnostics and target gating.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-nttp-printing.cpp`
Purpose: verifies diagnostic printing for class-type non-type template arguments, especially truncation/escaping of string-like payloads. Important symbols are `Str<N>`, `ASCII<V>`, and mismatched calls to `Foo/Bar/Meow` producing readable expected notes. Integration role is diagnostic formatting quality rather than semantics.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-pointer-to-const-ref-member.cpp`
Purpose: regression for calling ref-qualified member functions through pointer-to-member on prvalues. Important symbols are `X::ref`, `cref`, `cvref`, plus both direct-call and `(obj.*pmf)()` forms. Integration role is overload/ref-qualifier enforcement consistency.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-template-lambdas.cpp`
Purpose: exercises C++20 explicit template parameter lists on lambdas, including older-mode extension behavior. Important symbols are generic and NTTP lambda templates, shadowing checks, default template arguments using locals/globals, requires/noexcept on lambda templates, and GH regressions about lambdas as default template args. Integration role is parser/template instantiation coverage; risk is capture handling for template parameter defaults and extension-mode diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-three-way-comparison.cpp`
Purpose: early semantic coverage for `operator<=>`, including declaration constraints, rewrites to relational operators, and comparison-category behavior. Important symbols are invalid free/member declarations, `PR44786` redeclaration, `PR44325` rewrite behavior, and `GH137452` defaulted `<=>` deletion on vector members. Integration role is overload validity and rewrite machinery; study the warning/note expectations around deleted defaulted comparisons.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-user-defined-literals.cpp`
Purpose: C++20 numeric and chrono user-defined literal tests, including class-template literal operator interactions. Important symbols are `chrono::day/year` operators `d` and `y`, plus `ignore_class_udl_for_numeric_literals` templates that ensure numeric literal parsing ignores class NTTP literal operators in specified cases. Integration role is literal lookup and numeric tokenization coverage.

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-virtual-base-used.cpp`
Purpose: positive regression for a prior assertion involving qualified member access through a virtual base. Important symbols are `A`, `B : virtual A`, `X : B`, and `x.B::y = 1`. Integration role is robustness of member access / base path handling.

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-ast-print.cpp`
Purpose: AST-printer test for C++23 placeholder type constructions like `auto(x)`, `auto{x}`, `decltype(auto)(y)`, and template-template-id constructions. Important symbols are `CHECK` lines validating printed spellings for direct-init, list-init, and `new` expressions involving placeholders. Integration role is printer fidelity after semantic deduction.

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-consteval-if.cpp`
Purpose: tests `if consteval` / `if !consteval` semantics in C++23, especially return-type deduction and immediate-context warnings. Important symbols are `f/g/h/i`, the “always true in an immediate context” warning, and a discarded `if constexpr(false)` block showing that immediate invocation can still appear in discarded code. Integration role is parser/semantic handling of the new statement form; risk is wrong branch-context classification during return deduction.
