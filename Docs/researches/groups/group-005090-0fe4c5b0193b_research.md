## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.declarative/p4.cpp`
- Purpose: `-verify` regression for declarative-scope collisions between tags, structured bindings, variable templates, and alias templates in C++20.
- Key symbols: `TagVs::binding_a/b`, `vartemplate_a/b`, `aliastemplate_a/b`; each pair flips declaration order to ensure redefinition is diagnosed both ways.
- Dependencies / role / risks: Depends only on `%clang_cc1 -std=c++2a`; exercises Sema name lookup / redeclaration rules. Study note: structured bindings are intentionally treated as ordinary declarations for same-scope conflict checks.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.hiding/p2.cpp`
- Purpose: tests scope hiding and ambiguity between tags, typedef names, functions, and nested local declarations across C++98/11/default.
- Key symbols: global `X` ambiguity via `using namespace N` plus anonymous-struct typedef; `PR17731::{f,g}` stress function-vs-struct name reuse; `A::B` checks member type vs data member coexistence.
- Dependencies / role / risks: Pure Sema/name-lookup regression with `-verify`. Risk area is parser lookup context switching between type and non-type names inside blocks and class members.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.local/p2.cpp`
- Purpose: validates local-scope redeclaration rules for parameters, exception handlers, and block locals.
- Key symbols: `func1`..`func11`; notable cases are function-try-block handlers (`func2`-`func6`) and tentative FIXME cases (`func9`, `func10`) where Clang behavior is questioned.
- Dependencies / role / risks: Uses exceptions flags and `-verify`; this is a scope-lifetime/accessibility regression test. Study note: `catch` parameters and function parameters share redeclaration constraints, but ordinary nested blocks can shadow.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.local/p4-0x.cpp`
- Purpose: checks C++11 scope introduced by condition/init declarations in `if`, `while`, `for`, `switch`, and range-for.
- Key symbols: repeated locals `b`, `c`, `n`, `a` in statement bodies; both braced and unbraced bodies are covered, including nested compound statements.
- Dependencies / role / risks: `-std=c++11 -verify`; important for statement-scope modeling in Sema. Risk is incorrect shadowing vs redeclaration treatment when a control-statement declaration should remain visible through both branches/body.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.namespace/p2.cpp`
- Purpose: module-visibility regression spanning global module fragment, exported/non-exported names, private module fragment, and imported module use.
- Key symbols/config: `split-file` creates `foo.h`, `interface.cppm`, `implA.cppm`, `implB.cppm`; names under test are `in_header`, `global_module_fragment`, `exported`, `not_exported`, `internal`, `not_exported_private`, `internal_private`.
- Dependencies / role / risks: Depends on Clang modules/C++20 module interface emission and `-fmodule-file`; integration role is module name-visibility Sema. Study note: file also captures current known bug with `not_exported_private` visibility in `implB` via FIXME.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.pdecl/p3.cpp`
- Purpose: covers point-of-declaration rules for classes, enums, and alias declarations.
- Key symbols: `Class::C : C` ambiguity after `using namespace NS`; `enum E` using `E*` in enumerator initializer; `Alias::using C = C` self-reference resolving to imported `NS::C`.
- Dependencies / role / risks: Multi-standard `-verify` Sema regression. Risk area is lookup at declaration point, especially alias declarations using proposed N1044 resolution.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.pdecl/p7.cpp`
- Purpose: tests which injected tag names become visible from declarations involving elaborated types, member functions, nested classes, and friend tags.
- Key symbols: global `A/B/C`, `X::{D,E,F,G}`, block-local `X::{H,I,J,K}`, and `using Test_*` aliases that should succeed or fail based on visibility.
- Dependencies / role / risks: Pure lookup test under `-verify`. Study note: parameter/return elaborated-type declarations can introduce tags into surrounding scope, but member declarations like `X::D` do not make `D` a standalone member type name.

## `sources/llvm-project/clang/test/CXX/basic/basic.scope/basic.scope.pdecl/p9.cpp`
- Purpose: checks point-of-declaration/self-reference for template parameters’ default arguments.
- Key symbols: `X0` defaulting type parameter to typedef `T`, `X1` defaulting NTTP to `N`, `X2` defaulting template-template parameter to `X0`.
- Dependencies / role / risks: `expected-no-diagnostics` Sema regression. Integration role is template default-argument lookup correctness.

## `sources/llvm-project/clang/test/CXX/basic/basic.start/basic.start.init/p2.cpp`
- Purpose: verifies constant initialization acceptance for structs/unions containing volatile union members.
- Key symbols/config: `__require_constant_initialization__`, `foo_t`, `foo_u`, globals `x` and `y` initialized with `{0}`.
- Dependencies / role / risks: `-pedantic-errors` across C++11/14; targets constant-evaluation and initialization rules. Useful for ABI-adjacent static initialization guarantees.

## `sources/llvm-project/clang/test/CXX/basic/basic.start/basic.start.init/p3.cpp`
- Purpose: enforces language restrictions on `main`: disallowing `inline`, `static`, `constexpr`, deletion, and recursive/reference uses.
- Key symbols/config: macro-driven modes `INLINE`, `STATIC`, `CONSTEXPR`, `DELETED`; also checks taking `&main` and calling `main` as Clang extensions.
- Dependencies / role / risks: Multiple run lines across language modes. Integration role is diagnostics policy around special treatment of program entry.

