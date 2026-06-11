## `sources/llvm-project/clang/test/SemaTemplate/instantiate-type.cpp`
Exercises template instantiation of GNU `typeof` in both type and expression forms. Key symbols are `X<T>::typeof_type`, `X<T>::typeof_expr`, overload set `f(int)` / `f(...)`, and the `rdar13094134::X` local typedef that intentionally references unknown `Y`; it depends on `%clang_cc1 -verify` and Clang `typeof` support. Integration role is semantic regression coverage for dependent `typeof` substitution and deferred diagnostics; risk is diagnostic wording / timing changing around dependent lookup inside local anonymous structs.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-typedef.cpp`
Covers instantiation-time failures for dependent typedefs that form invalid types. `add_pointer<T>::type` is valid for object types, rejects references (`T = int&`), and later drives return-type conversion diagnostics in `test2` / `test3`; dependency is plain template semantic checking under `-verify`. Study note: this separates “typedef itself is ill-formed on substitution” from later use-site conversion failures, so it is a targeted regression for when Clang emits each error.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-typeof.cpp`
Checks that `__typeof(buffer)` is treated as potentially evaluated when needed in a lambda capturing a VLA-like array. Important pieces are `f(T n)`, `int buffer[n]`, and `__typeof(buffer) x` under `-std=c++11`; dependency is Clang’s C++ VLA extension and GNU `__typeof`. Integration role is ensuring template instantiation preserves constant-expression diagnostics through `typeof`; risk is behavior drift if `typeof` evaluation rules or lambda capture handling change.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-using-decl.cpp`
Large regression suite for template instantiation of `using` declarations across inheritance, overload resolution, static contexts, and language modes. Symbols include `using A<T>::f`, `using Base2::Visit`, `using Base<Scalar>::field/method`, unresolved member/template lookups, and multiple namespaces for specific PRs; dependencies are C++98/C++11 mode splits and `-verify`. Integration role is broad semantic coverage for bringing base members into dependent derived scopes; main risk is very brittle notes/errors because overload sets and lookup categories are sensitive to Sema refactors.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-var-template.cpp`
Validates variable template instantiation, constant evaluation, recursion, and malformed specializations in C++14 (`-std=c++1y`). Key symbols are `pi`, `tau`, `var`, instantiation-dependent `b<T> = a<sizeof(sizeof(f(T())))>`, invalid explicit specialization syntax in `PR24483`, recursive `g<B>`, and partial specialization insertion in `InvalidInsertPos`. Integration role is regression coverage for variable templates as first-class template entities; risks are mode-sensitive diagnostics and recursive-instantiation wording.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-backtrace.cpp`
Tests template backtrace quality when instantiating undefined templates and substitution failures. The chain `A` <- `B` <- `C` <- `D` <- `E` <- `F`, plus `G` and `PR13365::Deduce`, drives notes for both class instantiation and function template substitution; dependency is `-verify` backtrace output. Study note: this file is mainly about diagnostic stack shape, so line movement or note count changes are high-risk.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-1.cpp`
Checks default template argument instantiation for types built from `T`, including references, arrays, function pointers, and specialization matching. Important symbols are `Def1`..`Def6`, especially invalid default `const T*` when `T` is a reference and specialization selection against substituted defaults. Integration role is regression coverage for canonicalization of substituted defaults before matching explicit specializations; risk is subtle canonical-type changes breaking expected specialization picks.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-2.cpp`
Targets non-type template parameter defaults and argument conversion rules across pre-C++20, C++17, and C++20. `Constant<T, Value>` is instantiated with references, pointers, functions, mismatched function types, and `float` to probe evolving standard rules; dependencies are multiple `RUN` lines with different verify prefixes. Integration role is compatibility coverage for standard-version-dependent NTTP conversion diagnostics; risk is date-sensitive standard wording changes showing up as note churn.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-3.cpp`
Minimal positive test showing that a default template argument `U = A<T*>` is instantiated and used as a base class. Symbols are `A<T*>`, `B<T> : U`, and specialized `A<int*>` / `A<float*>`; dependency is only successful semantic instantiation. Study note: this is a sanity/regression anchor for default-argument base substitution without diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-dependence.cpp`
Exercises substitution into constructs that are instantiation-dependent but not fully dependent, especially `void_t`, qualifiers, base classes, and dependent member expressions. Important areas are `PR24076` (`decltype(declval<T>() + 1)`), `PR46791` partial specializations with `void_t`, `TypeQualifier`, `BaseClass1`, and `MemberOfInstantiationDependentBase`; dependency is `-std=c++23`. Integration role is deep Sema coverage for “substitute now vs defer” decisions; risk is high because many cases distinguish parser dependence, semantic dependence, and overload/partial ordering.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-defarg.cpp`
Validates template-depth limiting through recursive default function arguments. `S<N>::f(int n = S<N-1>::f())` plus explicit instantiations up to `S<2048>` depend on `-ftemplate-depth=128` and `-ftemplate-backtrace-limit=4`. Integration role is guarding Clang’s recursion cutoff and backtrace compression specifically for default-argument instantiation, not class inheritance.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-default.cpp`
Regression for default template-depth overflow via infinitely-recursive inheritance `X<N,T> : X<N+1,T*>`. Dependencies include `-ftemplate-backtrace-limit=2`, unsupported ASan/NetBSD/Windows-gnu annotations, and optional UBSan warning suppression. Study note: purpose is less semantic correctness than ensuring graceful failure without stack blowup.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-exception-spec.cpp`
Checks recursion-depth limiting inside exception specifications. `X<N>::go` has `noexcept(noexcept(X<N+1>::go(a)))`, driven under C++11 exceptions with `-ftemplate-depth=16`; diagnostics must mention exception-spec instantiation. Integration role is targeted coverage for a non-body instantiation path that used to recurse differently than normal substitution.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst-2.cpp`
Small test for recursion-depth failure during substitution in an overloaded operator template. `operator+` forms `S<T() + T()>`, and `s + s` with `S<0>` under `-ftemplate-depth=2` forces recursive substitution. Risk is primarily diagnostic text/count stability.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst.cpp`
Analogous depth test for trailing-return-type substitution recursion. `auto f(T t) -> decltype(f(t))` under C++11 recurses when called with `S{}`; dependency is template-depth limit `2`. Integration role is ensuring depth checks also trigger in `decltype`-based return deduction paths.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth.cpp`
Dual-mode regression for template-depth overflow in either class inheritance or exception specs, depending on `NOEXCEPT`. Important symbols are `X<T> : X<T*>` and `S() noexcept(noexcept(S<S>()))`; dependencies are multiple `RUN` lines, one via driver flag spelling `-ftemplate-depth-5`. Study note: this also covers driver/frontend option plumbing, not just Sema.

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-order.cpp`
Tests ordering of substitutions between return type SFINAE and parameter-type hard errors. `f<int>(0)` should SFINAE away because failure is in return type, while `g<int>(0)` hard-errors because `A<int>::X` substitution occurs in a parameter type. Integration role is precise conformance coverage for when substitution failure is soft vs hard.

