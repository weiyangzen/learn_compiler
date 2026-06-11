## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.fct.def/dcl.fct.def.default/p1.cpp`
Purpose: semantic regression test for which functions may be explicitly defaulted. Key symbols are `A`, `A2`, `B/C/D`; they probe defaulting of non-special members, comparison operators across pre-C++20/C++20, required special-member signatures, default arguments, ref-qualifiers, and implicit deletion/warning behavior. Integration role is `-verify` coverage for Clang’s defaulted-function diagnostics; study the pre/post-C++20 splits and the `C` / `D` cases where base-class copy semantics force deletion or type-mismatch warnings.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.fct.def/dcl.fct.def.default/p2.cpp`
Purpose: checks `constexpr` and exception-specification rules for explicitly defaulted special members. `S1`-`S5` cover when defaulted members may be `constexpr` or become implicitly `constexpr` on first declaration; `E1`-`E5` cover explicit `noexcept` differences versus implicit exception specs, with `static_assert(noexcept(...))` as the oracle. Integration is Sema constant-evaluation and exception-spec propagation; the in-file `FIXME` marks a known hole around temporary destruction in `noexcept(take_e2(make_e2()))`.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.fct.def/dcl.fct.def.delete/p4.cpp`
Purpose: enforces that a deleted explicit specialization must be its first declaration. `func<int>() = delete` is valid when first, while `func2<int>()` first declared normally then deleted is rejected. This is a narrow Sema template-specialization ordering test.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.fct.def/dcl.fct.def.general/p2.cpp`
Purpose: contrasts a deleted function definition with a normal definition when using an incomplete parameter/return type. `Incomplete f(Incomplete) = delete;` is accepted, but `Incomplete g(Incomplete) {}` diagnoses incomplete return type and parameter object creation. Integration role: confirms deleted definitions bypass requirements that matter for full function-body formation.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.fct.def/dcl.fct.def.general/p8.cpp`
Purpose: validates `__func__` type and constexpr usability inside a function definition. `check<const char[N]>`, `startswith`, and `contains` prove that `decltype(__func__)` is an array type and that the contents include the function name. This is a small semantic/constexpr regression for function-local predefined identifiers.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.aggr/p1.cpp`
Purpose: broad aggregate-initialization test across C++11/14/17 rule changes. `Aggr`, `NonAggr1a`-`NonAggr7`, `MaybeAggr5*`, and defaulted/inheriting-constructor cases exercise every aggregate exclusion: user-provided constructors, member initializers, access control, base classes, virtuals, and explicit/defaulted special members. Integration role is version-gated aggregate classification; study the `#if __cplusplus` branches because they encode standard-evolution behavior, not just diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.aggr/p4.cpp`
Purpose: tests array aggregate initialization in C++98, including dependent element types and GNU zero-length extension rejection. The incomplete-type member in `A` plus `A a[] = { 0 };` is a regression guard against hangs (`PR13971`). Integration is parser/Sema handling of array bound deduction and incomplete-type diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.aggr/p7.cpp`
Purpose: checks C++14 aggregate initialization with default member initializers and flattened array-of-aggregate initialization. `S` proves later members can depend on earlier initialized members; `X`, arrays `a` and `b`, and `operator==` show equivalent flattened and nested aggregate forms. This is a constexpr aggregate semantics test with no expected diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.general/p16-cxx20.cpp`
Purpose: covers C++20 parenthesized aggregate initialization and value-initialization changes from `P0960R3`, plus a `GH69890` zero-initialization check. Namespaces build cases around volatile sources, ambiguous conversions (`Ambig`), deleted copy constructors (`Immovable`/`C`), and inaccessible base conversions (`DD` to `D`). Integration role is C++20 overload-resolution and aggregate-init semantics; the many paired forms `A a1(va)`, `A a2 = va`, `A a3{va}`, `A a4 = {va}` make it easy to compare direct-, copy-, and list-initialization behavior.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/basic.cpp`
Purpose: simple list-initialization regression cases. It verifies that a reference cannot bind directly to an initializer list and that template instantiation still diagnoses narrowing from `int` to `float`. Integration is basic narrowing diagnostics plus template instantiation notes.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p3.cpp`
Purpose: comprehensive list-initialization/narrowing test suite across C++11/14/17. It covers aggregates, `std::initializer_list` constructors, reference binding, move-only elements in temporary arrays, direct-list initialization of enums in C++17, and multiple overload-selection paths. Integration role is Sema list-init and overload resolution; watch the `cxx1z_direct_enum_init` block and the move-only `rdar13395022` cases for edge semantics and diagnostic quality.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p7-0x-fixits.cpp`
Purpose: validates parseable fix-it hints for narrowing conversions under C++98 compatibility mode. The expected edits wrap source expressions in `static_cast<...>(...)`, including a template-instantiated case where the file notes an imperfect fix-it (`FIXME: This should be static_cast<T>`). Integration role is diagnostic UX rather than language acceptance.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p7-0x.cpp`
Purpose: main semantic test for C++11 narrowing rules. Helpers `Agg<T>`, `Convert<T>`, and `ConvertVar` drive every narrowing category: float-to-int, float shrinking, int-to-float, int shrinking, pointer-to-bool (`P1957R2`), template dependence, and SFINAE via `check_narrowed`. Integration is core list-init diagnostics, constant-expression evaluation, and template deduction behavior; several comments note diagnostic rough edges but the expected errors are authoritative.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p7-cxx11-nowarn.cpp`
Purpose: mirrors `p7-0x.cpp` but verifies behavior when narrowing is downgraded from error to warning via `-Wno-error`. It exercises the same categories with `expected-warning` instead of `expected-error`. Integration role is warning-group plumbing and compatibility mode, not changed language rules.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/basic.cpp`
Purpose: regression for temporary binding through a member function return path. `E<T>::Bar` returns `Foo(C())`, ensuring a temporary `C` binds to `const C&` without diagnostics. Integration is a small lifetime/reference-binding sanity test.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p1.cpp`
Purpose: basic positive reference-initialization examples for objects, functions, and arrays. It checks ordinary lvalue references, reference-to-function, and reference-to-array syntax. Integration role is a zero-diagnostic baseline.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p3.cpp`
Purpose: verifies that non-`extern` reference variables require initializers. `int& r1;` is rejected while `extern int& r2;` is allowed. This is a direct declaration-rule regression.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p4-ast.cpp`
Purpose: AST-shape test for binding a `noexcept` function or conversion result to a non-`noexcept` function reference. `FileCheck` expects `ImplicitCastExpr <NoOp>` and a user-defined conversion path from `X::operator ref()`. Integration is AST fidelity rather than plain diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p4.cpp`
Purpose: semantic test for function-reference compatibility involving `noexcept` and the conditional operator. Binding `void (&)() noexcept` from `r` or mixed conditional expressions is rejected, while non-`noexcept` references are accepted in `cond3`/`cond4`; the comment marks a standards-defect-style extension. Integration role is function type/reference compatibility.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-0x.cpp`
Purpose: large C++11 reference-initialization test focused on rvalue references. It covers xvalue/prvalue/array/function binding, user-defined conversions to reference-compatible types, direct binding without copies, overload resolution, bit-field corner cases, and several regressions (`pr10644`, `PR11003`, `rdar13278115`). Integration is central Sema coverage for post-C++11 reference rules; bit-fields and conversion-operator cases are the highest-risk study points.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx03-extra-copy.cpp`
Purpose: confirms C++03 still checks availability of a copy constructor when binding a reference to a temporary, even if no copy is emitted. `X2`, `X3`, `X4`, and `X5` show inaccessible copies, bad default arguments, and recursive default arguments; warnings are used because this is an extension path. Integration is version-specific compatibility and SFINAE behavior when those copy checks fail.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-cxx0x-no-extra-copy.cpp`
Purpose: the C++11 counterpart proving the extra C++03 copy check no longer applies. The same `X1`-`X5` patterns are accepted for binding, and overload set `g<X3>` becomes ambiguous because SFINAE no longer discards one path. Integration role: regression coverage for the language model shift from copy-permitted to direct binding.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-examples.cpp`
Purpose: AST dump companion for standard reference-initialization examples. `FileCheck` verifies derived-to-base `ImplicitCastExpr`, temporary materialization for returned/conversion-produced `B`, and integral-to-floating conversion for `const double&`. Integration is useful for studying how Clang lowers binding categories into AST nodes.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5-var.cpp`
Purpose: matrix test for variable reference binding to lvalues, rvalues, converted lvalues/rvalues, ambiguous conversions, and bit-fields. Helper types like `ConvertibleToBaseRef`, `ConvertibleToDerived`, and `Diamond` force specific reference-compatibility and ambiguity branches. Integration role is detailed diagnostic coverage for classic reference-binding rules.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.ref/p5.cpp`
Purpose: miscellaneous reference-init regressions. It checks binding const refs to bit-fields (`PR5909`), array-reference conversion operators (`PR6264`), overload preference for `B*` over unusable `B&` (`PR6066`), bit-field casts/reference formation, and failure to use an explicit converting constructor for reference binding. Integration is targeted bug-regression coverage.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.string/p1.cpp`
Purpose: positive tests for character and wide-character array initialization from string literals, with and without braces and with deduced bounds. `extern` redeclarations confirm the deduced array extent includes the null terminator. Integration role is baseline string-initialization semantics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.string/p2.cpp`
Purpose: verifies array bound checking for string-literal initialization. `char test1[1] = "f";` is rejected because the bound does not include room for the null terminator, while `""` fits. Integration is a simple diagnostic regression.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/p14-0x.cpp`
Purpose: tests member initialization failures caused by deleted/defaulted constructors and explicit/private converting constructors in C++11. `S` combines `NoDefault`, `Explicit`, `NoCopy`, `NoMove`, `Private`, and `Friend` to ensure diagnostics are attributed to the right subobject and constructor form. Integration role is member-initializer semantics plus deleted-function diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/p5.cpp`
Purpose: checks that default/value-initialization of reference types and classes containing reference members is ill-formed, with pre-C++11 versus C++11+ diagnostic style differences. `V` and `W` then verify Clang’s extension handling for in-class initializers and `__has_trivial_constructor` queries. Integration spans initialization semantics and builtin trait behavior.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/p6.cpp`
Purpose: validates default-initialization rules for `const` objects. `NoUserDefault` and `HasUserDefault` distinguish when class types can be default-initialized as `const`, and `s1::foo` / `s2<int>::foo` check static const object definitions. Integration is narrow but important for constructor-availability diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/p7.cpp`
Purpose: tests brace-initialization selecting private or explicit default constructors in non-aggregate contexts. `A` rejects `{}` because the defaulted constructor is private; `B` rejects copy-list-init because the default constructor is explicit, while direct-list-init and default-init are allowed. Integration is constructor selection around empty braced-init-lists.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/cwg2397.cpp`
Purpose: CWG2397 regression for `auto` with arrays and references to arrays. It proves correct deduction for `auto (*)[5]`, `auto (&)[5]`, and `auto (&&)[5]`, rejects `auto e[] = {0}`, and adds a C++14 constexpr case. Integration is declarator parsing plus placeholder-type deduction.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/p1-cxx0x.cpp`
Purpose: checks that fixed-bound arrays with `auto` element type cannot be initialized from an array expression. Both `auto a[5] = b;` and `auto *c[5] = b;` are rejected as incompatible initializers. Integration is a small placeholder-type/array declarator test.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/p1.cpp`
Purpose: foundational array declarator validity test. It rejects arrays of `void`, references, functions, abstract classes, negative size, missing bound without initializer, and incomplete element types; it also checks cv-qualification migration, template instantiation failures, and that negative-size diagnostics include the user-chosen declarator name. Integration is core declarator semantics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/p3.cpp`
Purpose: deep scope-sensitive test for omitted array bounds reusing a prior bound only within the same scope. Multiple namespaces and templates explore namespace scopes, block scopes, dependent declarations, redeclarations with incomplete arrays, and type mismatches. Integration role is name lookup plus type completion for array declarations; the template cases are the most instructive study material.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p10.cpp`
Purpose: shows that default arguments are attached to declarations, not virtual overrides. `A::f(int a = 7)` supplies the default when called through `A*`, but `pb->f()` fails because `B::f(int)` has no default argument in its own declaration. Integration is overload lookup and default-argument dispatch through static type.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p2.cpp`
Purpose: minimal positive test for ordinary default arguments. `point` is called with 2, 1, and 0 arguments. Integration is just a sanity baseline.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p3.cpp`
Purpose: rejects default arguments in places that are not function parameter declarations. It covers function pointer types, member declarations containing function-pointer types, casts, trailing-return declarations, and default arguments on parameter packs. Integration is parser/Sema enforcement of default-argument placement rules.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p4.cpp`
Purpose: tests accumulation, visibility, and redefinition of default arguments across repeated declarations, inner scopes, templates, and friend declarations. `f0` is the central sequence; `N1`, `PR18432`, and `pr12724` extend coverage to block scope and friendship. Integration is name lookup plus default-argument merging; the scoping behavior is more important here than the individual numbers.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p5.cpp`
Purpose: checks type correctness and lookup timing in default-argument expressions. `f0(int *ip = &global_f)` intentionally fails conversion, while `g(int x = f(a))` demonstrates that the expression is looked up at declaration time but evaluated at call time. Integration is default-argument semantic analysis.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p6.cpp`
Purpose: verifies that default arguments cannot be reintroduced or redefined in out-of-class member definitions, including templates (`DR217`, `DR205`). `C::f` redefines an existing default and `X0<T>::f` / `Inner::g` try to add one later. Integration is member-definition consistency checking.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p7.cpp`
Purpose: C++17 test that default arguments cannot odr-use local variables from an enclosing function, including structured bindings and unnamed union members. Unevaluated contexts like `sizeof(i4)` and `decltype(i4 + 4)()` remain allowed. Integration role is odr-use analysis inside default arguments.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p8.cpp`
Purpose: rejects use of `this` in default arguments. It covers direct use in a member declaration, type-mismatch via `int = this`, and even a comma expression referencing `this`. Integration is the default-argument restriction plus usual type checking.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct.default/p9.cpp`
Purpose: tests that default arguments cannot reference an earlier parameter except in unevaluated contexts. `sizeof(x)` and `decltype(x)()` are accepted, while `x`, `x + 0`, and `((void)x, 0)` are rejected as parameter references. Integration is precise distinction between odr-use and unevaluated use.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/dcl.fct.def.default/p1.cpp`
Purpose: explicitly defaulted special members must not have default arguments. `DefArg` covers constructors, move/copy constructors, assignment operators, and an invalid destructor parameter list. Integration is a focused defaulted-function rule test.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/dcl.fct.def.default/p2.cpp`
Purpose: validates exact parameter and return-type constraints for explicitly defaulted move/copy operations. Namespaces `move` and `copy` test forbidden `const`/`volatile` qualifiers on parameters, wrong assignment return types, const-qualified assignment operators, and when non-const copy signatures are valid or invalid due to subobject requirements. Integration role is signature matching for defaulted special members.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p13.cpp`
Purpose: parser/Sema test for parameter packs in function declarators. It distinguishes valid function parameter packs from illegal ellipses in variables, catches dependent type packs that do not actually contain unexpanded packs, and probes array/function declarator edge cases. Integration is parameter-pack grammar enforcement.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p14.cpp`
Purpose: tests the ambiguity of trailing ellipsis in dependent function types. `X0` uses `identity<T(Types...)>`, `identity<T(Types......)>`, and pack expansions to ensure Clang parses pack expansion versus varargs correctly and emits a helpful warning/note for the ambiguous `Types......` case. Integration is parser disambiguation for dependent declarator syntax.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p2-cxx0x.cpp`
Purpose: trailing-return-type syntax validation. It accepts ordinary `auto a() -> int` and nested function-pointer returns, but rejects qualifiers on the leading `auto`, parenthesized nesting of a trailing return, and a deduction-guide-like construct in `GH78694`. Integration is parser/Sema enforcement of trailing-return form.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p23.cpp`
Purpose: C++20 abbreviated function template specialization syntax test. It rejects extraneous `template<>` lists on specializations involving placeholder parameters, while allowing out-of-class definitions like `A<T>::g(auto)`. Integration is specialization parsing for abbreviated function templates.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p3.cpp`
Purpose: verifies that top-level `const` does not create a distinct function signature and that explicit template specializations cannot be redefined. `f(int)` versus `f(const int)` and duplicate `ft<int>` definitions are both rejected. Integration is canonical function type comparison.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p6-0x.cpp`
Purpose: C++11/C++17 ref-qualifier test suite. It rejects ref-qualified non-member/static functions and ref-qualified function types used through pointers/references, while validating member ref-qualified overloads and member-function pointers; the final `static_assert`s track whether `noexcept` is part of the type pre/post C++17. Integration spans parser, type system, and standard-version-specific function type equality.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p6-cxx23.cpp`
Purpose: C++23 test for explicit object parameter restrictions in requires expressions and template parameter lists. `requires (this int)` is rejected, and `template<this auto>` is not a valid template parameter form. Integration is early support validation around explicit object parameter syntax.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p6.cpp`
Purpose: classic rule that cv-qualified function types are only meaningful for non-static member functions. It rejects cv-qualified non-member and static member functions, and rejects pointers/references to such function types via template instantiation. Integration role is core function-type well-formedness.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p8-0x.cpp`
Purpose: ensures trailing return types cannot name array or function return types except through pointers. `auto f() -> int[32]` and similar function returns are rejected, but `auto i() -> auto(*)() -> int;` is accepted. Integration is function return-type legality.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p8.cpp`
Purpose: rejects definitions of new types directly inside out-of-line constructor/member parameter or result types. `A::A(enum { e1 })`, `A::f(enum { e2 })`, and `enum { e3 } A::g()` all diagnose forbidden type definitions plus mismatched out-of-line definitions. Integration is declarator/type-definition placement rules.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p9-0x.cpp`
Purpose: trailing-return-type edge case for an unnamed enum definition. `auto j() -> enum { e3 };` is rejected because the unnamed enumeration must be a definition, exposing recovery quality in this syntax corner. Integration is parser/Sema error handling.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.meaning.general/p3.cpp`
Purpose: checks where explicit specializations may be declared when templates are introduced via `using namespace`, `using`, or inline namespaces. Functions found only by `using namespace` are not valid specialization targets (`f0`, `f2`, `f4` errors), while variables/classes and inline-namespace cases behave differently. Integration is name lookup for template specialization declarations.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.mptr/p2.cpp`
Purpose: dependent pointer-to-member declarator parsing. `A0<T>` and nested templates exercise when `template` is required, when dependent nested names are invalid, and typo-correction for a dependent template name (`typo` to `Typo`). Integration is parser/name-lookup handling of member-pointer declarators in dependent contexts.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.mptr/p3.cpp`
Purpose: verifies invalid pointer-to-member formation and use. It rejects member pointers to static data (`&A::s` into `int A::*`), to reference members (`&A::i`), and to `void` (`void A::*p`), including the templated `ft`. Integration is member-pointer type rules and diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.ref/p5.cpp`
Purpose: catches forbidden references-to-references, pointers-to-references, and arrays-of-references in many formatting forms and template instantiations. It also demonstrates where typedef/reference collapsing hides the surface syntax versus where the actual declaration is still ill-formed. Integration is declarator normalization and diagnostic location quality.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.ref/p6-0x.cpp`
Purpose: C++11 reference-collapsing rules via typedefs `LRI` and `RRI`. `CHECK_EQUAL_TYPES` plus warnings on ineffective `const` qualifiers document how `&`/`&&` combinations collapse. Integration is a compact reference-collapsing regression.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/p1-0x.cpp`
Purpose: tests that a declarative nested-name-specifier cannot start with `decltype(...)`, then shifts to inline-namespace qualification rules for definitions and specializations. The `inline_namespaces` namespace is rich: it contrasts unqualified lookup versus qualified-id lookup into inline namespaces, explicit specializations/instantiations, and odd linkage effects with inline anonymous namespaces. Integration spans declarator lookup, inline namespace sets, and qualified redeclarations.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/p1.cpp`
Purpose: rejects qualified names on non-friend class members and flags extra qualification in namespace-member declarations/definitions. `PR8019` targets nested class/template declarations inside a class; `NS` covers namespace-scope redeclarations and definitions under DR482 rules. Integration role is declarative naming and qualification diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.name/p1.cpp`
Purpose: clarifies that elaborated type specifiers and conversion-function names inside expressions are not declarations. The `pr6200::f` body uses `new struct s`, `new enum E`, and pointers to conversion operators without diagnostics. Integration is parser disambiguation between declarations and expressions.