## `sources/llvm-project/clang/test/CXX/basic/basic.start/basic.start.main/p2.cpp`
- Purpose: exhaustive signature validation for `main` under many macro-selected cases, including typedef-based spelling and templates.
- Key symbols/config: `TEST1`..`TEST14`, plus fix-it flow for `TEST9`; accepted signatures include `int main()`, `int main(int, char**)`, envp variants, and const-qualified argv spellings.
- Dependencies / role / risks: Heavy `-verify` matrix and one `-fixit` round-trip. Study note: this file primarily locks down accepted forms and rejects static/inline/template/constexpr/non-`int` variants.

## `sources/llvm-project/clang/test/CXX/basic/basic.start/basic.start.main/p3.cpp`
- Purpose: tests non-function uses of the reserved identifier `main`, linkage rules, and Clang extension diagnostics for expression references.
- Key symbols/config: `TEST1`..`TEST15`; covers global variables named `main`, local variables/parameters, `extern "C"` declarations, freestanding exception (`TEST10`), and address-taking in `TEST15`.
- Dependencies / role / risks: Includes `-ffreestanding`, `-pedantic`, and target-specific LLVM emission. Risk area is special-case handling that depends on scope and C vs C++ linkage.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/basic.stc.dynamic.allocation/p1.cpp`
- Purpose: validates well-formedness constraints for `operator new` declarations.
- Key symbols: namespace-scope/global/class-scope `operator new` variants in `A`..`I`; errors cover namespace placement, static storage, return type, missing `size_t`, default args, and invalid templates.
- Dependencies / role / risks: Includes `<stddef.h>` for `size_t`; this is parser/Sema validation for allocation-function declarations. Important for ABI/runtime hooks because malformed global allocation signatures must be rejected early.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/basic.stc.dynamic.deallocation/p1.cpp`
- Purpose: equivalent declaration-form test for `operator delete`.
- Key symbols: `A::operator delete`, invalid namespace declaration in `NS`, and illegal static global overloads.
- Dependencies / role / risks: Pure diagnostic coverage. Reinforces the same runtime-hook declaration rules as allocation, but for deallocation.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/basic.stc.dynamic.deallocation/p2.cpp`
- Purpose: checks “usual deallocation function” selection with templated deleted `operator delete`.
- Key symbols: variadic template `A<Ts...>` with deleted `operator delete(void*, Ts...)`; `a1`..`a5` distinguish when specializations are still “usual” and therefore make `new` ill-formed.
- Dependencies / role / risks: C++17 (`-std=c++1z`) plus aligned deallocation type `std::align_val_t`. Study note: this is subtle overload-classification logic, not just overload resolution.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-nodef.cpp`
- Purpose: smoke test that basic `new[]` use parses and type-checks without explicit operator-new definitions.
- Key symbols: `use_new`, global variable `std` intentionally shadowing namespace spelling.
- Dependencies / role / risks: `expected-no-diagnostics`; minimal regression ensuring built-in allocation semantics remain available.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-noexceptions.cpp`
- Purpose: declaration-only conformance check for global allocation/deallocation signatures when exceptions support is not being stressed.
- Key symbols: local `namespace std` with `bad_alloc`/`size_t`, global `operator new/new[]/delete/delete[]`, and polymorphic `foo`.
- Dependencies / role / risks: Multi-standard `expected-no-diagnostics`. Integration role is front-end acceptance of the canonical declarations.

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2.cpp`
- Purpose: verifies redeclaration compatibility for global `operator new/delete`, especially pre-C++11 dynamic exception specifications.
- Key symbols: first declarations with `throw(std::bad_alloc)` / `throw()`, later redeclarations lacking specs, and calls in `use_new` / `use_delete`.
- Dependencies / role / risks: Uses `%std_cxx98-` and exception flags. Study note: behavior intentionally differs before vs after C++11, so diagnostics are conditional.

## `sources/llvm-project/clang/test/CXX/basic/basic.types/p10.cpp`
- Purpose: large literal-type conformance suite spanning `constexpr` functions/variables, destructors, constructors, virtual bases, arrays, and inherited constructors.
- Key symbols: many archetypes (`UserProvDtor`, `NonTrivDtor`, `CopyCtorOnly`, `HasVBase`, `MemberType`, `ArrGood/Bad`, `inherited_ctor::*`).
- Dependencies / role / risks: Multi-standard with `CXX1Y` gate; core Sema/constant-evaluation regression. Risk is high because literal-type rules changed across standards and involve several interacting properties.

## `sources/llvm-project/clang/test/CXX/class.access/class.access.base/p1.cpp`
- Purpose: checks how public/protected/private inheritance transforms accessibility of inherited members.
- Key symbols: namespaces `test0`, `test1`, `test2`; each has `Base` and `Test`, with member and external accesses through direct and qualified lookup. `PR12788` adds anonymous-struct member access through inheritance.
- Dependencies / role / risks: Pure access-control Sema test with detailed note expectations. Good study file for mapping standard prose to concrete diagnostics.