## `sources/llvm-project/clang/test/SemaTemplate/issue150.cpp`
Covers core issue 150 and related template-template-parameter default-argument substitution. Symbols include `IM`, `A<s>`, `X<Z,TT>`, `interval_set`, and `ZZZ`; dependencies are standard template-template parameter semantics with defaults. Integration role is regression coverage for reusing and partially replacing nested defaults inside TT parameters; risk is canonicalization/detail changes in TT matching.

## `sources/llvm-project/clang/test/SemaTemplate/lambda-capture-pack.cpp`
Tests pack expansion behavior in lambda captures and a warning path through a generic lambda in constexpr context. `check_sizes<T...>([=]{...}...)` contrasts per-element capture with `[=]{((void)&v,...);}` capturing all pack elements; `PR41576` checks instantiation notes and comma warnings. Integration role is template/lambda pack semantics in C++20; risk is capture-layout assumptions and warning wording.

## `sources/llvm-project/clang/test/SemaTemplate/late-parsing-eager-instantiation.cpp`
Regression suite for eager instantiation behavior that still must surface diagnostics through late-parsed constructs. The first half uses `visit([](auto buffer) -> char { buffer->data(); })` inside `ArrayBuffer::data`, and the second uses `Awaiter::await_suspend` with `coroutine_handle<Promise>::promise()` returning a dereferenced null. Integration role is ensuring template bodies/lambdas are instantiated far enough to diagnose during semantic analysis; risks are tied to delayed parsing and warning timing.

## `sources/llvm-project/clang/test/SemaTemplate/lookup-dependent-bases.cpp`
MS-compatibility regression for unqualified lookup into dependent bases, including nested classes. Symbols are `A<T>::D`, `B : A<T>`, and nested/base combinations in `nested_nodep_base` / `nested_dep_base`; dependency is `-fms-compatibility`. Integration role is verifying Microsoft-extension lookup warnings and accepted/rejected edge cases, especially for inner classes with dependent bases.

## `sources/llvm-project/clang/test/SemaTemplate/make_integer_seq.cpp`
AST-dump test for builtin template `__make_integer_seq`, both concrete and dependent. Important symbols are aliases `test1`..`test5`, templates `C`, `D`, `E`, `F`, `G`, `H`, and extensive `FileCheck` expectations over `TemplateSpecializationType` nodes; dependencies are `-ast-dump`, C++23, and `FileCheck`. Integration role is ABI/tooling-relevant because it fixes the AST shape and sugar/canonical layering of this builtin.

