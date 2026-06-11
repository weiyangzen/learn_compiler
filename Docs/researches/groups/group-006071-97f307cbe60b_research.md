## `sources/llvm-project/clang/test/SemaCXX/deduced-return-type-cxx14.cpp`
Purpose: comprehensive regression suite for C++14+ placeholder return types, run across C++14/20/23 and `-fdelayed-template-parsing`. Key symbols include `operator auto`, forward-declared `auto` functions, recursive deduction (`fac`, `fac_2`), template clusters in `Templates`, `CurrentInstantiation`, `GH71015`, and conversion-operator cases including constrained `auto`/`decltype(auto)`. Integration role: this is a broad Sema contract test for deduction timing, overload resolution, explicit instantiation, virtual/defaulted/member-template rules, and DR/PR fixes; risk is high because small semantic changes can shift diagnostic timing or candidate sets, so study by feature cluster rather than top-to-bottom.

## `sources/llvm-project/clang/test/SemaCXX/deduced-return-void.cpp`
Purpose: isolates `auto`, `decltype(auto)`, `auto*`, and `auto&` deduction when bodies use bare `return`, `return void()`, or no return. Important symbols are mirrored function/lambda families in `JustAuto`, `DecltypeAuto`, `AutoPtr`, and `AutoRef`; dependencies are just `%clang_cc1 -verify` in C++14 and C++20. Integration role: ensures Clang distinguishes valid `void` deduction from invalid pointer/reference deduction and preserves lambda-specific wording; risk is accidental conflation of function and lambda diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/default-arg-closures.cpp`
Purpose: tests MS ABI-specific constructor closure generation, where default arguments for constructors/copy constructors must be semantically instantiated. Key config is `-triple x86_64-windows-msvc -fms-extensions`; notable symbols are `DependentDefaultCtorArg`, `DependentDefaultCopyArg`, `ExportDefaultCtorClosure`, and cleanup-bearing default arg expressions. Integration role: guards code paths that eagerly instantiate default arguments during dllexport/throw closure formation; risk is ABI-only regressions that do not appear on Itanium.

## `sources/llvm-project/clang/test/SemaCXX/default-argument-temporaries.cpp`
Purpose: verifies temporaries created for default constructor arguments are accepted without diagnostics. Symbols are minimal (`B`, `A(B b = B())`, `f()`), and the file is explicitly `expected-no-diagnostics`. Integration role: tiny sanity test for default-arg temporary materialization in constructors; risk is low but it catches over-eager lifetime/temporary diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/default-assignment-operator.cpp`
Purpose: checks implicit copy-assignment generation/deletion across C++98 and C++11+ for reference members, const members, inaccessible base operators, and ambiguous base paths. Important symbols are `Base`, `X`, `Y`, `ProtectedCheck::*`, and `MultiplePaths::X2`; config toggles on language mode. Integration role: anchors special-member diagnostics and transition from “cannot define” to “implicitly deleted” wording; risk is semantic drift in implicit operator synthesis or access control.

## `sources/llvm-project/clang/test/SemaCXX/default-constructor-initializers.cpp`
Purpose: exercises implicit default-constructor deletion/failure for bases and fields lacking default construction, plus reference/const member initialization. Key symbols are `X1`-`X4`, `Y1`-`Y4`, `Z1`, and `PR7948::S`; dependencies are C++98 vs C++11 diagnostic differences. Integration role: validates default-ctor synthesis rules and emitted notes for first-required use; risk is regressions in deleted-special-member reasoning or reference/const member handling.

## `sources/llvm-project/clang/test/SemaCXX/default1.cpp`
Purpose: covers baseline default-argument rules: redefinition, merging across declarations/scopes, conversion of default expressions, and delayed template instantiation from unused defaults. Important symbols include `f/g/h`, local shadowing in `i/i2`, `PR20769`, `g1/g2/g3`, and `PR47682`; C++11 enables constexpr/template cases. Integration role: this is a core parser+Sema default-argument regression net; risk comes from name lookup, scope merging, and when template defaults are instantiated.