## `sources/llvm-project/clang/test/CXX/class.access/class.access.base/p5.cpp`
- Purpose: focuses on access to inherited static members and the interaction with base accessibility.
- Key symbols: `test0` simple visibility through `A/B/C`; `test1` private static member and private inheritance; `test2`/`test3` protected static member access through different derived-object types; `test4` non-crash regression.
- Dependencies / role / risks: Diagnostic quality is important here because errors can stem from both member access and inaccessible base conversions.

## `sources/llvm-project/clang/test/CXX/class.access/class.access.dcl/p1.cpp`
- Purpose: regression for old-style access declarations (`A::x;`) versus modern `using`, across C++98 and C++11 behavior.
- Key symbols: namespaces `test0`..`test4`; cases cover non-class qualifiers, base-class members/tags/enumerators, dependent bases, and invalid references into unrelated/self classes.
- Dependencies / role / risks: Multi-standard diagnostics with deprecation vs outright error split. Integration role is legacy parser/Sema compatibility.

## `sources/llvm-project/clang/test/CXX/class.access/class.access.nest/p1.cpp`
- Purpose: tests nested-class access rights in both directions.
- Key symbols: `test0::A::{B,C}` uses outer private nested type inside inner definition; `test1::E::I` can access `E::x`, but outer `E::g` cannot access private `I::y`.
- Dependencies / role / risks: Narrow but important access-scope regression for nested classes.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p1.cpp`
- Purpose: broad friend-declaration conformance suite covering friend classes/functions, namespaces, member friends, protected inheritance, template members, access to private typedefs, and many PR regressions.
- Key symbols: global `S/g/X`; namespaces `N`, `test0`..`test14`; notable stress points are `MemberFriend::test`, `ilist_walker`, `test8` private typedef/default-arg access, and friend member templates in `test7`.
- Dependencies / role / risks: Heavy `-verify` matrix across language modes. Integration role is central friend-access Sema coverage; risk is very high because friendship interacts with lookup, access control, namespaces, inheritance, and templates.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p11.cpp`
- Purpose: validates restrictions on defining friend functions inside local classes and how diagnostics suggest enclosing-scope matches.
- Key symbols: `test0` allows mere friend declaration; `test1`/`test2` reject definitions in local classes with many name-lookup variants (`foo`, `bar`, nested `Inner`).
- Dependencies / role / risks: Local-class friend handling is parser/Sema-sensitive; file also checks diagnostic wording quality.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p2-cxx03.cpp`
- Purpose: standard-version regression for befriending a dependent type `friend T;`.
- Key symbols: template `X0<T>` instantiated with class, pointer, `int`, and enum.
- Dependencies / role / risks: C++03 warns as extension; C++11+ accepts. Small file but important for language-version gating.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p3-cxx0x.cpp`
- Purpose: C++11 friend-declaration feature test for dependent friend types, invalid qualifiers on friends, and friend declarations referencing dependent nested classes.
- Key symbols: `X0`, `X1`, template `A/B`, anonymous struct with many malformed `friend` declarations, and warning-only unsupported cases for dependent nested name specifiers.
- Dependencies / role / risks: Mixes hard errors, instantiation-time failures, and implementation-limit warnings. Study note: several lines intentionally probe unsupported-but-parsed extensions.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p6.cpp`
- Purpose: rejects illegal qualified friend function definitions and friend specializations defined inline.
- Key symbols: `Y` with `friend void ::f1()` / `X::f2()`, template `Z<T>` with `T::f()`, local-class case, and template `A<T>` with `f3`/`N::f4`.
- Dependencies / role / risks: Pure parser/Sema rule enforcement around friend function definition syntax.

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p9-cxx0x.cpp`
- Purpose: ensures the entity named in a friend declaration must itself be accessible from the containing class scope.
- Key symbols: `test0`..`test7` progress from simple private member friend failures to dependent and dependently-scoped successes/failures.
- Dependencies / role / risks: C++11 template-heavy access regression. Key risk is deferring diagnostics correctly until instantiation when dependence is involved.

## `sources/llvm-project/clang/test/CXX/class.access/class.protected/p1-cxx11.cpp`
- Purpose: simple no-diagnostic regression showing protected special members in base `A` remain usable when constructing/copying/assigning derived `B`.
- Key symbols: `A` protected ctor/copy/dtor/assignment; `B : public A`; `test()` performs all operations.
- Dependencies / role / risks: Small C++11 access-control sanity check.

## `sources/llvm-project/clang/test/CXX/class.access/class.protected/p1.cpp`
- Purpose: comprehensive protected-access suite for data members, static members, member functions, pointer-to-member formation, friend interaction, protected constructors/destructors, and template cases.
- Key symbols: namespaces `test0`..`test16`; recurring classes `A/B/C/D` encode different inheritance paths; later sections cover pointer-to-member (`test7`,`test8`) and protected special members (`test15`).
- Dependencies / role / risks: Core Sema access-control regression with dense note expectations. Study note: many failures are about object type of access, not just whether the current context derives from the base.

## `sources/llvm-project/clang/test/CXX/class.access/p4.cpp`
- Purpose: general access-control rule test showing access applies uniformly to expressions, declarations, overload resolution, implicit special-member use, conversions, temporaries, and templates.
- Key symbols: namespaces `test0`..`test23`; notable areas are operator overload selection (`test1`), implicit ctor/dtor access (`test2`,`test3`), deleted special members (`test5`,`test6`), and protected/private inheritance effects.
- Dependencies / role / risks: Multi-target, multi-standard verification including MSVC differences. This is a broad integration file for access control across many semantic subsystems.