## `sources/llvm-project/clang/test/SemaTemplate/matrix-type.cpp`
Covers template interaction with Clang’s `matrix_type` attribute under `-fenable-matrix`. It tests invalid dependent operands (`T` / `C` used as values), zero/negative/too-large dimensions, deduction through aliased matrix types, overload ambiguity, arithmetic dimension expressions, and partial specializations on matrix types in `Deduction`. Integration role is extension-specific Sema coverage plus template argument deduction over attributed types; risk is high because attribute semantics and type-printing are extension-only and brittle.

## `sources/llvm-project/clang/test/SemaTemplate/member-access-ambig.cpp`
Exercises ambiguous/incorrect member access in templates, especially around dependent bases and member pointers. `X::g` intentionally misparses `m.f<int>()`, `PR11134` covers `using Base::member` conflicting with a local member, and `AddrOfMember::S<T>::f` distinguishes normal member vs static member address formation. Study note: integration role is mostly recovery/diagnostic quality around template-dependent member access ambiguities.

## `sources/llvm-project/clang/test/SemaTemplate/member-access-expr.cpp`
Broad suite for member access expressions through qualified bases, typedef-named bases, conversion operators, pseudo-destructors, overload selection, and static-member misuse. Key areas include `x.Base::f0()`, `x.CrazyBase::f0()`, `value.operator T()`, `ptr->T::~T()`, `X5<T>::f/g`, and several PR regressions. Integration role is core template semantic coverage for member-access parsing plus post-instantiation checking; risk is mixed mode behavior (C++98 vs C++11) and note locations.

## `sources/llvm-project/clang/test/SemaTemplate/member-function-template.cpp`
Positive/negative coverage for member function templates, overload resolution, taking addresses of specializations, incomplete-type access through `->`, and TT-parameter member templates. Symbols are `X::f0/f1`, `Functor::operator()`, `X1<T>::get<U>`, and nested namespaces `TTP` / `PR7387`. Integration role is ensuring member-template overload selection and pointer-to-member formation behave the same through direct call and address-taking contexts.

## `sources/llvm-project/clang/test/SemaTemplate/member-inclass-init-value-dependent.cpp`
Simple codegen-oriented regression for in-class member initializers that are value-dependent. `foo<Flags>::value = Flags && 0` and `T<int>::s = 0` are instantiated under `-emit-llvm-only`, so the goal is “accept and lower” rather than diagnostics. Study note: this is useful when tracking whether value-dependent initializers are instantiated too early or mishandled in IR generation.

## `sources/llvm-project/clang/test/SemaTemplate/member-initializers.cpp`
Minimal no-diagnostic test for constructor member-initializer ordering in class templates and derived templates. `A<T>() : j(10), i(10)` and `B<T>() : A<T>()` exercise templated constructors without any special diagnostics. Integration role is basic sanity coverage for templated member initializer lists.

## `sources/llvm-project/clang/test/SemaTemplate/member-specialization.cpp`
Checks explicit specialization of a member function template inside a class template in C++17. `X<T,U>::as<V>()` has a primary template returning `V::error` and an in-class explicit specialization `as<U>()` returning `u`; `f` proves lookup/selection works for `X<int,int>`. Risk is conformance-sensitive because in-class member-template specializations are a narrow area.

## `sources/llvm-project/clang/test/SemaTemplate/member-template-access-expr.cpp`
Exercises use of the `template` keyword in member access expressions, explicit destructor calls on dependent types, overload sets mixing template and non-template members, and dependent base qualification. Symbols include `t.template get<U>()`, `t.U::template get<int&>()`, `a_.~A<T>()`, `X1::f1/f2`, `X4::f` with `sizeof(X3<U>().U::m)`, and `this->f<T*>()`. Integration role is parser/Sema coordination for dependent member-template syntax; risk is recovery and pretty-printing of `template` tokens.

## `sources/llvm-project/clang/test/SemaTemplate/metafun-apply.cpp`
Classic metaprogramming regression for dependent nested template lookup via `MetaFun::template apply<T>::type`. `add_pointer`, `add_reference`, and `bogus` distinguish successful substitution, invalid reference formation for `void`, and misuse where `apply` is not a template. Integration role is ensuring the `template` disambiguator and nested-type extraction diagnose correctly at instantiation sites.

## `sources/llvm-project/clang/test/SemaTemplate/missing-class-keyword-crash.cpp`
Small recovery test for a malformed template parameter list missing `class`/`typename`. `template <Foo> class Bar {}` should produce unknown-type and non-type-template-parameter diagnostics without crashing, then `Bar<G>` should be interpreted consistently. Integration role is parser recovery robustness.

## `sources/llvm-project/clang/test/SemaTemplate/missing-typename.cpp`
Tests diagnostics when dependent type names are used without `typename`, including MSVC compatibility warnings vs normal errors. Key cases are casts like `(BASE_CLASS::BASE_VALUE &)rValue`, chained dependent calls in `special_position_wrapper`, and ambiguous parses in `PR8446_3`; dependencies are `-fms-compatibility` and C++11. Study note: this file is mostly about producing the right recovery path and message, not accepting the code.