## `sources/llvm-project/clang/test/SemaCXX/default2.cpp`
Purpose: expands default-argument coverage to invalid parameter references, `this`/non-static member use, constructor interactions, later-declared defaults, template parameter defaults, and recursive default evaluation. Key symbols are `g/g2`, `C`, `Y::Nested`, `Z/ZZ`, `C2/C3`, `S/T`, and `PR28105`; config distinguishes pre-C++17 from C++17+. Integration role: guards semantic ordering and lookup constraints around defaults; risk is subtle because many failures depend on declaration order and instantiation context.

## `sources/llvm-project/clang/test/SemaCXX/defaulted-ctor-loop.cpp`
Purpose: regression test against infinite recursion while checking a constructor initializer that self-references a field. Symbols are `foo`, `bar(foo&)`, and `foo(): b(b)`. Integration role: protects semantic analysis from nontermination while still diagnosing uninitialized field use; the warning is secondary to the termination guarantee.

## `sources/llvm-project/clang/test/SemaCXX/defaulted-private-dtor.cpp`
Purpose: verifies accessibility effects of a private but defaulted destructor on object creation, deletion, throwing, inheritance, and member containment. Key symbols are `BadDtor`, `V/W/X/Y/Z`, and privileged derived class `K`; config enables exceptions. Integration role: ensures “trivial” does not bypass access control and that implicit special members become deleted when destruction is inaccessible; risk is incorrect access propagation.

## `sources/llvm-project/clang/test/SemaCXX/delete-and-function-templates.cpp`
Purpose: tests how deleted function templates and deleted specializations interact with overload resolution and SFINAE. Key namespaces `test_sfinae_and_delete` and `test_explicit_specialization_of_member` exercise free functions, member functions, nested member templates, and “deleted definition must be first declaration”; it runs with delayed template parsing and MS extensions too. Integration role: important for candidate viability modeling, especially that deleted entities remain candidates but can SFINAE out dependent `decltype` probes; risk is misclassifying deleted specializations as hard errors or non-candidates.

## `sources/llvm-project/clang/test/SemaCXX/delete-mismatch.h`
Purpose: shared header for PCH tests that records allocation form and diagnoses `delete` vs `new[]` mismatch with fix-it hints. Key symbol is `pch_test::X` with `a(new int[1])` and `delete a`. Integration role: supplies a stable PCH-visible allocation provenance case; risk is losing mismatch tracking across serialization.

## `sources/llvm-project/clang/test/SemaCXX/delete-non-virtual-dtor.cpp`
Purpose: focused warning test for `-Wdelete-non-virtual-dtor`, distinguishing abstract and non-abstract polymorphic classes and the controlling warning groups. Symbols are `S1`, `S2`, `f1`, `f2`; config matrix uses `DIAG1/DIAG2` and warning toggles. Integration role: pins warning gating behavior rather than core semantics; risk is warning-group plumbing regressions.

## `sources/llvm-project/clang/test/SemaCXX/delete.cpp`
Purpose: broad delete/new-form mismatch suite, including arrays, members, constructors, macros, inheritance, PCH, and fix-it generation. Important symbols include `MemberCheck::S`, `MatchingNewIsOK`, `CantProve_MissingCtorDefinition`, `InitList`, `NonMemberCheck`, `MissingInitializer`, plus optional inclusion of `delete-mismatch.h`. Integration role: validates Clang’s dataflow-like tracking of allocation provenance across constructors, fields, and serialized ASTs; risk is false positives/negatives when provenance is partial or path-sensitive.

## `sources/llvm-project/clang/test/SemaCXX/deleted-function-access.cpp`
Purpose: ensures deleted virtual member functions remain inaccessible at call sites even from within the class. The entire test is `S::f() = delete` and `S::g() { f(); }`. Integration role: tiny access/use regression for deleted members; risk is accidentally allowing direct member calls during class-body analysis.