## `sources/llvm-project/clang/test/CXX/class.access/p6.cpp`
- Purpose: checks that base-specifiers, out-of-class member definitions, conversion declarations, exception specs, and static-member initialization are evaluated in the class’s access context.
- Key symbols: `test0::A::type`, conversion constructors/operators in `test1`, friend-enabled template access in `test2`/`test4`, and private enum use in `test5`.
- Dependencies / role / risks: Focused on delayed access checks during parsing/definition completion.

## `sources/llvm-project/clang/test/CXX/class.derived/class.abstract/p16.cpp`
- Purpose: validates override legality when deleted/non-deleted virtual functions interact, including implicitly deleted special members overriding virtuals.
- Key symbols: `A/B/C` for explicit deleted overrides; `D` with virtual assignment/destructor and derived `E/F/G/H` where inaccessible base members implicitly delete overriding special members.
- Dependencies / role / risks: C++11-only virtual override regression. Important because deletion state must participate in override checks.

## `sources/llvm-project/clang/test/CXX/class.derived/class.abstract/p2.cpp`
- Purpose: checks that abstract classes cannot be materialized in braced temporary / implicit conversion contexts, while base-subobject construction remains allowed.
- Key symbols: abstract `A`, forwarding function `f(A&&)`, attempts `f({})`, `f({0})`, `f(0)`, and concrete `B : A`.
- Dependencies / role / risks: C++17 syntax path; integration role is abstract-class object-creation diagnostics.

## `sources/llvm-project/clang/test/CXX/class.derived/class.abstract/p3.cpp`
- Purpose: extensive abstract-class use restrictions for parameter types, return types, explicit conversions, arrays, templates, initializer lists, and hidden abstractness in aliases/templates.
- Key symbols: abstract `A`, template `SecretlyAbstract<T>`, aliases `B/C/D`, functions `f/g/h/i`, derived `E`, and `std::initializer_list<A>`.
- Dependencies / role / risks: Multi-standard with different expected diagnostics. Study note: file intentionally documents a non-instantiation choice for some abstractness checks.

## `sources/llvm-project/clang/test/CXX/class.derived/class.abstract/p4.cpp`
- Purpose: tests abstractness in multiple/virtual inheritance where a virtual function may be pure along one path and implemented along another.
- Key symbols: namespaces `PR6631`, `PartlyPure`, `NonPureAlongOnePath`, `NonPureAlongOnePath2`; each builds different diamond patterns over pure `A::f`.
- Dependencies / role / risks: Virtual final-overrider analysis regression.

## `sources/llvm-project/clang/test/CXX/class.derived/class.abstract/p5.cpp`
- Purpose: simple hierarchy check that re-purifying an override makes further derived classes abstract unless they implement it.
- Key symbols: `A` pure `f`, `B` concrete, `C` pure again, `D : C`, and `new` expressions as instantiation points.
- Dependencies / role / risks: Minimal final abstractness regression.

## `sources/llvm-project/clang/test/CXX/class.derived/class.derived.general/p2.cpp`
- Purpose: verifies that a class cannot derive from the current instantiation or an incomplete member of the current instantiation.
- Key symbols: template `CurrentInstantiation::A0` and nested `B*`/`C*` classes, plus `MemberOfCurrentInstantiation::A0/A1`.
- Dependencies / role / risks: Template-instantiation and completeness checking regression. Study note: out-of-class definitions for previously-declared nested types are the valid contrast cases.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/gh22413.cpp`
- Purpose: regression for ambiguous member lookup when different base classes contribute same-name functions with different types/signatures.
- Key symbols: `A::operator()(int)`, `B::operator()()`, `A::f(int)`, `B::f()`, combined in `C : A, B`.
- Dependencies / role / risks: Focused lookup ambiguity test inspired by GitHub issue `gh22413`.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p10.cpp`
- Purpose: warning-focused shadowing test for inherited data members through direct, indirect, virtual, union, and ambiguous multiple inheritance.
- Key symbols: `E`, `H`, `J`, `M`, `E1`; warnings use `-Wshadow-all`.
- Dependencies / role / risks: Mostly warning behavior, not errors. Integration role is semantic shadow-detection over complex inheritance graphs.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p11.cpp`
- Purpose: tests `using`-brought overload sets across ambiguous repeated bases and member-pointer formation through duplicated base subobjects.
- Key symbols: `B1/B2/I1/I2/D`, plus `GH80435::{A,B,C,D}` where `decltype(Container().data)` fails due to ambiguous member lookup.
- Dependencies / role / risks: Combines lookup ambiguity with template substitution failures.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p6.cpp`
- Purpose: checks ambiguous inherited member/function lookup in diamond-like layouts and shadow warnings under `-Wshadow-field`.
- Key symbols: `V/W/B/C/D` with duplicated `W` subobjects; `D::glorp` triggers ambiguous `y` and `g`; `PR6462` is a non-error virtual-base regression.
- Dependencies / role / risks: Useful for studying difference between virtual and non-virtual base merging.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p7.cpp`
- Purpose: shadow-warning regression for a field shadowing two inherited members of different types through virtual inheritance.
- Key symbols: `A::n`, `B::n`, `E::n`, final access `char &k = f.n`.
- Dependencies / role / risks: Very small but precisely targets ambiguity-plus-shadow-diagnostic behavior.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p8.cpp`
- Purpose: validates qualified lookup through duplicated base subobjects, including dependent-base syntax in templates.
- Key symbols: `PR5820::Derived` with explicit `D1::Foo/Member`; template `DerivedT<T>` and `Test` show when explicit qualification is enough and when unqualified `this->Foo()` remains ambiguous.
- Dependencies / role / risks: Mixes ordinary and template member lookup; important for dependent qualified-id parsing.