## `sources/llvm-project/clang/test/CXX/dcl.decl/p4-0x.cpp`
Purpose: attribute-placement test in complex declarators under C++11. It places unknown attributes on function pointers, pointer-to-pointer, lvalue/rvalue references to functions, and a pointer declarator containing an expression argument. Integration is parser attachment of attributes and warning emission without semantic breakage.

## `sources/llvm-project/clang/test/CXX/dcl/dcl.decl/p3.cpp`
Purpose: C++20 trailing `requires` clause placement and applicability test. It rejects `requires` on non-template functions, on non-function declarators, or inside parentheses in the wrong position, while accepting template cases and checking deduction-guide syntax. Integration is parser/Sema enforcement for requires-clause grammar.

## `sources/llvm-project/clang/test/CXX/dcl/dcl.fct/p17.cpp`
Purpose: extensive abbreviated function template and constrained placeholder test. The `unconstrained` namespace covers deduction, placeholder references, packs, function-pointer parameters, out-of-line definitions, and explicit specializations; `constrained` adds concept-based filtering and diagnostics for `C auto` / `C2<char> auto` in functions, lambdas, and constructors. Integration is a major C++20 placeholder-parameter regression suite; the out-of-line `S<T>::f2` mismatch and constraint-failure notes are key study points.