## `sources/llvm-project/clang/test/SemaCXX/deleted-function.cpp`
Purpose: core deleted-function semantics test: invalid deleted variables, first-declaration rule, overload resolution, deleted constructors/destructors/conversions, templates, and copy-list/direct-init paths. Key symbols are `fn*`, `WithDel`, `DelDtor`, `DelCtor`, and `DelCtorTemplate`; exceptions are enabled to cover throw/catch destruction cases. Integration role: foundational regression net for deleted declarations and their diagnostics; risk is wide because deletion affects overload resolution, special-member synthesis, and initialization.

## `sources/llvm-project/clang/test/SemaCXX/deleted-operator.cpp`
Purpose: targets deleted overloaded operators and deleted deallocation functions. Symbols are `PR10757` with deleted `operator~`/`operator==`, and `DelOpDel` with deleted `operator delete`. Integration role: ensures overload resolution reports “selected deleted operator” and that virtual destructors instantiate/delete lookup correctly; risk is duplicated or misprioritized operator diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/deleted-template-spec-diag.cpp`
Purpose: regression for diagnostic wording on explicitly deleted function template specializations. Symbols are `fred(const T&)` and deleted specialization `fred(const double&)`. Integration role: narrow fix for reporting “explicitly deleted” rather than “implicitly deleted”; risk is diagnostic regression only.

## `sources/llvm-project/clang/test/SemaCXX/dependent-auto.cpp`
Purpose: checks `auto` deduction in dependent contexts: parenthesized declarators, dependent initializers, `new auto`, and multi-declarator consistency. Key symbols are `only<T>`, variadic `f`, `h`, `PR9276`, and `NoRepeatedDiagnostic`; C++11 only. Integration role: guards template-instantiation-time `auto` deduction and deduplication of repeated diagnostics; risk is duplicate noise or incorrect dependent type deduction.

## `sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-unevaluated.cpp`
Purpose: verifies dependent `noexcept(...)` expressions in unevaluated/member contexts do not force invalid copy operations. Symbols are `declval`, `swap`, `array<T,N>::swap`, and `DefaultOnly`. Integration role: ensures `noexcept` checking respects unevaluated semantics while still forming the right dependent expression; risk is premature instantiation of deleted copy members.

## `sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-uninstantiated.cpp`
Purpose: no-diagnostics test for dependent `noexcept` on member templates whose addresses are taken after specialization. Symbols are `C<T>::f0/f1` and member pointers `tmp0/tmp1`; C++17 mode. Integration role: ensures function type formation with `noexcept` and member pointers works without spurious instantiation; risk is signature mismatch when substituting aliases.

## `sources/llvm-project/clang/test/SemaCXX/dependent-switch-case.cpp`
Purpose: parser/error-recovery regression for malformed `constexpr` code containing broken `switch`/`case` syntax. The single function intentionally produces multiple parse/semantic errors. Integration role: protects diagnostic stability, especially with the experimental constant interpreter; risk is crashy recovery paths rather than semantic correctness.

## `sources/llvm-project/clang/test/SemaCXX/dependent-types.cpp`
Purpose: simple dependent-type declaration test for references, arrays, and alias templates inside templates. Symbols are `U<T> = int&` and `f<T, Size>()` declarations `x1`-`x7`. Integration role: basic parser/Sema sanity for dependent object declarations; risk is low but it covers reference-without-initializer and incomplete array diagnostics in dependent code.

## `sources/llvm-project/clang/test/SemaCXX/deprecated-builtins.cpp`
Purpose: checks warnings and errors for deprecated Clang type-trait builtins, including replacement suggestions and empty-argument diagnostics. Symbols are calls like `__has_nothrow_copy`, `__has_trivial_assign`, and `__reference_binds_to_temporary`. Integration role: diagnostic UX test for builtin deprecations; risk is message drift or missing compatibility aliases.

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-dtor.cpp`
Purpose: warns when implicit copy construction is deprecated because of a user-declared destructor, here defaulted. Symbols are class `A` and copy use in `test()`. Integration role: pins the `-Wdeprecated-copy-dtor` / `-Wdeprecated-copy-with-dtor` family behavior; risk is warning trigger timing.

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-copy.cpp`
Purpose: warns when implicit copy constructor generation is deprecated due to a user-provided copy assignment operator. Symbols are `A::operator=` and `foo()`. Integration role: small warning regression test; risk is classification of “user-provided” vs merely declared members.

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-dtor.cpp`
Purpose: same pattern as above, but with a user-provided destructor as the trigger. Symbols are `A::~A()` and `test()`. Integration role: diagnostic consistency for deprecated implicit copy generation.

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy.cpp`
Purpose: warns on deprecated implicit copy construction caused by user-declared copy assignment, including `=default` and `=delete` cases. Symbols are `A`, `B`, and `S`/`PR45634`. Integration role: ensures both deleted and defaulted declarations still count as user-declared for deprecation diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/deprecated.cpp`
Purpose: large language-versioned deprecation suite covering dynamic exception specs, `register`, bool increment, string-literal-to-`char*`, access declarations, deprecated copy operations, comma in subscripts, volatile deprecations, enum arithmetic, array comparison, and attribute-based `[[deprecated]]`. Important config is a dense C++98/C++11/C++14/C++17/C++20 matrix with optional `NO_DEPRECATED_FLAGS`; symbols cluster in `DeprecatedCopy`, `DeprecatedVolatile`, `ArithConv`, `ArrayComp`, and `GH90073`. Integration role: central warning-policy test for SemaCXX; risk is very high for wording, standard-version gating, and warning-group interactions.