## `sources/llvm-project/clang/test/CXX/class.derived/class.member.lookup/p9.cpp`
- Purpose: checks ambiguity after `using` declarations bring the same virtual-base member into two sibling bases.
- Key symbols: `ClsB`, `ClsF`, `ClsE`, inherited `ClsA::{f,g}`.
- Dependencies / role / risks: Distinguishes static `f` from non-static `g` in ambiguity reporting.

## `sources/llvm-project/clang/test/CXX/class.derived/class.virtual/p12.cpp`
- Purpose: AST-print regression ensuring qualified calls to virtuals preserve explicit qualifier spelling.
- Key symbols: `test12_A::bar` calling `test12_A::foo()`, and `foo(test24_B*)` calling `xp->test24_B::wibble()`.
- Dependencies / role / risks: Output checked via `FileCheck`; integration role is AST pretty-printer fidelity, relevant to tooling/codegen readability.

## `sources/llvm-project/clang/test/CXX/class.derived/class.virtual/p2.cpp`
- Purpose: validates “one final overrider” rules in multiple inheritance and contrasts with legal multiple-subobject cases.
- Key symbols: `A`, `Aprime`, `B`, `C`, `D`, `B2`, `E`, `F`, `G`, `H`, plus namespace `MultipleSubobjects`.
- Dependencies / role / risks: Important virtual dispatch/Sema regression; incorrect final-overrider computation would be ABI-visible.

## `sources/llvm-project/clang/test/CXX/class.derived/class.virtual/p3-0x.cpp`
- Purpose: broad `override`/`final` conformance suite, including templates, hidden overloads, dependent bases, and diagnostics quality.
- Key symbols: namespaces `Test1`..`Test4`, `PR13499`, `MemberOfUnknownSpecialization`, `DiagnosticsQOI`.
- Dependencies / role / risks: C++11-only virtual-specifier regression. High-value for parser and Sema because it mixes declaration syntax, dependent lookup, and override set computation.

## `sources/llvm-project/clang/test/CXX/class.derived/class.virtual/p6.cpp`
- Purpose: rejects requires-clauses on virtual functions, including inherited and template-instantiated cases.
- Key symbols: templates `A`, `B`, `C`, concrete `D`; all `f`/`f1`/`f2` cases are invalid.
- Dependencies / role / risks: C++20 concepts + virtuals interaction test. Small but guards a new-language-feature corner.

## `sources/llvm-project/clang/test/CXX/class.derived/p1.cpp`
- Purpose: checks grammar and semantic rules for base-specifiers, especially `decltype` bases and redundant `typename`.
- Key symbols: `Derived` via `decltype(Base())`, invalid `Derived2` from non-class `decltype(func())`, template `Derived3`, invalid scoped `decltype` forms, and `Derived6`.
- Dependencies / role / risks: Parser + semantic validation for C++11 base-clause extensions.

## `sources/llvm-project/clang/test/CXX/class.derived/p2.cpp`
- Purpose: confirms non-type names are ignored when looking up base class names.
- Key symbols: `PR5840::Base` type alongside `int Base`, and namespace/type shadowing in `issue_16855`.
- Dependencies / role / risks: `expected-no-diagnostics`; concise lookup regression.

## `sources/llvm-project/clang/test/CXX/class/class.base/class.base.init/p5-0x.cpp`
- Purpose: constructor-initializer validation for unions: only one variant member may be initialized.
- Key symbols: unions `E` and `F`, with multiple mem-initializers `a/b/c`.
- Dependencies / role / risks: C++11 initializer-list Sema rule; relevant to object layout correctness.

## `sources/llvm-project/clang/test/CXX/class/class.bit/p1.cpp`
- Purpose: tests C++20 bit-field declaration grammar with attributes and default member initializers.
- Key symbols: struct `A` exercises attribute placement (`[[]]`), anonymous bit-fields, zero-width fields, and invalid default initializers on anonymous fields.
- Dependencies / role / risks: Parser-heavy test for recently evolved syntax. Good study note for attribute attachment points.