## `sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-class-scope.cpp`
MS extensions regression for explicit specialization of member class templates inside class scope. `A::X<T>` and `B<T>::X<U>` are specialized after/ before instantiation, with checks for incomplete nested types, redefinition, and template-parameter-dependent specialization syntax; dependency is `-fms-extensions` with optional delayed parsing. Integration role is compatibility behavior specific to Microsoft mode; risk is high because standard C++ rejects many of these forms.

## `sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-duplicate.cpp`
Focused MS-compatibility test for duplicate explicit instantiations seen through a typedef alias. `template class A<int>;` followed by `template class A<TInt>;` should warn and ignore the duplicate as a Microsoft extension. Integration role is driver/Sema compatibility for canonicalized template arguments.

## `sources/llvm-project/clang/test/SemaTemplate/ms-delayed-default-template-args.cpp`
Tests Microsoft-style delayed lookup of default template arguments referencing types declared later. Positive cases include namespace/class-scope `Baz`, while negative cases intentionally remain rejected (`Bar<Weber>`, `ns::Bar` before namespace declaration, undeclared NTTP types/args). Integration role is very specific compatibility coverage for `-fms-compatibility`; risk is lookup timing changes.

## `sources/llvm-project/clang/test/SemaTemplate/ms-function-specialization-class-scope.cpp`
Large MS extension suite for explicit specialization of member function templates inside class scope, including constructors and static/non-static context rules. Symbols include `A::f`, `B<T>::f`, `TemplateClass::specialized_member_template`, `UsesThis::A` / `D` / `E`, and many checks for `this`, member access, address-of-member, and objectless calls. Integration role is compatibility plus semantic correctness after specialization is attached; risk is extremely high because many diagnostics depend on whether the body is treated as static/non-static and on base lookup.

## `sources/llvm-project/clang/test/SemaTemplate/ms-if-exists.cpp`
Exercises MS `__if_exists` / `__if_not_exists` with templates. It covers non-dependent names (`Nontemplate::type`, `Nontemplate::value`), ignored dependent checks (`T::X`, `T::bar`), and illegal parameter-pack uses. Integration role is extension-specific parsing and conditional declaration emission; main risk is that dependent cases are intentionally ignored with warnings, so behavior is nonstandard and easy to regress.

## `sources/llvm-project/clang/test/SemaTemplate/ms-lookup-template-base-classes.cpp`
Comprehensive regression file for Microsoft unqualified lookup into dependent base classes across methods, static methods, default arguments, friends, locals, lambdas, type lookup, and partial specializations. Important symbols are repeated `A<T>` / `B<T>` patterns, plus namespaces like `PR16014`, `typedef_in_base`, `template_in_base`, and `UseUnqualifiedTypeNames`; dependency is `-fms-compatibility`. Integration role is a major compatibility contract for Clang’s MSVC mode; risks are lookup ambiguity, wrong typo correction, and warning/error balance.

## `sources/llvm-project/clang/test/SemaTemplate/ms-sizeof-missing-typename.cpp`
MS-compat diagnostic tests for missing `typename` (and sometimes `template`) inside `sizeof` expressions. `type_f/g/h`, `nested_sizeof::Foo`, and `ambiguous_missing_parens::f` check when Clang warns vs errors and how it diagnoses the parse after inserting `typename`. Integration role is parser recovery quality for a common template mistake under MSVC mode.

## `sources/llvm-project/clang/test/SemaTemplate/ms-unqualified-base-class.cpp`
Tests Microsoft-extension acceptance of unqualified base-class constructor initializers in class templates, and contrasts it with conforming C++20 rejection. `Derived() : Base() {}`, `AggregateDerived(T) : AggregateBase{4}`, `Vec`-based examples, and conforming `ConformingBase<T>` show both extension and standard forms; dependencies are version-specific verify prefixes and optional delayed parsing. Integration role is compatibility plus transition behavior as standards tighten the rule.

## `sources/llvm-project/clang/test/SemaTemplate/nested-deduction-guides.cpp`
Covers explicit deduction guides for nested class templates and a complex namespace (`GH94614`) ensuring dependent aliases in outer/inner scopes participate correctly. `A<void>::B b = 123` validates nested guide `template<typename U> B(U) -> B<U>`, while `Outer<char,int>::Inner` constructors test dependent alias names like `Trouble`, `Trouble2`, and `Paranoid::Trouble5`. Integration role is CTAD for nested templates and scope hygiene; notable risk is accidental injection of alias declarations into the TU, explicitly tested.

## `sources/llvm-project/clang/test/SemaTemplate/nested-implicit-deduction-guides.cpp`
Exercises implicit deduction guides for nested class templates in C++20, including defaulted template parameters, NTTP constraints, concepts, requires-clauses, and initializer-list-style construction. Key symbols are `S<T>::N`, `default_ftd_argument::B`, `non_type_param::B`, `concepts::B`, `requires_clause::B`, and failing constrained `nested_init_list<int>::concept_fail`. Integration role is CTAD synthesis for nested templates; risk is guide generation and constraint propagation.