## `sources/llvm-project/clang/test/SemaCXX/derived-to-base-ambig.cpp`
Purpose: checks ambiguous derived-to-base conversions, especially with repeated and virtual inheritance, while ensuring overload resolution is not blocked too early. Symbols are `D`, `E2`, `F2`, and `overload_okay`. Integration role: guards conversion path analysis and ambiguity diagnostics; risk is confusing overload resolution with conversion viability checks.

## `sources/llvm-project/clang/test/SemaCXX/derived-to-base-propagate-qualifiers.cpp`
Purpose: AST and diagnostics test for preserving cv/address-space qualifiers during implicit derived-to-base lvalue conversion. Key symbols are `Base`, `Derived`, globals `VObj/CObj/CVObj/AddrSpaceObj`, and `CHECK` lines matching `ImplicitCastExpr`. Integration role: important for AST correctness and qualifier propagation, not just diagnostics; risk is silently dropping qualifiers in base-subobject access.

## `sources/llvm-project/clang/test/SemaCXX/designated-initializers-base-class.cpp`
Purpose: regression for designated initializer interaction with base-class aggregate elements in pre-C++20 extension mode. Symbols are `B`, `D : B`, and `D d = {1, .y = 2}`. Integration role: tiny check that Clang warns as C99 extension but still parses base-plus-designator initialization.

## `sources/llvm-project/clang/test/SemaCXX/designated-initializers.cpp`
Purpose: broader designated-initializer test covering template instantiations, override warnings, reordering, references, nested designators, hole filling, ADL, and large array designators. Important symbols include `Foo/Bar`, `Reorder*`, `NoCheckingFilledHoles::X/Y`, `LargeArrayDesignator`, and `ADL::X::g`; config enables both `-Winitializer-overrides` and alias `-Woverride-init`. Integration role: exercises initializer-list semantic bookkeeping and warning emission; risk is high around ordering, default initialization of skipped fields, and nested designator paths.

