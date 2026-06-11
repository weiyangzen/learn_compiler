## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-sfinae.cpp`
SYCL semantic regression test for `[[clang::sycl_kernel_entry_point(...)]]` on function templates during overload resolution and specialization. Key symbols are `ok1`, `ok2`, `ok3`, the dummy `sycl_kernel_launch`, and incomplete/selector types `S1/S2/S3` and `Select3`; the `RUN` lines cover host/device and C++17/20. Integration role is guarding Clang Sema against premature attribute instantiation or propagation into explicit specializations; the visible `FIXME`s mark current nonconforming behavior and the main risk is spurious hard errors from what should be SFINAE-like failures.

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-this.cpp`
This file validates the rule that `this` cannot appear in potentially evaluated expressions inside a SYCL kernel entry-point body, while still allowing unevaluated or otherwise safe uses. Important cases are `S1`-`S9` for valid patterns (`sizeof(this)`, `decltype(this)`, `noexcept`, `typeid` in non-evaluated contexts, `requires` expressions) and `B1`-`B9` for invalid direct or implicit uses, including C++23 explicit object parameters. It depends on `-verify`, multiple language modes, and template instantiation timing; integration-wise it exercises body checking after attribute application, with known gaps around uninstantiated definitions explicitly documented.

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch-ms-compat.cpp`
Regression test for Microsoft-compatible dependent-base lookup of `sycl_kernel_launch` when Clang synthesizes an implicit launch call for a SYCL entry point. `ok1::handler` expects only a warning under `-fms-compatibility`, while `bad1::handler` proves access control still applies when the base member template is private. The integration target is SYCL launch synthesis plus MSVC lookup extensions; the risk is silently accepting broken runtime headers or mishandling access checks in nonstandard lookup paths.

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-launch.cpp`
This is the main SYCL lookup/overload-resolution matrix for the compiler-generated `sycl_kernel_launch<KN>(...)` call emitted from `[[clang::sycl_kernel_entry_point]]` functions. The `ok*` namespaces cover namespace-scope templates, member templates, variable templates with `operator()`, explicit object parameters, ADL, and forwarding/move-only argument forms; the `bad*` namespaces cover undeclared lookup, non-template matches, arity/type mismatches, ambiguity, dependent-base lookup failure, and move/copy failures. Integration-wise it is a broad Sema contract test for runtime-header compatibility; study it as the canonical map of what launch forms Clang accepts and what diagnostics it emits when lookup or overload resolution fails.

## `sources/llvm-project/clang/test/SemaSYCL/unique-stable-name-multiple-target-crash.cpp`
Crash regression for `__builtin_sycl_unique_stable_name` when `%clang_cc1` is invoked with the same source twice on device mode. The minimal kernel template, lambda nesting, and `Empty` class are only scaffolding; the real dependency is ASTContext lifetime handling inside SYCL filtering. Its integration role is stability rather than diagnostics, and the risk being guarded is stale cached state across multiple input files in a single invocation.

## `sources/llvm-project/clang/test/SemaSYCL/unique_stable_name.cpp`
Large semantic test for `__builtin_sycl_unique_stable_name`, especially around lambdas whose mangling can change when later used in kernel naming contexts. `kernel_single_task`, `kernel1func`/`kernel2func`, the many `l*` lambdas, macro `MACRO`, and template helpers like `S<Tangerine,...>` probe when prior stable-name queries must or must not be invalidated; the tail also checks bad type names, unevaluated operands, VLA interaction, and template instantiation notes. Integration-wise this covers the SYCL stable-name builtin’s dependence on kernel mangling and lexical ordering; the main risk is either missed invalidation or over-eager rejection.

## `sources/llvm-project/clang/test/SemaSYCL/variadic-func-call.cpp`
Device-mode SYCL test ensuring variadic functions are rejected inside kernel-callable code. The harness uses `sycl_entry_point` plus plain variadic functions, namespace-qualified variants, a variadic constructor/call operator in `S`, an overloaded non-variadic/variadic pair, and a nested call through `foo()` to verify note chains. It integrates with device Sema restrictions rather than generic C++ overload rules; the key study point is that only the selected variadic overload is banned, not the existence of an overload set containing one.

## `sources/llvm-project/clang/test/SemaSYCL/zero-length-arrays.cpp`
This file checks that zero-length arrays and pointers/references to such types are diagnosed when captured, returned, or nested into SYCL device code. Important scaffolding includes `kernel`, `ZEROARR`, `Wrapper`, `WrapperOfWrapper`, `Templated`, `KernelSt`, and `offendingFoo`, with both direct local uses and capture-by-copy into lambdas. Integration role is enforcing device ABI/type restrictions across transitive fields and template instantiations; the main risk is missing deep/nested illegal-type discovery or losing note breadcrumbs through kernel/lambda frames.

## `sources/llvm-project/clang/test/SemaTemplate/GH161657.cpp`
Tiny no-diagnostics regression for alias templates that name a lambda closure type via `decltype([] { return U{}; })`. `S<T>::type1<U>` and `foo()` ensure Clang accepts the alias, materializes the closure, and allows default construction plus call. Integration-wise this is a parser/Sema regression around lambda types in alias templates under strict FP mode, with low semantic surface but high crash/regression value.

## `sources/llvm-project/clang/test/SemaTemplate/GH164330.cpp`
This is a very dense no-diagnostics regression built from tuple/integer-sequence/string-view/path-building machinery to stress alias templates, NTTP class types, consteval constructors, pack expansion, and constrained dependent lookups. Key symbols are `FieldId`, `LongPathLiteral`, `PathImpl`, `Path`, `FieldNameBuilder`, and `AddPathsToFieldMask`; much of the code emulates library metaprogramming patterns and relies on Clang builtins like `__type_pack_element`, `__make_integer_seq`, and `__underlying_type`. Its integration role is broad template/Sema survivability on real-world-style compile-time metaprogramming; the risk is template substitution or constant-evaluation breakage in deeply dependent code.

## `sources/llvm-project/clang/test/SemaTemplate/GH176155.cpp`
Regression for diagnostics emitted while substituting a lambda expression that appears as a default NTTP argument in a member template. `bad<0>::f(0)` forces instantiation of the lambda containing a `for` loop and nested `LoopHelper`, producing repeated errors about implicit capture of loop variable `i` with no capture-default. Integration-wise this checks note quality and substitution-context tracking, not acceptance; the risk is either missing diagnostics or losing the “while substituting into a lambda expression” breadcrumb.

## `sources/llvm-project/clang/test/SemaTemplate/GH181062.cpp`
Negative test for an invalid partial specialization where `MetaValuesHelper<kValues>` is not more specialized than the primary `template<int*> struct MetaValuesHelper`. `GenMachineInsnInfos()` then tries to call `MetaValuesFunc`, surfacing both the bad specialization and the failed dependent call. Integration role is template partial-ordering diagnostics for NTTP class templates; study note: it combines specialization-order failure with a substitution-failure note from `undefined<Is>`.

## `sources/llvm-project/clang/test/SemaTemplate/GH18291.cpp`
This file collects overload-resolution ambiguities involving `enable_if`, aliasing, deleted overloads, conversion operators, function pointers, and static-vs-nonstatic members. Notable blocks are `t1::{param,ret,conv}`, `func_pointer`, `static_vs_nonstatic`, and `incomplete_on_sugar`; together they check that SFINAE, deletion, and overload ranking interact correctly and still leave some calls ambiguous. Integration-wise it is an overload-resolution regression suite; the main risk is changed candidate filtering causing accidental preference or missed ambiguity.

## `sources/llvm-project/clang/test/SemaTemplate/GH183075.cpp`
Minimal recovery test for malformed `baz<>` template-id expressions when only `bar` exists. It expects both typo-correction notes toward `bar` and secondary errors explaining that `bar` is not a usable non-type template. Integration role is error recovery quality in template-id parsing; the visible `FIXME` signals diagnostics are still rough.

## `sources/llvm-project/clang/test/SemaTemplate/GH187909.cpp`
Regression for defining a nested enum of a class template specialization with the wrong template parameter list. `A<T>` declares `enum E : T;`, but `template<typename T> enum A<int>::E : T { e1 };` should instead use `template<>` because `A<int>` is non-templated at that point. This is an out-of-line definition matching test for nested types; risk is accepting malformed specialization syntax or misdiagnosing the owner context.

## `sources/llvm-project/clang/test/SemaTemplate/GH188759.cpp`
Negative test around a generic lambda inside `runBlobs` expanding `operator0<test_apdus, INDEX>()...` where `operator0` is undeclared. The explicit instantiation `runBlobs<2, {}>()` ensures the error is emitted through nested template/lambda instantiation notes. Integration-wise this is mostly a regression for name lookup and diagnostics in pack-expanding lambda bodies with NTTP object arguments.

## `sources/llvm-project/clang/test/SemaTemplate/GH55509.cpp`
This file exercises friend function templates with deduced return types across recursive template instantiation and detection idioms. `t1` checks that `cica` for `A<0>` cannot be used before its definition; `t2` and `t3` make sure that detection via `decltype(cica(...))` does not accidentally stabilize overload sets and can still become ambiguous; `t4` and the `regression*` namespaces cover related friend/specialization corner cases. Integration role is delayed friend definition handling in Sema; the risk is premature availability of deduced-return functions or bad ambiguity accounting.

## `sources/llvm-project/clang/test/SemaTemplate/GH71595.cpp`
Concepts/friend regression: a constrained friend declaration inside a non-template class is fine if later defined, but inside a class template it is ill-formed unless the friend is itself a definition when the constraint depends on the enclosing template parameter. `non_temp::f` is accepted, `temp<A>::g` is expected to fail, and `h()` instantiates both paths. Integration-wise this validates [temp.friend]-style rules for constrained friends; the key risk is treating dependent constraints as if they were nondependent.

## `sources/llvm-project/clang/test/SemaTemplate/GH75426.cpp`
Short friend-declaration test using abbreviated concept syntax. `Friends<X>` is allowed to friend `A::f`, but friending `decltype(L)::operator()()` is rejected because lambda members cannot be the target of friend declarations. The integration role is semantic checking of constrained friend targets; study note: it also proves lambda closure members are treated specially even when named via `decltype`.

## `sources/llvm-project/clang/test/SemaTemplate/PR25708.cpp`
Simple no-diagnostics access-control regression showing a friend struct can use an alias template to name a private nested type. `FooAccessor::Foo<T>` aliases `T::Foo`, and `Type` grants friendship to `FooAccessor`. Integration role is alias-template access checking across friendship; the risk is incorrectly denying private nested type access through aliases.

## `sources/llvm-project/clang/test/SemaTemplate/PR77189.cpp`
Small no-diagnostics regression for partial specialization selection on reference NTTPs. `test<Value,0>` should specialize correctly for `static constexpr int v = 42`, and `static_assert(test<v, 0>::value)` verifies the specialization wins. Integration-wise this touches template argument identity for `auto&` NTTPs.

## `sources/llvm-project/clang/test/SemaTemplate/ackermann.cpp`
Classic compile-time recursion stress test for partial specialization and dependent enum constants. `Ackermann<M,N>` is implemented via recursive specializations, and `g0[...]` asserts that `Ackermann<3,4>::value` resolves to `125`. Integration role is basic template recursion correctness and constant evaluation depth handling.

## `sources/llvm-project/clang/test/SemaTemplate/address-spaces.cpp`
This tests preservation of address-space qualifiers through template deduction, partial specialization, overload ordering, and function calls. Core symbols are `int_1`, `int_2`, `remove_pointer`, `is_pointer_in_address_space_1`, `accept_any_pointer`, and `order1`; expected errors show that deduced pointee types retain address-space qualifiers. Integration-wise it is a target-extension Sema test; the main risk is canonicalization dropping address spaces and thereby picking wrong overloads or accepting invalid conversions.

## `sources/llvm-project/clang/test/SemaTemplate/address_space-dependent.cpp`
Broad negative suite for dependent address-space attributes. It covers duplicate address-space qualifiers, forbidden automatic variables/fields/function types with address spaces, substitution failure in parameter declarations, negative and oversized address spaces, ambiguous overloads from distinct dependent qualifiers, and partial specialization deduction via `partial_spec_deduce_as`. Integration role is attribute Sema in dependent contexts; study note: many diagnostics are intentionally deferred until instantiation from `main()`.

## `sources/llvm-project/clang/test/SemaTemplate/aggregate-deduction-candidate.cpp`
This file verifies implicit CTAD guides synthesized from aggregates, with both user-visible diagnostics and AST/FileCheck coverage of the generated guide signatures. Namespaces such as `Basic`, `Array`, `BraceElision`, `TrailingPack`, `NonTrailingPack`, and `DeduceArity` show how member layout, arrays, brace elision, and packs shape the synthesized guide parameters. Integration-wise it is a semantic plus AST-format contract test; the risk is generating the wrong deduction guide type, arity, or specialization shape.

## `sources/llvm-project/clang/test/SemaTemplate/alias-church-numerals.cpp`
Metaprogramming demonstration that alias templates can encode Church numerals and compose them through partial application. `Zero`, `Succ`, `Add`, `Mul`, `Increment`, and `TwoHundredAndFiftySix` ultimately define `Arr` twice as `int[256]`, verifying equivalence without diagnostics. Integration role is alias-template substitution/composition depth, especially nested template-template parameters.

## `sources/llvm-project/clang/test/SemaTemplate/alias-nested-nontag.cpp`
Negative parser/Sema test for attempting nested-name lookup through an alias template instantiation that resolves to a non-class type. `Id<int>::U::V` is rejected because `Id<int>` is just `int` and therefore has no members. Integration-wise this guards alias desugaring before nested-name semantic checks.

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-deprecated.cpp`
Checks that deprecation attributes on alias templates, alias instantiations, and typedefs are diagnosed at each use site. `UsingWithAttr`, `UsingInstWithAttr`, `TDWithAttr`, `UsingTDWithAttr`, and C++11/C++14 attribute spellings are exercised in declarations, function parameters, nested template arguments, member access, and temporary creation. Integration role is attribute propagation on alias types; risk is under-reporting or over-reporting deprecation when aliases chain.

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-nondependent.cpp`
Regression for nondependent alias/template substitutions inside function return types. `non_dependent_typedef` and `non_dependent_alias` should both resolve to the same function pointer type, while `non_dependent_via_sizeof` intentionally fails when `sizeof(T)` becomes invalid for `void`. Integration role is determining when alias uses are truly nondependent; study note: the `using a = ...` redeclarations encode the expected canonical equivalence.

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-template-param.cpp`
Very small no-diagnostics test that an alias template used as a template-template parameter can still become a dependent template specialization after substitution. `C<D>` aliases `D<int>`, and `f(C<T::template U>)` ensures `D<int>` transforms correctly into `T::template U<int>`. Integration-wise this is about preserving dependency through alias substitution.

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-with-lambdas.cpp`
Large C++2c regression suite for alias templates whose bodies use lambda expressions, constrained generic lambdas, templated call operators, `requires`, and NTTP lambdas. `S<T>::type*`, `Meow`, `MeowMeow`, and the GH subnamespaces verify both successful instantiations and readable diagnostics when constraints on lambda call operators fail; several cases also stress defaulted NTTP lambdas and friendlier type extraction from closure expressions. Integration role is modern lambda+alias-template Sema; the main risks are constraint substitution bugs, crashes, or lost template argument context.

## `sources/llvm-project/clang/test/SemaTemplate/alias-templates.cpp`
Comprehensive alias-template feature and regression file spanning nested aliases, deduction, packs, constructor hiding, redeclarations, unresolved dependent expressions, and many historical bugs. Key pieces include `A`/`X::traits` for nested alias plumbing, `PR11848` for inference failures through aliases, `PR14858` for array aliases in function redeclarations, and `resolved_nttp` / `OuterSubstFailure` / `ExtraneousTemplateParameterLists1` for edge-case diagnostics. Integration-wise this is a broad Sema coverage file for alias templates; study it as a catalog of where aliases participate in deduction versus just syntactic substitution.

## `sources/llvm-project/clang/test/SemaTemplate/alignas.cpp`
No-diagnostics test for dependent `alignas` and pack expansion in alignment computation. `my_union<T...>` uses `alignas(T...)` and `max(sizeof(T)...)`, while `PR35028::Aligned<X,Alignment>` stacks several `alignas` specifiers to ensure the strongest valid alignment wins. Integration role is template instantiation of alignment attributes and compile-time layout queries.

## `sources/llvm-project/clang/test/SemaTemplate/ambiguous-ovl-print.cpp`
Minimal ambiguity diagnostic test. A non-template `f(void*, int)` and template `f(T*, long)` are both viable for `(int*, int)`, so `test_f` must report an ambiguous call and list both candidates. Integration role is stable overload diagnostic printing.

## `sources/llvm-project/clang/test/SemaTemplate/anonymous-union.cpp`
Regression for member lookup and base ambiguity when anonymous-union members are inherited along multiple paths. `T1<A>` inherits `T0` directly and through `A`, making `m0` ambiguous, while `rdar8635664::X<int>::inner` checks that anonymous-union members inside nested template classes are still found correctly. Integration-wise this touches lookup through injected anonymous members and base conversion ambiguity.

## `sources/llvm-project/clang/test/SemaTemplate/argument-dependent-lookup.cpp`
No-diagnostics ADL regression focusing on `&T::value` in templates. `A<T>::x` must use ADL to find overloaded `operator&` for `B<X1>` and enum `X2::value`, but must not accidentally instantiate unrelated templates for `Y1`/`Y2` where plain built-in address-of applies. Integration role is careful separation of ADL-triggered operator lookup from non-ADL member pointer formation.

## `sources/llvm-project/clang/test/SemaTemplate/array-redeclaration.cpp`
Tests that array declarations with dependent bounds redeclare existing extern arrays correctly instead of inventing incompatible entities. `C<A>::foo1`, `foo3`, and `NS::{f,g}` cover dependent constant expressions, explicit instantiation, and incomplete array redeclarations in nested scopes. Integration-wise this guards canonicalization of array bounds in declarations.

## `sources/llvm-project/clang/test/SemaTemplate/array-to-pointer-decay.cpp`
No-diagnostics regression ensuring normal array-to-pointer decay works in templates, including member access through single-element arrays and temporary struct-return arrays. `foo<i>()`, `sanitize<Type>()`, and `use(getChars().x)` cover typical template and temporary-expression cases. Integration role is basic expression Sema around dependent arrays and decay.

## `sources/llvm-project/clang/test/SemaTemplate/atomics.cpp`
Small regression file for template use of GCC/Clang atomic builtins. `f(T*)` wraps `__sync_add_and_fetch`, `PR11320::g` uses compare-and-swap, and `fetchAdd<Order>` proves a value-dependent memory-order integer is accepted by `__atomic_fetch_add`. Integration role is builtin semantic checking under dependent types and NTTP arguments.

## `sources/llvm-project/clang/test/SemaTemplate/attributes.cpp`
Broad template+attribute suite. `attribute_aligned` tests dependent alignment and layout, `PR9049` covers CoreFoundation ownership attributes on templates, `attribute_annotate` is an extensive AST/FileCheck contract for `clang::annotate` on templates/statements/partial specializations/redeclarations with packs, and `preferred_name` validates diagnostics plus AST behavior for `clang::preferred_name`; `gh169072` adds a crash regression for templated `constructor`/`destructor` attributes. Integration role is template instantiation and attribute propagation across declarations and specializations; the main risk is either dropped instantiated attribute payloads or duplicate/inconsistent inheritance across redeclarations.

## `sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type-0x.cpp`
This checks canonicalization of dependent expression types in C++11 using `decltype` and `sizeof...`. The `f0` overload set ensures syntactic variants like `f(N,x)` and `(f)(N,x)` canonicalize the same, while `f1` ensures `sizeof...(T)` and `sizeof...(U)` lead to redeclaration when otherwise equivalent. Integration role is redeclaration matching for dependent expression-based types.

## `sources/llvm-project/clang/test/SemaTemplate/canonical-expr-type.cpp`
Older-style counterpart using `__typeof__`, plus dependent array sizes and vector types. It checks equivalence of different spellings of the same dependent expression, commutative array bounds `N+M` vs `M+N`, ext-vector typedef reuse, and that different literal suffixes stay distinct in type canonicalization. Integration-wise this is a canonical type and redeclaration regression suite.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-ctor-initializer.cpp`
Covers base-class constructor initializers in class templates, including dependent base names, typedef aliases to bases, and clear diagnostics for invalid/non-base initializers. `B`, `B1`, `TmplC`, `TmplD`, `PR7259::Derived`, `NonDependentError`, and `UnresolvedUsing` together test both successful and failing constructor-initializer resolution. Integration role is constructor-initializer Sema under template dependence; risk is deferring nondependent errors too long or misbinding dependent base names.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-decl.cpp`
Large declaration-syntax/regression file for class templates, linkage, redeclarations, scope rules, and out-of-line definitions. It covers invalid `extern "C"` templates, parameter-kind mismatches, namespace/class-scope restrictions, symbol-kind conflicts, friend/template redeclarations, abstract dependent classes, and qualified out-of-line member definitions. Integration role is front-end declaration checking; study note: many cases are intentionally “surprising but current” behavior, such as an explicit instantiation inside `extern "C"` being accepted.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-id-2.cpp`
Short test for using explicit and incomplete class-template specializations as base classes or conversion targets. `N::A<int>` is a complete specialization and works, while `N::A<float>` is only forward-declared and therefore rejected as a base class for `C2`. Integration role is completeness checking on class-template-ids.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-id.cpp`
Core class-template-id semantics test spanning default template arguments, NTTP expression equivalence, incomplete use without CTAD, and a malformed specialization. `A<int>`, `B<17+2>`, `N::C<int>`, and `Foo bar;` in different language modes verify both template-id identity and post-C++17 CTAD diagnostics. Integration role is parsing and type identity for class-template-ids across language versions.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-noexcept.cpp`
Checks template matching when a function type contains a dependent `noexcept` specification. `func<U>() noexcept(U::X)` is passed to `foo(void(B...) noexcept(x))`, and `foo(func<A>)` is expected not to match. Integration role is function-type formation and template deduction with dependent exception specifications.