## `sources/llvm-project/clang/test/SemaTemplate/nested-incomplete-class.cpp`
Positive regression showing a nested class declared inside a class template can be used as a return type before its out-of-line definition is provided. `foo<T>::bar` is forward-declared, used in `fn()`, then defined later with a constructor; dependency is straightforward template/nested-class completion. Study note: this guards against premature incomplete-type errors.

## `sources/llvm-project/clang/test/SemaTemplate/nested-linkage.cpp`
Tiny no-diagnostic test for nested linkage specifications around templates: `extern "C" { extern "C++" { template<class C> C x(); } }`. Integration role is parser/AST sanity for linkage nesting with templates.

## `sources/llvm-project/clang/test/SemaTemplate/nested-name-spec-template.cpp`
Wide-ranging regression file for `template` in nested-name-specifiers, dependent template names, qualified function-template misuse, unresolved `using`, dependent transforms, and C++17 pack substitution. Important symbols include `M::template Promote<int>`, `N::template B<T>`, `has_xxx0_substitute<typename V::template xxx<>>`, `Y<X,int>`, `s<T>::template n<T>::*`, and `using typename A<T>::B`. Integration role is parser/Sema handling of `template` as a disambiguator in nested names; risk is high because many cases depend on exact syntactic classification.

## `sources/llvm-project/clang/test/SemaTemplate/nested-template.cpp`
General nested-template regression suite: nested classes, out-of-line definitions for member templates and nested classes, partial specializations, template-template parameters, invalid member variable templates, and several PRs. Symbols include `Outer<T>::Inner0/Inner1/ReallyInner`, overloaded `bar`, `X0<T*>::f`, `X2<T>::Inner`, `Foo::SomeField`, and `RefPack::A<k>().f(arr)`. Integration role is broad AST/Sema coverage for nested template declarations/definitions; risks are out-of-line matching and overloaded dependent members.

## `sources/llvm-project/clang/test/SemaTemplate/non-integral-switch-cond.cpp`
Single-purpose negative test: instantiating `foo<T>::run` where `switch (Bad)` uses a non-integral member type. Integration role is ensuring template instantiation still enforces basic statement semantic rules and points at the instantiated switch condition.

## `sources/llvm-project/clang/test/SemaTemplate/nss-recovery.cpp`
Recovery test for nested-name-specifier handling after an undeclared identifier inside `decltype(undef())::Type`. Purpose is to avoid cascaded bogus “missing typename” style errors; integration role is diagnostic recovery quality.

## `sources/llvm-project/clang/test/SemaTemplate/operator-function-id-template.cpp`
Positive test for template-ids on operator function names. It covers explicit specialization of `operator==`, global qualified calls `::operator==<0,int>`, and member operator template access via `a.template operator+<T>(x)` / `a.A::template operator+<T>(x)`. Integration role is parser/Sema correctness for operator-function-id templates, which are easy to mishandle in dependent contexts.

## `sources/llvm-project/clang/test/SemaTemplate/operator-template.cpp`
Checks overloaded operator templates where one parameter uses a dependent qualified type, plus C++20 partial ordering with rewritten `<=>`. `operator==(A<X>, typename A<X>::Y)` is accepted, `operator==(B<X>*, typename B<X>::Y)` is rejected because neither operand is class/enum, and `CompareOrdering` ensures reversal is considered in partial ordering. Integration role is operator template declaration validity and overload resolution.

## `sources/llvm-project/clang/test/SemaTemplate/overload-candidates.cpp`
Diagnostic-focused suite for rejected function template candidates. It covers conflicting deduction (`min`), missing explicit template args (`dyn_cast`), invalid template-template / NTTP args (`get`), substitution failures (`get_type`), member template candidates, and `enable_if`-style rejection diagnostics in multiple formulations. Integration role is user-facing candidate-note quality during overload resolution; risk is message drift.

## `sources/llvm-project/clang/test/SemaTemplate/overload-uneval.cpp`
Positive regression that overload resolution remains unevaluated in certain contexts. `Wibble<T>::It::operator B*()` relies on `concrete` containing an invalid-looking array bound expression that should not be instantiated merely by using `operator!=`. Integration role is preventing premature instantiation from overload resolution.

## `sources/llvm-project/clang/test/SemaTemplate/overloaded-functions.cpp`
Tests explicit template argument resolution among overloaded function templates with different parameter kinds. Anonymous-namespace `Foo` and global `Bar` each have `<bool, typename>` and `<int size>` overloads; `Foo<-1>()` / `Bar<-1>()` must select the `int` version and produce a negative-array diagnostic with proper instantiation note. Integration role is explicit-template-argument overload selection.