## `sources/llvm-project/clang/test/CXX/dcl/dcl.init/aggr.cpp`
Purpose: C++2c aggregate-initialization examples spanning designated initializers, base subobjects, default member initializers, arrays, nested arrays, unions, narrowing, excess elements, and recursive default-member-initializer pitfalls. Each `exN` namespace targets a distinct rule, often with `static_assert`s to pin resulting values. Integration is broad aggregate semantics coverage; the union cases and self-referential default member initializers in `ex8` are the most failure-prone corners.

## `sources/llvm-project/clang/test/CXX/dcl/dcl.spec/dcl.type/dcl.spec.auto/p6.cpp`
Purpose: tests constrained placeholder `auto` and `decltype(auto)` with concepts in variable and function return contexts. `Large`, `LargerThan`, and namespace `X` drive success/failure of deduced constrained types; later namespaces cover reference preservation for constrained `decltype(auto)` and explicit instantiation behavior for concept-constrained `auto` functions. Integration is concept satisfaction on deduced placeholder types and related diagnostics.

## `sources/llvm-project/clang/test/CXX/drs/cwg0xx.cpp`
Purpose: omnibus regression file for many early CWG defect resolutions across standards. Each `namespace cwgN` isolates a rule area such as default arguments, access control, linkage, templates, exception specifications, conversions, aggregate/reference semantics, and ambiguity; the `RUN` matrix uses multiple `-verify` prefixes to encode standard-specific outcomes. Integration role is broad conformance coverage rather than a single subsystem, and the in-file `FIXME` comments explicitly mark known divergence from ideal behavior.