## `sources/llvm-project/clang/test/SemaTemplate/class-template-spec.cpp`
Broad explicit/partial specialization test file. It covers forward-declared and defined explicit specializations, incomplete specialization use, specialization syntax errors, namespace qualification rules, illegal specialization of template-template parameters, nested partial specializations, dependent partial-ordering cases, and alias-template-driven integer-sequence construction. Integration-wise it is a major correctness suite for specialization declaration/definition rules; the main risks are scope mistakes, redefinition acceptance, and wrong partial ordering with dependent NTTP types.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-GH53354.cpp`
No-diagnostics concepts regression where a concept references a dependent template-template member `T::template value_types`, and a constrained primary plus constrained partial specialization of `A` coexist. The point is that `C1<T>` remains a valid constraint expression and the partial specialization `A<T>` is accepted. Integration role is requires-expression parsing and constraint-based partial specialization matching.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-GH86757.cpp`
Crash/fatal-error regression involving concepts after an unrecoverable parse error. After `undefined;` triggers the fatal diagnostic, later concept and constrained-class syntax should not crash the compiler even though the source is incomplete (`template <g> struct h` missing a semicolon/body transition). Integration role is robust recovery in concepts parsing.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-PR54629.cpp`
Concepts partial-specialization and overload diagnostics test. `A<T>` has two constrained partial specializations based on `sizeof(t) > 4` and `> 8`, so `A<char[16]>` is ambiguous; the later `foo` overload set checks note quality for both “no matching” and “ambiguous” calls under unsatisfied/satisfied constraints. Integration role is constraint subsumption and diagnostic explanation.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-friends.cpp`
Extensive constrained-friend rules test. It covers non-template friend declarations with `requires`, friend function templates whose constraints depend on enclosing template parameters, redefinition behavior across distinct instantiations, libc++-style friend operators with dependent constraints, named-decl references inside constraints, NTTP-dependent friends, and several GitHub regressions around lambdas and pack-indexed constraints. Integration-wise this is the main Sema stress test for how constraint dependence affects friend identity; the biggest risk is either incorrectly merging distinct friends or spuriously redefining them.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-inherited-ctor.cpp`
Regression file for inherited constructors when the base constructor is constrained. `GH62361::B<void>` inherits from `B<int>` and should remain constructible, while `B<char>` should fail all initialization forms; `no_early_substitution` and `GH62362` ensure constraint substitution for inherited constructors occurs in a SFINAE/satisfaction context, not eagerly. Integration role is inherited-constructor candidate synthesis under concepts.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-lambda.cpp`
Large concepts+lambda interaction suite. It checks constrained generic lambdas in variable templates, concept satisfaction through lambda calls, nested lambdas inside requires-expressions, defaulted template parameters on lambdas, capture packs in constrained lambdas, and many reduced GitHub regressions (`GH60642`, `GH73418`, `GH147772`, `GH193944`, etc.). Integration-wise this is a modern-language stress test for lambda templates as constraint machinery; the main risk is bad substitution depth/context handling or crashes in nested requires/lambda compositions.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-no-early-substitution.cpp`
No-diagnostics test that concepts do not trigger early substitution into expressions that should be checked only during satisfaction. `HasMemberBegin`, `GetBegin::operator()`, `Concept`, and `View<T3>::operator bool()` together build a path where `begin(getSubrange())` becomes valid only through another constrained operation. Integration role is delayed constraint checking and avoidance of premature hard errors.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-out-of-line-def.cpp`
Very broad suite for out-of-line definitions of members, nested members, enums, and constrained methods in primary templates, constrained partial specializations, and nested classes. It also covers requires-expressions mentioning members, constrained member templates, SFINAE in constrained members, pack-index expressions in constraints, friend declarations, and many matching/non-matching out-of-line definitions from specific GH regressions. Integration-wise this is the main declaration-matching test for constrained out-of-line definitions; the visible `FIXME`s show remaining mismatches around pack-index expressions and constrained member templates.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-recovery-expr.cpp`
Diagnostics-quality test for concepts whose constraint expression references a previously diagnosed invalid expression (`CausesRecoveryExpr`). It compares plain `requires CausesRecoveryExpr`, named concept `ReferencesCRE<T>`, and abbreviated syntax across free, member, and static member templates, ensuring “constraint depends on a previously diagnosed expression” is surfaced consistently while still considering other candidates. Integration role is recovery-expression propagation into constraint satisfaction.

## `sources/llvm-project/clang/test/SemaTemplate/concepts-recursive-inst.cpp`
Regression suite for recursive concept satisfaction and lookup cycles. `GH53213` and `DirectRecursiveCheck` ensure the compiler diagnoses self-dependent constraint checks instead of recursing forever, while other namespaces cover friend-injected functions, conversion operators, ADL, and GCC regression cases where a concept appears to depend on operations that themselves depend on the concept. Integration role is cycle detection in satisfaction/lookup; the key study note is that some failures are “hard” recursive-constraint failures, not ordinary unsatisfied constraints.