## `sources/llvm-project/clang/test/SemaTemplate/pack-deduction.cpp`
Large suite for variadic pack deduction and pack-length mismatch diagnostics. It covers nested pack patterns (`f1`, `f2`), substitution failure with `A<Ts...>`, expression packs in `decltype`, partial-specialization-related pack use, fully expanded NTTP packs in member templates, mixed fixed/variadic packs, explicit specialization of nested templates, and alias-pack bugs (`GH17042`). Integration role is core pack deduction semantics; risk is very high because many notes depend on exact pack-length reasoning.

## `sources/llvm-project/clang/test/SemaTemplate/partial-order.cpp`
Exercises partial ordering of class template partial specializations under modern rules, including constraints and class NTTPs. `hana_enable_if_idiom::B`, `GH132562` conversions between structural and scalar NTTPs, and `GH51866::Trait` with ambiguous constrained partial specializations are the key areas; dependency is `-std=c++26`. Integration role is conformance coverage for newer ordering rules and constrained specializations.

## `sources/llvm-project/clang/test/SemaTemplate/partial-spec-instantiate.cpp`
Regression suite for instantiating partial specializations and ensuring the correct specialization context is used. It covers `X2<U*>` calling specialized `X<char>::g`, inherited members through partial specializations, narrowing of bool NTTPs, implicit constructor instantiation through wrapper/container conversion, alias-template-based specialization selection, and nested member template partial specialization in `GH60778`. Integration role is instantiation correctness after specialization matching; risk is wrong template-argument mapping between primary and specialization.

## `sources/llvm-project/clang/test/SemaTemplate/pr47676.cpp`
AST-dump regression for dependent casts to AltiVec vector types on PowerPC. `f(T *tp)` performs both `(__vector int)(*tp)` and `(__vector int)*tp`, then instantiates with `__vector float` and `double` to distinguish bitcast vs splat behavior; dependencies are target triple, `+altivec`, `-ast-dump`, and `FileCheck`. Integration role is backend-/ABI-adjacent because it fixes the semantic cast kind chosen during instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/pr52909.cpp`
Concepts/requires diagnostic regression for member access expressions that name member functions rather than call them, or address overloaded members. `Beginable`, `foo(T) requires requires { {t.begin} -> True; }`, `C<A>` with `T::begin`, and `&T::f` all ensure notes explain why the requires-expression is invalid. Integration role is constraint diagnostic quality in template contexts.

## `sources/llvm-project/clang/test/SemaTemplate/pr52970.cpp`
Positive regression for parsing/semantic handling when `.` follows a function name or pointer-like type in SFINAE and concepts. `decltype((t.a.b, true))` must treat `a` as a function in `Bad`, and `decltype((t.begin(), true))` must reject pointer member access cleanly for `Bad = Holder<Incomplete>*`; C++20 concepts versions mirror the same behavior. Integration role is recovery and correct classification of member access chains.

## `sources/llvm-project/clang/test/SemaTemplate/pragma-ms_struct.cpp`
Simple layout-related template test under `#pragma ms_struct on` for i686 Apple target. `foo<x>` has `long long` plus `int`, and `sizeof(foo<0>) == 16` is asserted via array bound. Integration role is ABI/layout coverage for pragma effects surviving templating.

## `sources/llvm-project/clang/test/SemaTemplate/qualified-id.cpp`
Small suite for qualified-ids in template contexts. It covers qualified dependent types in parameters (`a::C<T>`), access to namespace/class members through qualification, using-directive exposed functions (`detail::f`), and an invalid nested-name-specifier on a forward declaration within `Outer2`. Integration role is parser/Sema correctness for qualified names inside and around templates.

## `sources/llvm-project/clang/test/SemaTemplate/qualified-names-diag.cpp`
Diagnostic check for assignment failure between differently-typed `std::vector` instantiations, using one qualified and one unqualified template name via `using namespace std`. Purpose is mostly diagnostic spelling and overload-note quality around qualified template names, not template semantics themselves.

## `sources/llvm-project/clang/test/SemaTemplate/rdar9173693.cpp`
Recovery test for typo correction in a dependent context with undeclared `assert_arg_pred`. `assert_not_arg` intentionally references `assert_arg_pred<Pred>::type` when only `assert_arg_pred_impl` exists, expecting both typo-correction and NTTP-expression diagnostics. Integration role is robust error reporting in malformed template declarations.

## `sources/llvm-project/clang/test/SemaTemplate/recovery-crash-cxx20.cpp`
C++20 recovery tests for malformed template-id parsing in `decltype`/constexpr static initializers. `a<0>(0)` and `test<1>()` refer to non-templates and must diagnose cleanly while preserving inferred boolean/int behavior in later use. Integration role is crash prevention and parser recovery in newer grammar paths.

## `sources/llvm-project/clang/test/SemaTemplate/recovery-crash.cpp`
Mixed crash-recovery regressions for template parsing and dependent lookup. Key cases are missing `this->` recovery in `B<T2>::Work(x)`, malformed class template syntax in `PR16134`, local classes in dependent bases in `PR16225`, bad out-of-line member definition matching in `test1`, and misuse of `template` on a class template name in `GH135621`. Integration role is resilience: reject bad code without assertion failures or pathological cascades.

