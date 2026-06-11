## `sources/llvm-project/clang/test/Parser/cxx-ambig-init-templ.cpp`
- Purpose: stress-test parser disambiguation between default/member initializers, template-ids, operator names, pointer-to-members, and declarations in class scope under `-std=c++11`.
- Key items: `struct S` fields `k1`..`k12`, `mp*`, `np1`; nested templates `a`, `T2`, `T3`; namespaces `NoAnnotationTokens`, `ImplicitInstantiation`, `CWG325`, `Operators`, `ElaboratedTypeSpecifiers`, `PR20459`.
- Role / risks / notes: integration is purely parser + diagnostics (`-verify`), especially longest-match and annotation-token cleanup. Watch implicit instantiation during disambiguation (`HasError<int>`), operator-token parsing in template args, and cases where recovery intentionally accepts odd parses to avoid crashes.

## `sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr-asan.cpp`
- Purpose: regression for a former use-after-free in `ParseCXXAmbiguousParenExpression` on malformed `int H((int()[)]);`.
- Key items: ASan-oriented syntax-only test with bracket/expr mismatch diagnostics.
- Role / risks / notes: protects parser token-buffer lifetime during ambiguous parenthesized-expression recovery; minimal semantic content, high crash-repro value.

## `sources/llvm-project/clang/test/Parser/cxx-ambig-paren-expr.cpp`
- Purpose: checks disambiguation of `(T())` between type-id casts and expressions, plus tentative parsing in conditions.
- Key items: `f()` exercises postfix `++`, `operator[]`, cast-vs-call behavior; `test(int)` uses `cls::type`, `ns::rec`, `::rec` inside `result(...).check()`.
- Role / risks / notes: depends on typedef/class lookup and operator grammar. Study the “parse only once” compound-literal warning and the special handling of empty parens / postfix `++`.

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-closing-in-switch.cpp`
- Purpose: verifies recovery when `[[fallthrough` is missing `]]` inside a `switch`.
- Key items: expects `expected ']'` then `expected statement`.
- Role / risks / notes: parser must resynchronize after malformed statement attribute without corrupting following `case` parsing.

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-closing.cpp`
- Purpose: top-level malformed attribute recovery for `[[assume0;;`.
- Key items: missing `]` plus failed external declaration.
- Role / risks / notes: guards file-scope attribute parsing and diagnostic quality on incomplete attribute-specifiers.

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-second-closing-in-switch.cpp`
- Purpose: switch-statement recovery when only one closing bracket is present in `[[fallthrough];;`.
- Key items: same shape as prior switch test but different malformed token stream.
- Role / risks / notes: ensures parser distinguishes first/second bracket loss and still reports a following bad statement cleanly.

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-with-semi-before-closing.cpp`
- Purpose: malformed top-level attribute with stray `;` before `]]`.
- Key items: `[[fallthrough;]]` should produce missing `]` and bad `unqualified-id`.
- Role / risks / notes: useful for attribute-list tokenization around semicolons, not semantics.

## `sources/llvm-project/clang/test/Parser/cxx-attributes.cpp`
- Purpose: broad parser/diagnostic coverage for GNU + C++11 attributes in declarations, bit-fields, friend-like contexts, and malformed attribute syntax.
- Key items: visibility + `[[nodiscard]]`, nested template member error in `X`, `PR17666`, `GH184954`, comma-heavy attribute lists, broken `[[foo`.
- Role / risks / notes: integrates attribute appertainment rules with declaration parsing, including MSVC-mode divergences. Study placement-sensitive failures versus “unknown attribute ignored” warnings.

## `sources/llvm-project/clang/test/Parser/cxx-bad-cast-diagnose-broken-template.cpp`
- Purpose: ensure a broken trait instantiation does not hide the real diagnostic for `throw Exception("some error")`.
- Key items: `StringTrait<const char[N]>` has bad `MissingIntT`; `String(T&, typename StringTrait<T>::CharType=0)`; `Exception(String const&)`.
- Role / risks / notes: parser/sema should still diagnose illegal functional-style cast to `Exception`, not derail on unrelated template damage.

## `sources/llvm-project/clang/test/Parser/cxx-bool.cpp`
- Purpose: basic parser acceptance for built-in `bool`, `true`, `false`, and indexing with boolean operands.
- Key items: globals `a`, `b`; namespace `pr34273` with `"clang"[true]` and `true["clang"]`.
- Role / risks / notes: tiny no-diagnostics test; mainly a sanity baseline for keyword handling and array-subscripting expressions.

## `sources/llvm-project/clang/test/Parser/cxx-casting.cpp`
- Purpose: exercises all C++ named casts, `<::` digraph hazards, template-id parsing, and several crash/regression cases.
- Key items: `const_cast_test`, `dynamic_cast_test`, `reinterpret_cast_test`, `static_cast_test`; namespaces `test1`, `test2`, `test3`; PR19748/19751/13619.
- Role / risks / notes: integration hotspot between lexer digraph handling and parser cast/template parsing across C++98/11/14. Study the many `expected-error` lines around `<::`, macros `LC/LCC`, and C-style cast ambiguities.

## `sources/llvm-project/clang/test/Parser/cxx-class-template-specialization.cpp`
- Purpose: rejects `class A::f<int>;` where `f` is a function template, not a class template.
- Key items: `struct A { template<typename T> void f(); };`.
- Role / risks / notes: narrow name-kind validation test for parser/sema at explicit-specialization syntax points.

## `sources/llvm-project/clang/test/Parser/cxx-class.cpp`
- Purpose: very broad class-scope parser recovery suite covering access specifiers, pure-specifiers, constructors/destructors, friend errors, default member initializers, and malformed class members.
- Key items: `class C`, `class D/E/F`, namespaces `ctor_error`, `DtorErrors`, `BadFriend`, `PR41192`, `ArrayMemberAccess`, final `pr11109r3`.
- Role / risks / notes: heavy integration with class grammar, declaration recovery, and special member-name rules across language modes. High-risk study areas are destructor qualification diagnostics, access-specifier recovery, and late-file EOF-sensitive cases.

## `sources/llvm-project/clang/test/Parser/cxx-concept-declaration.cpp`
- Purpose: minimal concept parsing test plus rejection of using a concept name as a class template.
- Key items: `concept C1`, `concept C`, and `class C<int> {};`.
- Role / risks / notes: covers concept-as-symbol-kind, not full concepts semantics.

## `sources/llvm-project/clang/test/Parser/cxx-concepts-ambig-constraint-expr.cpp`
- Purpose: checks longest-token-sequence parsing for ambiguous constraint-expressions, specifically conversion-type-id syntax.
- Key items: `template <typename T> requires T::operator short unsigned int foo();`.
- Role / risks / notes: parser should consume `unsigned int` as part of the conversion-type-id and then diagnose the declaration shape.

## `sources/llvm-project/clang/test/Parser/cxx-concepts-requires-clause.cpp`
- Purpose: comprehensive requires-clause parsing on functions, classes, members, variables, aliases, lambdas, and invalid non-primary expressions.
- Key items: template `A<T>`, member templates `Mfoo/M/Mx/MQ`, `B1`..`B6`, `bar` overloads, `B<T>` member constraints, `GH78524`, `GH51868`.
- Role / risks / notes: integrates requires-clause grammar with declaration parsing and dependent contexts under C++20/23. Study parentheses requirements around atomic constraints and lambda/template nesting inside `requires requires`.

## `sources/llvm-project/clang/test/Parser/cxx-condition.cpp`
- Purpose: validates classic C++ condition grammar for `if/while/switch/for`, especially declaration conditions.
- Key items: `struct S`, tests for missing initializers and forbidden parenthesized initializer in `if (S a(42))`.
- Role / risks / notes: good reference for pre-C++11 condition rules; parser must distinguish declaration from expression cleanly.

## `sources/llvm-project/clang/test/Parser/cxx-decl.cpp`
- Purpose: large declaration parser recovery suite spanning nested-name typos, labels, commas vs semicolons, bogus typedef function definitions, misplaced attributes, template syntax, and shadowing/tag issues.
- Key items: namespaces `Commas`, `TestIsValidAfterTypeSpecifier`, `PR5066`, `NNS`, `rdar37099386`; many malformed top-level/member declarations.
- Role / risks / notes: core integration test for declaration parser resilience across C++98/11 and `-Wredundant-parens`. High-value study areas are typo recovery for `y:a`, declarator-vs-expression ambiguity, and redundant-paren diagnostics around qualified declarators.

## `sources/llvm-project/clang/test/Parser/cxx-declarator-attribute-crash.cpp`
- Purpose: crash/regression test for malformed declarator plus attribute sequence `[][[h]]l`.
- Key items: stacked expected diagnostics for brackets/type specifier/unknown attribute/array definition.
- Role / risks / notes: guards parser recovery when attribute syntax appears in an impossible declarator position.

## `sources/llvm-project/clang/test/Parser/cxx-default-args.cpp`
- Purpose: parser recovery and ambiguity tests for default arguments, especially templates and skipped-token recovery.
- Key items: `class C::m`, `struct X::f(int x = 1:)`, `struct T` functions `f1`..`f8`, `struct U`, `GH196725`.
- Role / risks / notes: integrates default-arg expression parsing with template-id disambiguation and declaration completion; `f8` is especially dense for study.

## `sources/llvm-project/clang/test/Parser/cxx-default-delete.cpp`
- Purpose: checks misuse and valid use of `= delete` / `= default` in C++11.
- Key items: globals `i`..`t`, `struct foo`, `baz`, `quux`, `attrs`.
- Role / risks / notes: parser must classify deleted/defaulted definitions as function-only, and reserve `default` mostly for special members.

## `sources/llvm-project/clang/test/Parser/cxx-ext-delete-default.cpp`
- Purpose: ensures `= delete` / `= default` are accepted as C++11 extensions in C++98 mode with warnings.
- Key items: `struct A`, deleted copy operations, defaulted ctor/dtor, free `f() = delete`.
- Role / risks / notes: language-mode gating test; useful when studying extension diagnostics rather than syntax itself.

## `sources/llvm-project/clang/test/Parser/cxx-extern-c-array.cpp`
- Purpose: simple no-diagnostics coverage for `extern "C"` array declarations/definitions.
- Key items: `myarray`, `anotherarray`.
- Role / risks / notes: sanity check that linkage-specification and incomplete array declarators compose correctly.

## `sources/llvm-project/clang/test/Parser/cxx-extra-semi.cpp`
- Purpose: warning/fix-it coverage for extra semicolons in classes, unions, and namespace/file scope.
- Key items: class `A`, union `B`, multiple RUN lines including `-fixit`.
- Role / risks / notes: parser accepts syntax; diagnostics layer distinguishes pedantic vs `-Wextra-semi` behavior and fix-it stability.

## `sources/llvm-project/clang/test/Parser/cxx-extra-virtual-specifiers.cpp`
- Purpose: rejects `override` outside class definitions and checks fix-it removal.
- Key items: `A::foo`, free functions `f1`, `f2`, local declaration in `test()`.
- Role / risks / notes: narrow virtual-specifier placement test with parseable-fixit output.

## `sources/llvm-project/clang/test/Parser/cxx-friend.cpp`
- Purpose: covers friend declarations inside and outside class scope, unelaborated friend syntax, and redefinition through friend definitions.
- Key items: classes `C/A/B/E`, union `U`, free `bar`, invalid top-level `friend`.
- Role / risks / notes: ties friend parsing to scope rules and C++11 extension warnings for unelaborated/non-class friend types.

## `sources/llvm-project/clang/test/Parser/cxx-in-c.c`
- Purpose: parser rejection of C++-only constructs in a `.c` test path.
- Key items: `void f0(int x) : {};`, `void f1(int x) try {};`, stray `::;`.
- Role / risks / notes: validates parser diagnostics in C mode when fed C++-like tokens.

## `sources/llvm-project/clang/test/Parser/cxx-invalid-for-range.cpp`
- Purpose: recovery tests for malformed range-for declarations using operator names / missing expressions.
- Key items: namespace `N::X`, `f1()` with `auto operator new`, `f2()` with `a operator== :`.
- Role / risks / notes: parser must emit range-for-specific errors and still recover statement structure.

## `sources/llvm-project/clang/test/Parser/cxx-invalid-function-decl.cpp`
- Purpose: regression suite for malformed member-initializer syntax in non-constructors and constructor base/member initializer lists.
- Key items: `f1/f2/f3`, templates `Base1/Base2`, `struct S` constructors, `GH113722`.
- Role / risks / notes: protects against infinite loops / bad skipping when `::new`, `::delete`, stray `::`, or broken default args appear in function-declarator contexts.

## `sources/llvm-project/clang/test/Parser/cxx-invalid-using-decl-in-constexpr-crash.cpp`
- Purpose: crash regression for malformed `using` alias inside `constexpr` function.
- Key items: `using TT = struct T[;`.
- Role / risks / notes: tiny parser-resilience test around alias declarations in block scope.

## `sources/llvm-project/clang/test/Parser/cxx-keyword-identifiers.cpp`
- Purpose: verifies invalid use of keywords as parameter/member names and related recovery.
- Key items: `foo1`..`foo6`, local `int case`, `struct Foo::bar(*decltype(1) aux)`.
- Role / risks / notes: good study file for parser diagnostics on identifier classification and downstream recovery quality.

## `sources/llvm-project/clang/test/Parser/cxx-member-crash.cpp`
- Purpose: crash-only test for badly formed out-of-class member definition inside a template-heavy iostream-like snippet.
- Key items: incomplete standard-like declarations, nested `_M_extract_float` definition.
- Role / risks / notes: diagnostics are intentionally unimportant; only “8 errors generated” matters. Useful for parser robustness under dense dependent syntax.

## `sources/llvm-project/clang/test/Parser/cxx-member-init-missing-paren-crash.cpp`
- Purpose: crash regression for missing `)` in constructor initializer `ab_(false {}`.
- Key items: class `Test`, ctor, getter, missing final semicolon/brace context.
- Role / risks / notes: ensures recovery through broken member-initializer lists without hard failure.

## `sources/llvm-project/clang/test/Parser/cxx-member-initializers.cpp`
- Purpose: covers constructor member/base initializer parsing, especially `{}` vs `()` ambiguities and template-argument interactions.
- Key items: simple structs `x/y/z`, namespace `PR16480` with `X<n>`, `A`..`G`, `Errs`; class `G` default-argument expressions.
- Role / risks / notes: important for parser decisions around `X<a<b>{0}` and similar token streams that can be templates or expressions. Some FIXME comments mark known grammar gray areas.

## `sources/llvm-project/clang/test/Parser/cxx-namespace-after-missing-semicolon.cpp`
- Purpose: verifies that a missing semicolon after a bad macro-like declaration does not poison later namespace parsing.
- Key items: `UNKNOWN_MACRO_1`, namespace `foo`, `UNKNOWN_MACRO_2`, namespace `baz`.
- Role / risks / notes: recovery/resynchronization test at file scope.

## `sources/llvm-project/clang/test/Parser/cxx-namespace-alias.cpp`
- Purpose: basic rejection tests for invalid namespace alias targets.
- Key items: `namespace A = B;`, `namespace A = !;`, `namespace A = A::!;`.
- Role / risks / notes: focused on namespace-name expectation and undeclared-name recovery.

## `sources/llvm-project/clang/test/Parser/cxx-nested-name-spec.cpp`
- Purpose: malformed nested-name-specifier recovery inside a namespace definition.
- Key items: broken `namespace a { b c ( a:c::`.
- Role / risks / notes: lexer/parser coordination test for `:` vs `::`, missing braces, and follow-on unqualified-id recovery.

## `sources/llvm-project/clang/test/Parser/cxx-nested-name.cpp`
- Purpose: no-diagnostics sanity test for `<` comparison next to nested-name-specifier/template-id syntax.
- Key items: `binary_operator::N::A<int>::y`, `f(int x) { (void)(x < N::A<int>::y); }`.
- Role / risks / notes: ensures parser does not over-eagerly treat `<` as template-argument start in expression context.

## `sources/llvm-project/clang/test/Parser/cxx-reference.cpp`
- Purpose: baseline reference and cv-qualification diagnostics, including rvalue references in old modes.
- Key items: `char *& bar`, typedef `A = int &`, warnings on `const A`, errors on `int & const/volatile`, typedef `RV = int &&`.
- Role / risks / notes: small but useful for declarator semantics and mode-gated rvalue-reference extensions.

## `sources/llvm-project/clang/test/Parser/cxx-stmt.cpp`
- Purpose: exercises try/catch grammar, function-try-blocks, asm syntax, and a malformed declaration/statement mix in `f6`.
- Key items: `f1`..`f6`, `struct A`, `Type` enum collision, asm variants.
- Role / risks / notes: parser must distinguish statement grammar from declarators in tricky comma-separated contexts and handle constructor try blocks correctly.

## `sources/llvm-project/clang/test/Parser/cxx-template-argument.cpp`
- Purpose: template-argument parsing and recovery suite, especially `>` token boundaries, missing args, and nested template-ids in bad contexts.
- Key items: `A<int+>`, namespace `greatergreater`, `PR5925`, `PR13210`, `pr16225add`, `PR18793`, `r360308_regression`, `GH95598`.
- Role / risks / notes: central test for right-angle handling across language modes and delayed template parsing. Study `> =`, `>>`, and non-type template arg expressions involving comparisons.

## `sources/llvm-project/clang/test/Parser/cxx-template-decl.cpp`
- Purpose: very broad template-declaration parser suite: malformed headers, template-template params, shadowing, explicit specialization/instantiation errors, and recovery/crash regressions.
- Key items: early `export`/`template < ;` failures, many `shadow*` cases, `PR17637`, `explicit_partial_specializations`, `broken_baseclause`, `PR45239`, `PR46231`, `PR99933`.
- Role / risks / notes: core coverage for template grammar across GNU++14/17 and delayed parsing. High-value study targets are shadowing diagnostics, template-template parameter parsing, and malformed base clauses.

## `sources/llvm-project/clang/test/Parser/cxx-template-recovery.cpp`
- Purpose: ensures recovery from an out-of-class member template definition naming undeclared `Foo`.
- Key items: `void Foo<T>::Bar(void*)`, namespace `baz`, subsequent valid declarations.
- Role / risks / notes: verifies one bad template definition does not break later namespace-qualified declarations.

## `sources/llvm-project/clang/test/Parser/cxx-template-template-recovery.cpp`
- Purpose: recovery when concepts or variable templates are incorrectly passed as template-template arguments.
- Key items: concepts `a::C1`, `a::b::C2`, `C3`; variable templates `V1/V2/V3`; `test<template<typename> typename C>`.
- Role / risks / notes: parser/sema should point at the original declaration kind (“not a class or alias template”) and also reject concept names in ordinary declaration positions.

## `sources/llvm-project/clang/test/Parser/cxx-throw.cpp`
- Purpose: basic throw-expression parsing plus invalid use in exception-spec and expression contexts.
- Key items: various `throw` forms in `foo()`, bad `__extension__ throw 1`, `(void)throw`, `void f() throw(static);`.
- Role / risks / notes: small but useful for statement/expression grammar and deprecated dynamic-exception-spec parsing.

## `sources/llvm-project/clang/test/Parser/cxx-typeid.cpp`
- Purpose: sanity test for `typeid` syntax.
- Key items: `typeid(int)`, `typeid(0)`, malformed `typeid 1`.
- Role / risks / notes: minimal parser coverage; note fake `std::type_info` forward declaration to avoid headers.

## `sources/llvm-project/clang/test/Parser/cxx-typeof.cpp`
- Purpose: GNU `typeof` / `__typeof` parsing in C++ with one mode-sensitive member access case.
- Key items: `typeof pi[x] y;`, `__typeof(S::i) foo();`.
- Role / risks / notes: checks extension behavior and pre-C++11 rejection of non-static member access in type context.

## `sources/llvm-project/clang/test/Parser/cxx-undeclared-identifier.cpp`
- Purpose: recovery around implicit-int-like undeclared identifiers and invalid qualified names.
- Key items: namespace `ImplicitInt`, `S::f() {}`, `int f(a::b::c);`, `class Foo::Bar`.
- Role / risks / notes: validates that parser still forms declarations well enough to emit undeclared-identifier diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx-using-declaration.cpp`
- Purpose: parser/lookup coverage for `using` declarations, template specialization misuse, shadowed tags, and inherited member overloads.
- Key items: namespace `A`, `using typename A::SA`, class `D : B`, `using E::funcE<int>`, `ShadowedTagNotes`.
- Role / risks / notes: combines parser acceptance with name lookup ambiguities; the comment on `SA x` marks a known handling gap.

## `sources/llvm-project/clang/test/Parser/cxx-using-directive.cpp`
- Purpose: validates `using namespace` placement and namespace-name lookup errors.
- Key items: namespace/class name collisions in `B`, `C`, `D`, invalid global `using namespace !`, block-scope `using namespace B/C`.
- Role / risks / notes: useful for namespace vs class lookup and “did you mean” suggestions.

## `sources/llvm-project/clang/test/Parser/cxx-variadic-func.cpp`
- Purpose: variadic function parser tests, including ambiguous `int(... )`, default args with pack expansions, and GH153445.
- Key items: `f(...)` local declaration warning, invalid `h(int n..., int m);`, `S::f/g`, `S2::f`.
- Role / risks / notes: parser must distinguish C-style varargs from pack expansions and default-arg ellipsis corner cases.

## `sources/llvm-project/clang/test/Parser/cxx03-attributes.cpp`
- Purpose: confirms Clang-style attributes in a constructor parameter are accepted in C++03 mode.
- Key items: `S([[clang::lifetimebound]] int&)`.
- Role / risks / notes: narrow extension-acceptance test with no diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx03-lambda-extension.cpp`
- Purpose: warns that lambdas are a C++11 extension in C++03.
- Key items: `[]() {};`.
- Role / risks / notes: tiny language-mode gating check.

## `sources/llvm-project/clang/test/Parser/cxx0x-ambig.cpp`
- Purpose: major C++11 ambiguity suite for `final`, enum-base vs bit-field, trailing-return disambiguation, ellipsis placement, and braced-init declarators.
- Key items: namespaces `final`, `bitfield`, `trailing_return`, `ellipsis`, `braced_init_list`.
- Role / risks / notes: high parser value because many cases are syntactically plausible both ways. Study `struct S final`, `enum E : T (...)`, and ellipsis pack-vs-varargs diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx0x-attributes-preprocessor-tokens.cpp`
- Purpose: warns on preprocessor tokens (`#`, `##`, digraphs) inside C++11 attributes and checks preprocessor output expansion.
- Key items: `ATTR_STR`, `ATTR_PASTE`, functions `f1`..`f14`, FileCheck expectations.
- Role / risks / notes: integrates parser and preprocessor token classification; useful for attribute argument lexing rather than semantics.

## `sources/llvm-project/clang/test/Parser/cxx0x-attributes.cpp`
- Purpose: exhaustive C++11 attribute grammar/appertainment suite with GNU/declspec interaction, statements, lambdas, namespaces, aliases, enums, friends, pack expansions, and malformed placements.
- Key items: many declaration forms, namespace `arguments`, `GccConst`, `GccASan`, `FriendClassesWithAttributes`, `Ordering`, `P2361`.
- Role / risks / notes: one of the central parser tests for attribute placement. Study by category: declarators, statements, type positions, using-decls, friend decls, lambda placement, and vendor attributes.

## `sources/llvm-project/clang/test/Parser/cxx0x-condition.cpp`
- Purpose: C++11-specific condition parsing, especially brace-init and type/expression ambiguities.
- Key items: `if (S(a))`, `if (S(n))`, `if (S b(a))`, `if (S{s})`, `if (S(b){a})`.
- Role / risks / notes: complements `cxx-condition.cpp` by covering list-initialization and additional vexing-parse style cases.

## `sources/llvm-project/clang/test/Parser/cxx0x-decl.cpp`
- Purpose: C++11/20 declaration parser suite covering opaque enums, deleted/defaulted member semicolons, alias-declaration edge cases, duplicate specifiers, structured return types, and more.
- Key items: namespaces `Commas`, `EnumBase`, `OpaqueEnumDecl`, `UsingDeclAttrs`, `DuplicateSpecifier`, `AliasDeclEndLocation`; final dangling `using`.
- Role / risks / notes: broad integration test for newer decl-specifiers and diagnostics. Watch opaque enum restrictions, duplicate specifier combinations, and EOF-sensitive alias parsing.

## `sources/llvm-project/clang/test/Parser/cxx0x-for-range.cpp`
- Purpose: range-for parsing and fix-it coverage, especially mistaken `=` instead of `:`.
- Key items: `pair/map/tie`, PR19176 with macro-expanded `FORRANGE`, GH63010 ternary-vs-range ambiguities.
- Role / risks / notes: parser must recognize range-for forms early enough to produce targeted fixes and avoid misparsing conditional expressions.

## `sources/llvm-project/clang/test/Parser/cxx0x-in-cxx98.cpp`
- Purpose: warns on various C++11 features when parsed in C++98.
- Key items: inline namespace, variadic templates, rvalue refs, `final/override`, braced `new int {}`, `auto Auto::n`, conversion/member-pointer expressions.
- Role / risks / notes: language-mode compatibility coverage, not deep parser recovery.

## `sources/llvm-project/clang/test/Parser/cxx0x-keyword-attributes.cpp`
- Purpose: same placement matrix as `cxx0x-attributes.cpp` but for keyword-style target attributes substituted via `sed` (`__arm_streaming` / `__arm_inout("za")`).
- Key items: `ATTR_USE` / `ATTR_NAME` placeholders, many declarations/statements/friends/base-specs.
- Role / risks / notes: ensures parser treats keyword attributes with the same placement restrictions as standard attributes while preserving target-specific diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx0x-lambda-expressions.cpp`
- Purpose: large lambda grammar and recovery suite spanning captures, designator ambiguities, delete-expression interaction, init-captures, attributes, missing parens, and template instantiation.
- Key items: `class C` methods `f`, `designator_or_lambda`, `delete_lambda`, `init_capture`, `attributes`, `missing_parens`; `PR22122`, `PR42778`, `GH63880`.
- Role / risks / notes: central parser test for lambda syntax evolution from C++11 onward. Study capture-list errors, `delete []` vs lambda, and attribute placement around lambda declarators/bodies.

## `sources/llvm-project/clang/test/Parser/cxx0x-literal-operators.cpp`
- Purpose: basic user-defined literal operator parsing.
- Key items: invalid `operator "" (const char *)`, reserved suffix warning for `"k"` and `tester`.
- Role / risks / notes: small syntax-kind check around literal operator names.

## `sources/llvm-project/clang/test/Parser/cxx0x-member-initializers.cpp`
- Purpose: default member initializer parsing/recovery plus some valid C++11 member-init forms.
- Key items: bad `int n = 4 + ;`, missing semicolon consumption in `struct T`, valid `V1`, template-heavy `struct A`, `PR19993`.
- Role / risks / notes: guards deferred initializer parsing and token consumption inside class scope.

## `sources/llvm-project/clang/test/Parser/cxx0x-override-control-keywords.cpp`
- Purpose: verifies `final` and `override` remain contextual, usable as identifiers/member names where appropriate.
- Key items: `Base`, `S`, `T`, forward `struct override`, `Base2`, `A`.
- Role / risks / notes: no-diagnostics test for context-sensitive keyword handling.

## `sources/llvm-project/clang/test/Parser/cxx0x-rvalue-reference.cpp`
- Purpose: minimal rvalue-reference semantics and reference-to-reference rejection.
- Key items: `r1`, typedef `R = int &&`, `r2`, bad `int & &&ar`.
- Role / risks / notes: small declarator sanity test.

## `sources/llvm-project/clang/test/Parser/cxx11-base-spec-attributes.cpp`
- Purpose: checks standard attribute placement on base specifiers in C++11.
- Key items: structs `B`..`H`, valid leading `[[ ]]`, invalid mid-position attributes, `[[noreturn]]`, unknown attribute warning.
- Role / risks / notes: focused integration of attribute appertainment with base-specifier grammar.

## `sources/llvm-project/clang/test/Parser/cxx11-brace-initializers.cpp`
- Purpose: parser acceptance for brace-initialization, trailing commas, template static data init, and conditional-operator rejection of init-lists.
- Key items: `S`, `f`, `test1`, namespace `PR14948`, `conditional1/2`.
- Role / risks / notes: useful baseline for list-init syntax and where initializer lists are explicitly forbidden in expressions.

## `sources/llvm-project/clang/test/Parser/cxx11-stmt-attributes.cpp`
- Purpose: statement-attribute parsing across all major statement forms, with unknown-attribute warnings and invalid standard-attribute errors.
- Key items: `foo(int i)`, many `[[unknown_attribute]]` placements, `alignas(8);`, `[[carries_dependency]]` misuse, pragma-after-attribute tail case.
- Role / risks / notes: key reference for statement appertainment rules and recovery when attributes precede pragmas or invalid statements.

## `sources/llvm-project/clang/test/Parser/cxx11-templates.cpp`
- Purpose: checks C++11 template grammar additions and pack placement diagnostics, including illegal templated `static_assert`.
- Key items: top-level/member `static_assert` templates, namespace `Ellipsis` with `f/g/h/i/j`.
- Role / risks / notes: strong study file for parameter-pack declaration grammar and misleading `...` placements that turn into varargs.

## `sources/llvm-project/clang/test/Parser/cxx11-type-specifier.cpp`
- Purpose: rejects `constexpr` inside type-specifier-seq and tests trailing-return parsing.
- Key items: conversion operator `operator constexpr int()`, `new constexpr int`, catch parameter, `auto f() -> unknown`.
- Role / risks / notes: small but useful for differentiating decl-specifiers from type names.

## `sources/llvm-project/clang/test/Parser/cxx11-user-defined-literals.cpp`
- Purpose: extensive UDL parsing/diagnostic suite across preprocessor directives, linkage specs, asm, attributes, literal operator declarations, Unicode suffix equivalence, and concatenation.
- Key items: many invalid preprocessor contexts, `operator""_id` overload set, malformed operator declarations, Unicode suffix tests (`µs`, `Å`, `𐀀`, `℮`), invalid `¢`.
- Role / risks / notes: major lexer+parser integration test. Study it for where UDL suffixes are forbidden, how source locations are preserved across line splices, and suffix canonicalization/redefinition behavior.

## `sources/llvm-project/clang/test/Parser/cxx1z-attributes.cpp`
- Purpose: C++17 namespace/enumerator attribute placement tests.
- Key items: namespace definitions/alias with attributes, nested namespace definition rejection, enum enumerators with `[[ ]]`.
- Role / risks / notes: focused on new C++17 appertainment rules, especially namespace aliases vs definitions.

## `sources/llvm-project/clang/test/Parser/cxx1z-class-template-argument-deduction.cpp`
- Purpose: large CTAD parser/sema suite covering allowed deduction contexts, forbidden type uses, typename-specifier interactions, and deduction-guide-like misparses.
- Key items: template `A`, guides `A()->A<int>`, namespaces `template_template_arg`, `injected_class_name`, `stmt`, `expr`, `decl`, `typename_specifier`, `within_template_arg_list`, `PR49735`, `GH107887`.
- Role / risks / notes: central file for understanding where class template argument deduction is syntactically permitted. High-risk areas are declarations that look like types but now admit deduction.

## `sources/llvm-project/clang/test/Parser/cxx1z-constexpr-lambdas.cpp`
- Purpose: mode-gated parsing of `constexpr` lambdas and duplicate specifier errors.
- Key items: `XL0`, `XL1`, `XL2`, `L`, `L2`, `L4`, `XL16`.
- Role / risks / notes: small evolution test from C++14 through C++23, mainly on specifier ordering/multiplicity.

## `sources/llvm-project/clang/test/Parser/cxx1z-decomposition.cpp`
- Purpose: structured binding parser suite across declarations, conditions/extensions, invalid specifiers, attributes, templates, and multi-declarator rejection.
- Key items: namespaces `SimpleDecl`, `ForRangeDecl`, `OtherDecl`, `BadSpecifiers`, `MultiDeclarator`, `Init`, `attributes`.
- Role / risks / notes: key parser test for decomposition declarations from C++17 to C++2c. Study the distinction between simple-declarations and contexts where structured bindings are intentionally forbidden.

## `sources/llvm-project/clang/test/Parser/cxx1z-fold-expressions.cpp`
- Purpose: fold-expression grammar and diagnostics, including operator consistency, required parentheses, and operand restrictions.
- Key items: `sum/product/all`, `bad1`..`bad12`, `greaterThan/rightShift`, `nestedFoldOperator`, `castSum/simpleSum`.
- Role / risks / notes: central C++17 expression parser coverage. The file is especially good for seeing how fold operators interact with `>`/`>>`, casts, and primary-expression status.

## `sources/llvm-project/clang/test/Parser/cxx1z-init-statement.cpp`
- Purpose: tests `if/switch` init-statements and condition disambiguation under C++17.
- Key items: various `if (T n = 0; ...)`, declaration vs expression cases, redeclaration scoping checks.
- Role / risks / notes: useful for init-statement grammar boundaries and block-scope lifetime/shadowing rules.

## `sources/llvm-project/clang/test/Parser/cxx1z-nested-namespace-definition.cpp`
- Purpose: covers nested namespace definition syntax, extension warnings in older modes, and invalid `inline namespace goo::bar`.
- Key items: `foo1::foo2::foo3`, `goo::bar`, traditional `bar1/bar2/bar3`.
- Role / risks / notes: parser + fix-it coverage for rewriting nested namespaces in pre-C++17 modes.

## `sources/llvm-project/clang/test/Parser/cxx1z-using-declaration.cpp`
- Purpose: C++17 multi-declarator `using` declarations and conflict diagnostics.
- Key items: namespace `B`, structs `X/Y/Z`, template `Q : T...`.
- Role / risks / notes: integrates parser support for comma-separated using-declarators with lookup/conflict handling.

## `sources/llvm-project/clang/test/Parser/cxx20-coroutines.cpp`
- Purpose: parser coverage for `co_await`, `co_yield`, `co_return`, `for co_await`, and `operator co_await` declarations.
- Key items: template `f`, structs `X/Y/Z`, free/member `operator co_await`, invalid operator declarations.
- Role / risks / notes: focused on coroutine tokens as expressions/statements and operator declaration shape constraints.

## `sources/llvm-project/clang/test/Parser/cxx20-using-enum.cpp`
- Purpose: negative tests for malformed `using enum`.
- Key items: `using enum A::+;`, bare `using enum;`, `using enum class;`, `using enum enum q;`.
- Role / risks / notes: narrow grammar check for the new using-enum form.

## `sources/llvm-project/clang/test/Parser/cxx23-assume.cpp`
- Purpose: parses and validates `[[assume(expr)]]` in C++23, including bad arity and expression-shape rules.
- Key items: valid boolean/integer/floating expressions, warnings for always-true ternary, invalid `[[assume]]`, `[[assume(x = 2)]]`, `[[assume(2, 3)]]`.
- Role / risks / notes: combines statement-attribute parsing with attribute-specific semantic restrictions.

## `sources/llvm-project/clang/test/Parser/cxx2a-abbreviated-templates.cpp`
- Purpose: no-diagnostics coverage for abbreviated function templates using concept-constrained `auto`.
- Key items: concepts `C`, `ns::D`; `foo1`..`foo9`; constructors `S1`..`S9`.
- Role / risks / notes: simple acceptance test for placeholder-type constraints in declarations/constructors.

## `sources/llvm-project/clang/test/Parser/cxx2a-bitfield-init.cpp`
- Purpose: parses C++20 bit-field initializers and disambiguates width expressions from assignment.
- Key items: `std_example::S` fields `x1/x2/y1/y3/z`, `T::y2`.
- Role / risks / notes: good study file for ternary/assignment ambiguity inside bit-field widths and default member initializers.

## `sources/llvm-project/clang/test/Parser/cxx2a-concept-declaration.cpp`
- Purpose: broad concept-declaration correctness suite: redefinitions, bad scopes, bad names, bad parameter lists, and invalid constraint expression types.
- Key items: `C1`..`C23`, namespace `N`, `integral_constant`, invalid `concept bool`, explicit-specialization-like forms.
- Role / risks / notes: strong reference for symbol-kind and constraint-type diagnostics around concept declarations.

## `sources/llvm-project/clang/test/Parser/cxx2a-concepts-requires-expr.cpp`
- Purpose: comprehensive requires-expression parser suite covering parameter lists, nested/type/compound/simple requirements, scope rules, and bad `typename` usage.
- Key items: `r1`..`r44`, helper templates `identity`, concepts `C1/C2`, GH73112.
- Role / risks / notes: central study file for requires-expression grammar. Particularly useful for parameter restrictions, requirement terminators, and dependent `template` qualification inside `typename`.

## `sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param-with-partial-id.cpp`
- Purpose: constrained template-parameter parsing when the concept-id is only partially specified.
- Key items: `C1`, `ns::C2`, invalid `template<C1 T>`, valid `template<C1<0> T>`, pack forms.
- Role / risks / notes: clarifies that missing concept arguments are diagnosed at parameter parsing time.

## `sources/llvm-project/clang/test/Parser/cxx2a-constrained-template-param.cpp`
- Purpose: constrained template-parameter coverage for type concepts, bad non-type/template-template concept use, and an annotation-lifetime regression.
- Key items: namespaces `type`, `non_type`, `temp`, `PR67235`.
- Role / risks / notes: distinguishes “type concept” from other concepts in parser/sema integration; `PR67235` protects annotation lifetime through lambdas in defaults.

## `sources/llvm-project/clang/test/Parser/cxx2a-designated-init.cpp`
- Purpose: designated-initializer parsing in C++ with copy/direct-init differences and narrowing diagnostics.
- Key items: `A`, `B b1/b2`, `C`, `D d1/d2`.
- Role / risks / notes: focuses on C++20 designated-init syntax and how it composes with explicit constructors and aggregate narrowing.

## `sources/llvm-project/clang/test/Parser/cxx2a-init-statement.cpp`
- Purpose: C++20 init-statement tests mixed with conditions and range-for declarations.
- Key items: template `A`, function pointer alias `F`, `Convertible`, several `for (init; cond/range)` variants.
- Role / risks / notes: parser must decide early whether the second clause is a condition or for-range-declaration and apply context-specific diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx2a-inline-nested-namespace-definition.cpp`
- Purpose: validates C++20 inline nested namespace definitions and related compatibility warnings/errors.
- Key items: invalid `namespace inline foo1::...`, invalid `inline namespace foo4::...`, valid reopened `valid1::valid2::inline valid3::...`.
- Role / risks / notes: good reference for placement of `inline` within nested namespace chains and reopen warnings.

## `sources/llvm-project/clang/test/Parser/cxx2a-placeholder-type-constraint.cpp`
- Purpose: placeholder-type-constraint parsing for constrained `auto` / `decltype(auto)` and bad concept kinds/arity.
- Key items: concepts `C`, `ns::D`; variable/function examples `foo`, `foo1`..`foo4`; namespaces `non_type`, `arity`.
- Role / risks / notes: key file for “expected `auto` or `decltype(auto)` after concept name” diagnostics.

## `sources/llvm-project/clang/test/Parser/cxx2a-spaceship.cpp`
- Purpose: parser precedence and attribute-placement tests around `<=>`.
- Key items: templates `X<0..3>`, overloaded `operator<<`, `operator<=>`, `operator<`; `PR41991` friend comparison operators.
- Role / risks / notes: shows precedence pitfalls between overloaded shift and spaceship, plus that attributes on friend `<` declarations are rejected in that position.

## `sources/llvm-project/clang/test/Parser/cxx2a-template-lambdas.cpp`
- Purpose: explicit template parameter list parsing for lambdas, including parameterless C++23 forms and malformed specifier ordering.
- Key items: `L0`..`L14`, invalid `XL0/XL1`, `GH64962`.
- Role / risks / notes: covers C++20 lambda templates and C++23 relaxed parameter-clause omissions.

## `sources/llvm-project/clang/test/Parser/cxx2b-auto-x.cpp`
- Purpose: C++23 `auto` as a functional-style cast / pseudo-constructor syntax and its ambiguity with declarations.
- Key items: `decltype(auto(42))`, `auto(&a)->n`, `auto{&a}->n`, `test()` with `auto(s)()->N/M`.
- Role / risks / notes: useful for new grammar edges and pre-C++23 compatibility warnings; parser ambiguity with declarations is the main study point.

## `sources/llvm-project/clang/test/Parser/cxx2b-init-statement.cpp`
- Purpose: C++23 init-statement support for alias declarations and rejection of unsupported `using enum` / using-declaration forms there.
- Key items: namespace `ns`, `for (using foo = int;...)`, `if/switch(using foo = int; ...)`, invalid `using ns::i`.
- Role / risks / notes: focused grammar evolution test for init-statements.

## `sources/llvm-project/clang/test/Parser/cxx2b-label.cpp`
- Purpose: warns on labels at end of compound statements as a C++23 change.
- Key items: labeled blocks in `test_label_in_func` and `switch` cases/default in `test_label_in_switch`.
- Role / risks / notes: simple compatibility diagnostic test.

## `sources/llvm-project/clang/test/Parser/cxx2b-lambdas-ext-warns.cpp`
- Purpose: extension/compatibility warnings for new C++23 lambda forms (`[] constexpr`, `static`, declaration attributes after introducer).
- Key items: `L1`..`L3`, namespace `GH161070` with `__arm_streaming` and `[[assume(true)]]` after `[]`.
- Role / risks / notes: complements the main lambda parser suite by focusing on warning policy across standards and target-specific attributes.

## `sources/llvm-project/clang/test/Parser/cxx2b-lambdas.cpp`
- Purpose: broad C++23 lambda grammar suite covering omitted parameter clauses, `static`, `consteval`, requires-clauses, duplicate specifiers, capture bans on static lambdas, and old-mode behavior.
- Key items: `LL0`..`LL3`, `L0`..`L16`, invalid `XL*`, `static_captures`, constexpr capture tests.
- Role / risks / notes: central reference for post-C++20 lambda syntax changes. Study specifier ordering and the hard rule that static lambdas cannot capture.

## `sources/llvm-project/clang/test/Parser/cxx2b-subscript.cpp`
- Purpose: C++23 multi-parameter/defaulted `operator[]` parsing and backward diagnostics in C++20.
- Key items: `struct S`, `Defaults`, variadic `T1`, `Variadic`, function `f()`.
- Role / risks / notes: highlights the language change from comma-expression subscripts to true multi-arg `operator[]`.

## `sources/llvm-project/clang/test/Parser/cxx2c-binding-pack.cpp`
- Purpose: C++2c structured binding pack syntax and diagnostics.
- Key items: `auto [x, ...rest, ...more_rest]`, `auto [y...]`, `auto [...]`, `auto [a, ..., b]`.
- Role / risks / notes: very focused early-grammar test for binding packs; useful because diagnostics are still evolving and purely syntactic.