## `sources/llvm-project/clang/test/SemaCXX/destructor.cpp`
Purpose: very broad destructor semantics suite spanning syntax restrictions, lookup, invalid declarations, template instantiation, non-virtual-dtor warnings, explicit destructor calls, typedef/alias handling, ambiguity recovery, and several PR regressions. Important config includes Itanium vs MS ABI and a self-included system-header mode for delete-non-virtual-dtor warnings; key namespaces include `test6`, `nonvirtualdtor`, `dnvd`, `PR44978`, and `GH121706`. Integration role: central destructor/parser/Sema warning test with ABI-sensitive behavior; risk is extremely broad because destructor rules cut across parsing, lookup, special members, warnings, and template instantiation.

## `sources/llvm-project/clang/test/SemaCXX/devirtualize-vtable-marking.cpp`
Purpose: regression tests for when Clang marks vtables referenced in order to devirtualize calls. Symbols are `OwnPtr<T>`, `use_vtable_for_vcall::B::m2`, and `dont_mark_qualified_vcall::B::m`; `Incomplete` types ensure destructor building matters. Integration role: guards codegen-prep decisions visible from Sema/reference marking, especially avoiding unnecessary vtable marking for qualified non-virtual calls; risk is missed or excess vtable references.

## `sources/llvm-project/clang/test/SemaCXX/diagnose-prioritiy-exception-redefining.cpp`
Purpose: ensures redefinition diagnostics for explicitly defaulted and implicitly declared constructors take precedence cleanly. Symbols are `ExplicitlySpecialMethod` and `ImplicitlySpecialMethod`. Integration role: small diagnostic-priority regression test; risk is noisy or misleading secondary errors.

## `sources/llvm-project/clang/test/SemaCXX/diagnose_if-ext.cpp`
Purpose: confirms `diagnose_if` is treated as a Clang extension under `-Wpedantic`. Symbols are overloaded `foo` declarations using GNU attribute spelling. Integration role: warning-policy check for extension diagnostics; risk is only language-extension reporting.

## `sources/llvm-project/clang/test/SemaCXX/diagnose_if-warning-group.cpp`
Purpose: tests `diagnose_if`’s optional warning-group argument: unknown groups, empty groups, interaction with `-Werror`, pragma suppression, and fatal/non-fatal warning behavior. Key symbols are `diagnose_if_wcomma`, `diagnose_if_wcomment`, `diagnose_if_wabi_default_error`, `Wall`, `Wpedantic`, and `Wformat_extra_args`; config flips warning setups between `wall` and `wno-all`. Integration role: guards attribute-to-warning-group plumbing rather than semantic evaluation; risk is mismapping group severity or pragma suppression.

## `sources/llvm-project/clang/test/SemaCXX/diagnose_if.cpp`
Purpose: exhaustive `diagnose_if` behavior suite across templates, overloads, default args, members, conversions, operators, constructors, initializer lists, range-for ADL, `operator new`, contextual conversions, and constrained templates. Important symbols are many namespaces (`type_dependent`, `value_dependent`, `late_constexpr`, `late_parsed`, `member_templates`, `special_member_operators`, `ctors`, `GH160776`); config runs in C++14/C++20 and with the experimental constant interpreter. Integration role: this is the main semantic contract for `diagnose_if`; risk is high because attribute evaluation timing intersects overload resolution, constexpr evaluation, and template substitution.

## `sources/llvm-project/clang/test/SemaCXX/diagnostic-order.cpp`
Purpose: enforces deterministic ordering of diagnostics from ADL and template instantiation, plus stable warnings for undefined inline template members. Symbols are `Error<X,T>`, `f(X(),Y())`, conversion-heavy `Oper`, and `UndefButUsed<T>`. Integration role: protects reproducibility of diagnostic streams, important for tests and user trust; risk is nondeterministic iteration order in lookup/candidate collection.

## `sources/llvm-project/clang/test/SemaCXX/direct-initializer.cpp`
Purpose: covers direct-initialization syntax for scalars and classes, constructor overload resolution, and const/non-const conversion operator selection. Symbols are `X`, `Y`, `Z`, `Base`, and `Derived`. Integration role: basic constructor-call and conversion-operator regression test; risk is mostly overload viability and explicit-constructor handling.