## `sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform-crash.cpp`
Recovery-AST crash test around failed call transformation through `operator->`. `call()->run(undef)` combines an arity mismatch on `call` with an undeclared identifier after tree transformation; dependencies are `-frecovery-ast -frecovery-ast-type`. Integration role is ensuring template/recovery AST paths stay structurally sound after errors.

## `sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform.cpp`
Tiny recovery-AST test for variable template instantiation through a malformed dependent expression. `p<T> = &void(T::error)` should emit both rvalue-address and invalid `int::error`-style diagnostics, with `q = p<int>` forcing instantiation. Integration role is tree-transform error recovery for variable templates.

## `sources/llvm-project/clang/test/SemaTemplate/recursive-template-instantiation.cpp`
Checks recursive function template instantiation diagnostics where overload resolution eventually fails. `f(T* t) { f(*t); }` on `int****` unwinds until `f(int)` is missing, and notes must show the recursive request chain. Integration role is clear recursion reporting outside template-depth-limit machinery.

## `sources/llvm-project/clang/test/SemaTemplate/resolve-single-template-id.cpp`
Extensive overload-resolution test for single template-ids used in various value contexts. It probes unresolved overloaded function template names in plain expressions, `typeid`, `sizeof`, unary/binary operators, pointer initialization, NTTPs, member access (`x.f<int>`), and equality of overloaded function references; `GCC_PR67898` adds NTTP equality on overloaded functions. Integration role is semantic classification of template-id expressions and overload-set resolution; risk is high because many warnings/errors are context-specific.

## `sources/llvm-project/clang/test/SemaTemplate/self-comparison.cpp`
Simple diagnostic regression ensuring self-comparison warnings fire for template non-type parameters in functions, classes, nested member templates, and comparisons against a const variable `N`. Integration role is warning propagation after template substitution.

## `sources/llvm-project/clang/test/SemaTemplate/sizeof-pack.cpp`
Checks `sizeof...` over NTTP reference packs and lambda init-capture packs. `f<int &...Ns>()` and `g<T...>()` under C++11 validate pack counting, with init-capture pack support diagnosed as an extension. Integration role is pack-size evaluation plus extension warning coverage.

## `sources/llvm-project/clang/test/SemaTemplate/stack-exhaustion.cpp`
Stress tests graceful handling of near-stack exhaustion in three recursion patterns: inheritance plus recursive `decltype`, recursive operator insertion via `decltype(declval<ostream&>() << declval<T&>())`, and recursion in template parameter types. Dependencies include `thread_support`, unsupported NetBSD/ASan, and optional new constant interpreter. Integration role is robustness rather than pure semantics; risk is platform/build-configuration sensitivity.

## `sources/llvm-project/clang/test/SemaTemplate/stmt-expr.cpp`
Tests statement expressions (`({ ... })`) combined with pack expansion. `f1` and `f2` intentionally misuse unexpanded packs or attempt expansion across statement expressions, while `f3` shows a valid expansion inside a lambda compound statement. Integration role is GNU extension interaction with template pack expansion and recovery quality.

## `sources/llvm-project/clang/test/SemaTemplate/subst-into-subst.cpp`
Concepts regression for substituting dependent template arguments into already-substituted atomic constraints. `A/B/C/D/E` use `X<1,T>` and equivalent-looking expressions to test atomic-constraint identity/equivalence, affecting ambiguity between constrained overloads `f` and `g`. Integration role is subtle but important for constraint normalization and overload resolution correctness.

## `sources/llvm-project/clang/test/SemaTemplate/sugar-crashes.cpp`
Minimal no-diagnostic regression around template sugar and constructor template substitution. `StringPiece(T str)` constrained by `decltype(T())` is constructed from `S{}` through `const auto s`, ensuring Clang does not crash when preserving sugared types. Integration role is stability in dependent constructor deduction/substitution.

## `sources/llvm-project/clang/test/SemaTemplate/temp-param-subst-linear.cpp`
Performance-oriented template metaprogramming test intended to stay linear-time in parameter count. It uses `__make_integer_seq`, `TypeWrapper`, `Splitter`, `SplitAtIndex`, `Rep`, and `Concat` to split and rejoin a 16384-element `TypeList`, asserting sizes. Integration role is compile-time complexity regression coverage for parameter-pack splitting/substitution.