## `sources/llvm-project/clang/test/CXX/class/class.bit/p2.cpp`
- Purpose: validates anonymous bit-field restrictions and aggregate initialization behavior.
- Key symbols: `A` with private zero-width bit-field and initializer-list checks; `B` rejects qualified anonymous bit-field type.
- Dependencies / role / risks: Also ensures copy/move/assignment of such types stay valid when declaration itself is valid.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.default/p1.cpp`
- Purpose: massive constraint test for defaulted comparison operators: parameter shapes, member vs friend forms, templates, return type context, lookup context, and deleted generation.
- Key symbols: `A`, `B`, `D`, `Dependent`, `LookupContext::{N,M}`, `evil1`, `P1946`, `p2085`, `GH61417`, `GH96043`, `evil2`.
- Dependencies / role / risks: C++20 defaulted-comparison Sema core. High-risk area because it combines rewrite rules, friend injection, ADL/lookup, templates, deletedness, and standard-evolution behavior.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.default/p2.cpp`
- Purpose: tests implicit deletion of defaulted comparisons for reference members, unions, union-like classes, and first-declaration rules.
- Key symbols: `A1/A2/A3`, `B1/B2`, `C1/C2`, `D1/D2`, `E1/E2`, `F`.
- Dependencies / role / risks: Diagnostic-heavy C++20 regression. Study note: file separates primary operator deletion from secondary operators defaulted against user-declared primaries.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.default/p3.cpp`
- Purpose: checks implicit `constexpr`/`noexcept` properties of defaulted comparison operators and how prior declarations or non-constexpr subcomparisons suppress them.
- Key symbols: `A`, `ReversedA`, `B`, `C`, `D`, `E/E2`, `F`, `G`, `PR44721::S`.
- Dependencies / role / risks: Multi-mode C++20 vs C++23 expectations. Integration role is semantic property propagation for synthesized/defaulted comparisons.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.default/p4.cpp`
- Purpose: further defaulted-comparison coverage: operator injection/findability, virtual `operator==` correspondence, access/deprecation propagation, ambiguity, and deleted-after-first-declaration cases.
- Key symbols: `N::A`, `B1/C1`, `B2/C2`, `D/E`, `F`, `G`, `H/I`, `J`, `DeleteAfterFirstDecl::Q`, `K`, `NoInjectionIfOperatorEqualsDeclared`, `GH61238`, `Constrained::A`.
- Dependencies / role / risks: Mixes lookup and synthesis rules; important for both Sema correctness and user-visible diagnostics.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.default/p5.cpp`
- Purpose: verifies comparison subobject visitation order for defaulted `==` and `<=>`.
- Key symbols: `Log`, `B<C>`, `check<T>`, and aggregate layouts `C` and `D`.
- Dependencies / role / risks: `static_assert`-driven compile-time behavior test; this is semantic ordering, which is observable and thus codegen-relevant.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.compare.secondary/p2.cpp`
- Purpose: tests implicit deletion rules for defaulted secondary operators (`!=`, `<`, `<=`, `>`, `>=`) when primary rewritten candidates are missing, deleted, or overshadowed by better non-rewritten matches.
- Key symbols: `A`, `A2`, `B/B2`, `C`, `D`, `E/E2`, `F`.
- Dependencies / role / risks: C++20 comparison rewrite machinery regression.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.eq/p1.cpp`
- Purpose: validates that defaulted equality operators must return exactly `bool`.
- Key symbols: `Good1`, `Good2` accepted; `Bad` and template `Ugly<T>` reject references, cv-qualified `bool`, enums, and `int`.
- Dependencies / role / risks: Straightforward front-end rule enforcement.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.eq/p2.cpp`
- Purpose: exercises viability and access rules for defaulted `operator==`, including member comparison failure, deleted/ill-typed user operators, arrays, and inheritance.
- Key symbols: `A`..`G`, `H1/H2/H3`, template `X<T>`, `Mutable`, namespace `Access`.
- Dependencies / role / risks: Important because defaulted equality recursively selects existing equality operations and can fail for access, deletedness, wrong return type, or ambiguous reversed calls.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.eq/p3.cpp`
- Purpose: checks runtime/constexpr semantics of defaulted equality over member order and array element order.
- Key symbols: `A` with member array and member form; `B` with friend by-value form; `static_assert`s pinpoint first mismatching subobject.
- Dependencies / role / risks: Observational semantics test, not just syntax.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.rel/p1.cpp`
- Purpose: validates that defaulted relational operators must return `bool`.
- Key symbols: `Good`, `Bad`, `Ugly<T>`.
- Dependencies / role / risks: Parallel to equality return-type checks, but for `<`, `>`, `<=`, `>=`.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.rel/p2.cpp`
- Purpose: tests behavior and deletion of defaulted relational operators, plus secondary `!=`, when based on available `<=>` or `==`.
- Key symbols: namespaces `Rel`, `NotEqual`, `Access`; includes deleted `<=>`, non-rewritten better matches, and access failures.
- Dependencies / role / risks: Central C++20 rewrite-and-synthesis regression for secondary comparisons.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.spaceship/p1.cpp`
- Purpose: exhaustive deletedness and synthesis test for defaulted three-way comparison.
- Key symbols: `Deletedness::{A..H, Cmp<T>, CmpArray<T>}`, `Access::{A,B,C,D}`, `Synthesis::Cmp<T>`, `Preference::{A,B}` plus local `std::{strong,weak,partial}_ordering`.
- Dependencies / role / risks: Core `<=>` synthesis semantics, including array/base recursion and fallback to `==`/`<`. Highly codegen/ABI relevant because ordering category and deletion directly affect emitted operators.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.spaceship/p2.cpp`
- Purpose: tests deduced return type rules for defaulted `<=>`, category deduction across members/bases, and invalid deduced return forms.
- Key symbols: namespaces `DeducedNotCat`, `DeducedVsSynthesized`, `Deduction`, `PR44723`, `BadDeducedType`, `PR48856`, `PR50591`.
- Dependencies / role / risks: Very template-heavy; important for return-type deduction timing and comparison-category lattice computation.

## `sources/llvm-project/clang/test/CXX/class/class.compare/class.spaceship/p3.cpp`
- Purpose: semantic ordering test for defaulted `<=>`, including custom comparable return wrappers.
- Key symbols: `A` with `std::strong_ordering`, `reverse_compare`, and `B` with friend defaulted `<=>`.
- Dependencies / role / risks: Uses `static_assert`s to check lexicographic subobject ordering and comparison result interpretation.

## `sources/llvm-project/clang/test/CXX/class/class.dtor/p4.cpp`
- Purpose: C++20 constrained-destructor overload resolution and ambiguity/deletion regression.
- Key symbols: templates `A`, `B`, `C`, `D`, `E`; concepts `CO1`, `CO2`, `Foo`; explicit instantiations and stack objects in `main` trigger selection.
- Dependencies / role / risks: New-language-feature corner; destructor overload resolution is delicate because errors appear during implicit cleanup generation.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p1-ambiguous.cpp`
- Purpose: ensures friend declarations for both C-linkage and C++-linkage functions do not create ambiguous declarations.
- Key symbols: forward `foo`, `extern "C" int c_func(foo*)`, `int cpp_func(foo*)`, and private access to `foo::x`.
- Dependencies / role / risks: `expected-no-diagnostics`; useful ABI/linkage-facing friend regression.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p1-cxx11.cpp`
- Purpose: checks C++11 allowance for befriending members and nested classes of the declaring class.
- Key symbols: `A::a_member`, `A::AInner`, plus unqualified non-member friend forms.
- Dependencies / role / risks: Small standard-version delta test.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p1.cpp`
- Purpose: general friend declaration parsing and semantic validity test, including invalid non-function/non-class friends, member friends, qualified friends, friend operators, unknown scopes, and constructor-friend misuse.
- Key symbols: `Outer::Inner`, `Base/Derived`, class `A`, `PreDeclared`, `UndeclaredSoFar`, template `B<T>`.
- Dependencies / role / risks: Multi-standard parser/Sema coverage. Good study file for what a friend declaration can actually nominate.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p2.cpp`
- Purpose: rejects defining a type in a friend declaration and tracks pre-C++11 extension diagnostics for unelaborated/non-class friend types.
- Key symbols: `friend class B {}`, `friend int;`, `friend B0;`, `friend class C;`.
- Dependencies / role / risks: Small syntax/standard-version regression.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p6.cpp`
- Purpose: validates invalid storage-class / declaration-specifier combinations in friend declarations.
- Key symbols: `friend static`, `extern`, `register`, `mutable`, `typedef`, `__thread`, `_Thread_local`, `thread_local`, `auto`.
- Dependencies / role / risks: Parser rule enforcement with some C++11 compatibility warnings.