## `sources/llvm-project/clang/test/SemaCXX/disallow_void_deref.cpp`
Purpose: checks that dereferencing `void*` is rejected both normally and inside C++20 requires-expressions/concepts. Symbols are `f(void*)`, concept `deref`, and `static_assert(deref<void*>)`. Integration role: ensures the invalid operation is surfaced through concept diagnostics with the failed requirement note; risk is poor constraint-diagnostic plumbing.

## `sources/llvm-project/clang/test/SemaCXX/discrim-union.cpp`
Purpose: no-diagnostics test for a constexpr discriminated-union implementation using recursive unions, manual destruction, forwarding/move helpers, and typed access. Important symbols are `detail::either_impl`, wrapper `either<T...>`, constructors via `a<T>`/`an<T>`, and `get<N>/get<U>`. Integration role: exercises constant-evaluation and union member access patterns in user-level variant-like code; risk is subtle constexpr or union lifetime regressions.

## `sources/llvm-project/clang/test/SemaCXX/dllexport-constrained-inherited-ctor.cpp`
Purpose: regression for Windows dllexport propagation with constrained inherited constructors and constrained base methods that should be skipped when constraints fail. Key config is Windows triples with `-fms-extensions -std=c++20`; symbols are `ConstrainedBase<B>`, `ConstrainedChild`, `BaseWithConstrainedMethod<T>`, and `MethodChild`. Integration role: protects class-level DLL attribute propagation from forcing invalid instantiation of constrained-out members; risk is ABI/export machinery ignoring `requires`.

## `sources/llvm-project/clang/test/SemaCXX/dllexport-explicit-instantiation.cpp`
Purpose: tests warnings around `__declspec(dllexport)` on explicit instantiation declarations/definitions, with distinct MSVC vs MinGW behavior. Symbols are template `S<T>` and explicit instantiations for `short/int/long`; config toggles `-Wdllexport-explicit-instantiation`. Integration role: diagnostic-policy test for platform-specific dllexport rules; risk is target-dependent warning drift.

## `sources/llvm-project/clang/test/SemaCXX/dllexport-pr22591.cpp`
Purpose: regression for dllexported classes forcing implicit special-member generation in old MSVC-style modes, especially with inaccessible constructors. Symbols are `NonCopyable` and dllexported `S`. Integration role: ensures pre-C++11 MS ABI export paths still instantiate enough to diagnose inaccessible members, while newer modes avoid spurious errors.

## `sources/llvm-project/clang/test/SemaCXX/dllexport.cpp`
Purpose: master suite for `dllexport` semantics across variables, functions, templates, classes, members, inheritance propagation, deleted/defaulted members, lambdas, and target-specific behavior across MSVC/MinGW/Itanium/PS. Important symbols span the entire file: export/import precedence cases, exported templates and specializations, `ExportMembers`, `ExportDefaulted*`, `MemFunTmpl`, `ExportClassTmplMembers`, and inherited-constructor warnings; config matrix is extensive and warning-sensitive. Integration role: cornerstone ABI/Sema test for Windows-style DLL attributes and propagation rules; risk is very high because changes affect linkage checks, template instantiation, attribute merging, and target-specific diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/dllimport-constexpr.cpp`
Purpose: tests that imported symbols can be used as NTTPs and member pointers, but not for `constexpr` initialization because their addresses are not constant expressions. Symbols are `imported_func`, `imported_int`, `Foo::imported_method`, templates `Template*`, and `StaticConstexpr`. Integration role: guards the distinction between template-argument acceptability and constant-expression rules for `dllimport`; risk is misclassifying imported addresses as constexpr-capable.

## `sources/llvm-project/clang/test/SemaCXX/dllimport-memptr.cpp`
Purpose: minimal no-diagnostics check that a member pointer to a `dllimport` method is a valid NTTP. Symbols are `Foo::get_a` and `HasValue<&Foo::get_a>`. Integration role: small ABI-facing sanity test for member-pointer formation with imported methods.