## `sources/llvm-project/clang/test/SemaTemplate/temp.cpp`
Miscellaneous template semantic diagnostics: invalid combined declarator `int foo(T), bar(T,T)`, ambiguous base member/template lookup across multiple bases, access control through dependent bases, and ambiguity between static data/function/class templates named `x`. Integration role is catch-all regression coverage for qualified and unqualified lookup in templates.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg.cpp`
Basic template-argument syntax and deduction diagnostics for type, NTTP, and template-template parameters, with C++17 CTAD effects on bare `A a4`. It also includes a local error case `foo<tee>` inside a template constructor. Integration role is front-door validation of template-id arity and argument-kind checking.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing.cpp`
AST-print regression ensuring scoped enum NTTP arguments print with the correct qualification and spelling. `foo<NamedEnum::Val0>()`, `foo<(NamedEnum)1>()`, and `foo<(NamedEnum)2>()` are checked via `FileCheck`. Integration role is tooling/pretty-print stability for enum NTTP specializations.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing_more.cpp`
Follow-up AST-print test distinguishing unscoped vs scoped enumerator printing in NTTP specializations. `tmpl_1`..`tmpl_4` verify that unscoped enumerators print globally visible names while scoped ones keep enum qualification. Integration role is user-facing template specialization printing.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype.cpp`
Large pre-C++11 regression suite for non-type template arguments: expressions vs types, function pointers/references, pointers to members, overflow/truncation warnings, address canonicalization, array/object addresses, typo-correction on specialization names, partial ordering with NTTP types, dependent nested specializations, and many PR regressions. Important symbols include `A`..`A7`, `Overflow`, `SignedOverflow`, `FuncPtr0`, `enable_if_*`, `PR10766`, and numerous namespaces. Integration role is foundational NTTP semantic coverage; risks are diagnostic wording and conversion/canonicalization edge cases.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx11.cpp`
C++11-focused NTTP regressions: `nullptr` canonicalization, `auto` NTTP rejection before C++17, early conversion checking in partial specializations, correct parameter reporting for narrowing, constexpr/friend lookup in default arguments, references to constexpr objects, and diagnostic printing for string/member-pointer arguments. Integration role is C++11-specific evolution of NTTP rules and diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx1z.cpp`
Massive C++17 NTTP suite centered on `auto` NTTPs, converted constant expressions, arrays/functions/pointers-to-members, class template partial ordering with deduced NTTP types, `decltype(auto)` NTTPs, structural identity, function conversion, dependent references, and many regression namespaces. Key areas are `Auto::Basic/Chained/DecltypeAuto/Decomposition/Variadic`, `PtrMem`, `TypeSuffix`, `PR48517`, `PR47792`, and nested templates using `auto`. Integration role is core support for C++17 NTTP generalization; risk is extremely high because type deduction of NTTPs affects specialization identity and overload ordering.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx20.cpp`
C++20 NTTP suite for floating-point, class-type, complex, reference/pointer subobject rules, converted constants, copy-counting of template parameter objects, string-like structural objects, class NTTP partial specialization matching, structural equality, and diagnostics around temporaries/string literals/type_info/predefined identifiers. Important symbols include `Float`, `Struct`, `Union`, `ClassNTTP::A/B/C`, `StableAddress::str`, `TemplateSpecializations::X/Y/Z`, `CTADPartialOrder`, and `DependentCTAD`. Integration role is major conformance coverage for structural class NTTPs introduced in C++20; risk is both semantic and diagnostic because object identity/equality rules are subtle.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx2c.cpp`
C++2c-targeted tests for braced/init-list NTTP arguments with structural objects and defaulted class NTTP parameters. `A<Test t>`, `Auto<{0}>`, `Explicit<Constructor,{...}>`, default parameters `{}`, `{1,2}`, `{.b=5}`, brace warning on scalar `C<{42}>`, and constrained `Set<T>` cases are the key coverage. Integration role is forward-looking conformance for new braced NTTP forms; risk is evolving standard semantics and warning behavior.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_diagnostic_cxx17.cpp`
Tiny diagnostic/compatibility file ensuring `auto` and `decltype(auto)` NTTP declarations warn as pre-C++17 incompatible. Integration role is compatibility diagnostics, not semantics.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_pack.cpp`
Tests deduction involving template argument packs in type and NTTP positions. `deduce_pack_non_pack::g` checks mismatch between fixed and variadic template arguments, while `pr39231` tests shared NTTP packs across operands and arithmetic combination into a new `integer_sequence`. Integration role is pack deduction diagnostics and NTTP pack expansion semantics.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_string_printing.cpp`
AST-print regression for string/class NTTP pretty-printing using structural string wrapper `Str` and builtin `__make_integer_seq`. `ASCII<"...">` instantiations cover narrow, wide, UTF-8/16/32, escapes, raw strings, embedded nulls, and non-string arrays, verified with `FileCheck`. Integration role is tooling-facing printing stability for class NTTPs representing strings.

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_template.cpp`
Template-template argument validation across type/non-type parameter mismatches, digraph parsing hazards, variadic TT parameters, dependent non-type parameter types, and C++17 `template<auto>` interactions. Symbols include primary templates `A/B/C`, candidate templates `X/Y/Ylong/Yref/Z/TooMany`, operator template `N::operator<<`, `template_tuple`, and `CheckDependentNonTypeParamTypes`. Integration role is TT-parameter matching and diagnostics; risks are parser ambiguity (`<::`) and dependent NTTP narrowing behavior.