## `sources/llvm-project/clang/test/CXX/class/class.friend/p7-cxx20.cpp`
- Purpose: AST-dump regression for linkage and module ownership of inline friend functions declared inside classes, across no-modules, header units, textual includes, and named modules.
- Key symbols/config: `split-file` yields `no-modules.cpp`, `header-unit.h`, `header.h`, `module.cpp`; classes `X`, `Y`, `A`, `Z`, `Inline`, `Constexpr`, `Consteval`, `GlobalModule`.
- Dependencies / role / risks: Depends on AST dump structure and module support. ABI/tooling relevance is high because linkage/module ownership of friend-defined functions is encoded in AST.

## `sources/llvm-project/clang/test/CXX/class/class.init/class.copy.elision/p1.cpp`
- Purpose: IR-level regression for return of `volatile` locals, ensuring copy constructor is called and not elided/moved.
- Key symbols: `test_volatile::A` with `A(const volatile A&)` and `A(volatile A&&)`; `FileCheck` looks for copy-ctor call in emitted LLVM IR.
- Dependencies / role / risks: Codegen-relevant test for copy elision rules.

## `sources/llvm-project/clang/test/CXX/class/class.init/class.copy.elision/p3.cpp`
- Purpose: very broad implicit-move / copy-elision / throw-expression regression across C++98 through C++23.
- Key symbols: namespaces `test_delete_function`, `test_implicitly_movable_rvalue_ref`, `test_throw_parameter`, `test_non_ctor_conversion`, `test_ctor_param_rvalue_ref`, `test_lvalue_ref_is_not_moved_from`, `test_rvalue_ref_to_nonobject`, `test_constandnonconstcopy`, `test_conversion`, `test_simpler_implicit_move`, `test_auto_variables`, `PR51708`.
- Dependencies / role / risks: Multi-standard behavior matrix with evolving rules. High-value semantic test because return/throw initialization affects overload resolution, access, deletedness, and conformance changes in C++23.

## `sources/llvm-project/clang/test/CXX/class/class.init/p1.cpp`
- Purpose: verifies that missing member-initializers trigger deleted default-constructor diagnostics on the correct field.
- Key symbols: `A` with deleted default ctor; `B` containing `a1/a2/a3` and only initializing two of them.
- Dependencies / role / risks: Small constructor-initialization diagnostic regression.