## `sources/llvm-project/clang/test/CXX/drs/cwg10xx.cpp`
Purpose: omnibus regression file for CWG issues in the 1000-range. The visible cases cover template-template ambiguity (`cwg1004`), alias-declaration attributes (`cwg1042`), const return type deduction in lambdas (`cwg1048`), a volatile-value FIXME (`cwg1054`), and aggregate/list-init effects from `initializer_list` (`cwg1070`). Integration is multi-standard conformance; `expected` prefixes split behavior by language version.

## `sources/llvm-project/clang/test/CXX/drs/cwg118.cpp`
Purpose: codegen regression for virtual versus non-virtual member function calls. `FileCheck` on emitted LLVM verifies that `sp->f()` and pointer-to-member calls dispatch virtually, while qualified calls `sp->S::f()` and `(sp->S::f)()` become direct calls. Integration is ABI/codegen correctness, not just Sema.

## `sources/llvm-project/clang/test/CXX/drs/cwg11xx.cpp`
Purpose: omnibus file for several 1100-range CWG issues. The visible tests cover `decltype` on incomplete types (`cwg1110`), template-id/member lookup ambiguities and conversion-function naming (`cwg1111`), and linkage behavior for anonymous namespaces and `extern "C"` (`cwg1113`). Integration is mixed parser/name-lookup/linkage conformance.

## `sources/llvm-project/clang/test/CXX/drs/cwg124.cpp`
Purpose: codegen test for full-expression boundaries during array construction when constructor default arguments materialize temporaries. `A`, `B`, and `full_expr_fence()` are used so `FileCheck` can ensure each `A()` temporary is constructed and destroyed around each `B` element, with fences before and after the whole array lifetime. Integration is lifetime/codegen ordering.

## `sources/llvm-project/clang/test/CXX/drs/cwg12xx.cpp`
Purpose: omnibus regression for several 1200-range CWG issues. The visible cases cover subscript expression value categories (`cwg1213`), `auto(s)->member` parsing and function-return restrictions (`cwg1223`), substitution failure through trailing return types (`cwg1227`), incomplete covariant return types (`cwg1250`), grouped declarations with trailing or deduced returns (`cwg1265`), and bit-field binding in converted constant expressions (`cwg1295`). Integration spans parser, Sema, constant evaluation, and value-category rules across standards.