## `sources/llvm-project/clang/test/CXX/class/class.local/p1-0x.cpp`
- Purpose: C++11 local-class rule that local classes cannot odr-use enclosing automatic variables in member initializers, including within lambdas.
- Key symbols: enclosing `x` and `c`, local class `C`, lambda-local class `C`.
- Dependencies / role / risks: Capturing semantics and local-class restrictions interact here; useful study contrast with lambdas, which can capture, but local classes cannot.

## `sources/llvm-project/clang/test/CXX/class/class.local/p1.cpp`
- Purpose: classic local-class access rules: members may use globals/statics/functions but not enclosing automatic locals; local class names are not visible outside the function.
- Key symbols: `local::{g,h,k,l}`, outer `x`, static `s`, global `::x`, and out-of-scope `local* p`.
- Dependencies / role / risks: Fundamental local-class scope/access regression.

## `sources/llvm-project/clang/test/CXX/class/class.local/p2.cpp`
- Purpose: checks access errors for private inheritance inside a local class.
- Key symbols: `A`, local `B : private A`, invalid conversion `A *a = &b`.
- Dependencies / role / risks: Small access-control-on-local-class regression.

## `sources/llvm-project/clang/test/CXX/class/class.local/p3.cpp`
- Purpose: tests out-of-class definitions for nested classes inside local classes and enforces “same block scope” restrictions.
- Key symbols: `f1`..`f7`, nested `X::Y`, `A::B::C`, alias-based qualification, template and lambda cases, and invalid external definition `struct X::A {}` from `decltype(f6())`.
- Dependencies / role / risks: Parser/Sema scoping corner case. Study note: the file distinguishes legal in-block out-of-class definitions from illegal cross-block ones.

## `sources/llvm-project/clang/test/CXX/class/class.local/p4.cpp`
- Purpose: rejects static data members inside local classes while allowing static member functions.
- Key symbols: local `struct X` with `static int a` and `static void f()`.
- Dependencies / role / risks: Simple rule enforcement.

## `sources/llvm-project/clang/test/CXX/class/class.mem/class.mem.general/p8.cpp`
- Purpose: verifies lookup of class members in `noexcept` expressions for ordinary, template, and friend declarations, both qualified and unqualified.
- Key symbols: `N0::A` and `N1::A<T>` with static constexpr `x`; invalid references to undeclared/non-member `y`.
- Dependencies / role / risks: Important because exception specifications are parsed before class completion but have special lookup rules.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p1.cpp`
- Purpose: duplicate-member and member-kind collision test, plus nested type/member lookup and default arguments in nested templates.
- Key symbols: `S`, `S2`, `S3/S4`, `S5`, namespace `PR8245::{X,Y}`.
- Dependencies / role / risks: Core class-member declaration validation; also checks that friend declarations do not create members (`S::M` failure).

## `sources/llvm-project/clang/test/CXX/class/class.mem/p13.cpp`
- Purpose: enforces rule that members may not have the same name as their class, including inherited names brought in by `using`.
- Key symbols: `X0`..`X4`, base `B`, derived `D0`..`D4`, templates `Dtemplate`, `Dtemplate_with_ctors`, `CtorDtorName`, and enum case `S::E::S`.
- Dependencies / role / risks: Rich naming-rule regression spanning fields, types, templates, enumerators, anonymous unions, and inherited declarations.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p14.cpp`
- Purpose: narrower companion test: if a class has a user-declared constructor, no non-static data member may share the class name.
- Key symbols: `X0` accepted, `X1` and `X2` rejected.
- Dependencies / role / risks: Small naming-rule conformance check.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p1b.cpp`
- Purpose: checks class completeness timing for default arguments and inline method definitions, and preserves diagnostic order via `FileCheck`.
- Key symbols: `A`, nested `B`, methods `a1`..`a7`, default arguments referencing later-declared constructors or undeclared identifiers `first/second/third`.
- Dependencies / role / risks: Parser ordering regression; important because class bodies are incrementally completed.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p2.cpp`
- Purpose: tests when a class is considered complete within its own member-specification, especially inside function bodies, default args, exception specs, and NSDM initializers.
- Key symbols: namespaces `test0`..`test3`, `PR12629`, `PR12688`; includes self-member invalid field, template self-instantiation, throw-spec references, and late-declared nested type `U`.
- Dependencies / role / risks: Semantic completeness timing is subtle and widely reused by parser/Sema.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p5-0x.cpp`
- Purpose: verifies NSDM default member initializers may use visible functions but not undeclared names.
- Key symbols: global `f()`, struct `S` with `a = f()` and invalid `b = g()`.
- Dependencies / role / risks: Minimal C++11 default-member-initializer lookup test.

## `sources/llvm-project/clang/test/CXX/class/class.mem/p8-0x.cpp`
- Purpose: validates `override`/`final` usage on class members, including duplicate virt-specifiers and misuse on non-virtual members/fields.
- Key symbols: `A`, `B`, `C`, and namespace `inline_extension` with inline definitions.
- Dependencies / role / risks: Small but central virtual-specifier parser/Sema regression.
