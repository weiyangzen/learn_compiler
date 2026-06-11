## `sources/llvm-project/clang/test/CXX/class/class.mfct/class.mfct.non-static/p3.cpp`
Purpose: regression test for `[class.mfct.non-static]p3` rewrite rules that implicitly turn unqualified non-static member uses into `(*this).member`, and reject cases where no object can exist. Symbols/config: `test0` checks normal rewrite, `test1`/`test2`/`test3` stress qualified calls, templates, `decltype`, and static-member-function contexts under `%clang_cc1 -fsyntax-only -verify`. Integration/risk/study: this is pure Sema coverage for lookup + member access transformation; the main risk area is dependent lookup and ensuring diagnostics differ between immediate ill-formed code and instantiation-time failures.

## `sources/llvm-project/clang/test/CXX/class/class.mfct/p1-cxx20.cpp`
Purpose: validates linkage / inline-ness / module ownership of class member functions in plain TU, header-unit, and C++20 module contexts. Symbols/config: uses `split-file`, three synthetic files, `-ast-dump`, and `FileCheck` prefixes `CHECK-NM/HU/MOD` to inspect `CXXRecordDecl` / `CXXMethodDecl` properties for `X/Y/A/Z/Inline/Constexpr/Consteval/GlobalModule`. Integration/risk/study: this ties parser+Sema+AST serialization of modules together; study the differences between `external-linkage`, `module-linkage`, `implicit-inline`, and `in M.<global>` / `M.<implicit global>`.

## `sources/llvm-project/clang/test/CXX/class/class.nest/p1-cxx0x.cpp`
Purpose: C++11-only test for nested-class access to enclosing members in unevaluated `sizeof` contexts. Symbols/config: `Outer::Inner` references `x`, `sx`, and `f`; only `sizeof(f)` is expected to fail because it would require calling a non-static member without an object. Integration/risk/study: regression boundary is the C++03 vs C++11 rule relaxation; good study note is that data-member lookup is permitted here, but member-function names still trigger call semantics.

## `sources/llvm-project/clang/test/CXX/class/class.nest/p1.cpp`
Purpose: same rule family as the previous file, but multi-mode, specifically ensuring C++03 still rejects `sizeof(x)` in nested class scope. Symbols/config: dual/triple RUN lines for default, `-std=c++98`, and `-std=c++11`; preprocessor gate emits the expected error only for `__cplusplus <= 199711L`. Integration/risk/study: important as a standards-version regression test; the risk is silently applying C++11 lookup relaxation in earlier modes.

## `sources/llvm-project/clang/test/CXX/class/class.nest/p3.cpp`
Purpose: verifies legal out-of-line definitions of nested classes and correct scope attachment. Symbols/config: `example::E::I1/I2` covers in-class and namespace-scope nested definitions; `PR6107` ensures `S2::S1` does not leak into namespace scope and conflict with outer `S1`. Integration/risk/study: mostly parser/Sema ownership of nested declarations; watch for incorrect namespace insertion of out-of-line inner-class defs.

## `sources/llvm-project/clang/test/CXX/class/class.nested.type/p1.cpp`
Purpose: tests that nested typedefs/classes are not found unqualified outside the class and that diagnostics suggest qualification. Symbols/config: `X::I` and `X::Y` are declared inside `X`, then used both incorrectly (`I b; Y c;`) and correctly (`X::Y d; X::I e;`). Integration/risk/study: this is straightforward name lookup diagnostic coverage; useful study point is Clang’s fix-it-quality “did you mean `X::...`?” behavior.

## `sources/llvm-project/clang/test/CXX/class/class.static/class.static.data/p2.cpp`
Purpose: checks incomplete-type rules for in-class static data members with C++17 inline variables. Symbols/config: `X::a` is a non-inline incomplete static member and allowed, while inline members `b` and `c` using incomplete `struct B/C` must fail. Integration/risk/study: the boundary is between declaration-only static members and inline definitions that require completeness.

## `sources/llvm-project/clang/test/CXX/class/class.static/class.static.data/p3.cpp`
Purpose: broad regression file for constexpr/static data member initialization and redefinition rules across C++11 and C++17. Symbols/config: `S` and template `U<T>` exercise in-class initialization, out-of-line definitions, literal/non-literal restrictions, inline variables, and deprecated-but-accepted forms; `%clang_cc1 -verify` checks both errors and mode-gated warnings. Integration/risk/study: high-value Sema coverage for variable definitions; risk areas are standard-version differences, template instantiation timing, and interactions between `constexpr`, `const`, and `inline`.

## `sources/llvm-project/clang/test/CXX/class/class.static/class.static.data/p4.cpp`
Purpose: verifies that a static const integral member cannot have both an in-class initializer and an out-of-class initializer. Symbols/config: four small structs distinguish valid “in-class only” / “out-of-class only” from invalid duplicate copy/direct initialization. Integration/risk/study: simple but important diagnostic regression around duplicated initializers and note locations.

## `sources/llvm-project/clang/test/CXX/class/class.union/class.union.anon/p1.cpp`
Purpose: tests redeclaration rules for anonymous union members injected into the surrounding class scope. Symbols/config: outer `X` defines names `a`..`h`; anonymous union redeclares some immediately and causes later duplicates for others when outer declarations repeat them. Integration/risk/study: key point is anonymous-union member injection behaving like direct members for lookup/conflict purposes.

## `sources/llvm-project/clang/test/CXX/class/class.union/class.union.anon/p4.cpp`
Purpose: covers C++11 anonymous union/struct initialization and redeclaration corner cases, including “multiple initialized union members”. Symbols/config: `U` checks nested anonymous unions plus initializer-counting; `GH149985` adds enums, anonymous structs, array members, and name collisions like `cs` / `data`. Integration/risk/study: this is a dense Sema regression area because anonymous aggregates inject names and initializers into union active-member rules at once.

## `sources/llvm-project/clang/test/CXX/class/class.union/p1.cpp`
Purpose: C++98-era union restrictions test ensuring union members cannot have non-trivial special members, virtual behavior, or reference type. Symbols/config: helper classes (`Virtual`, `Ctor`, `CopyCtor`, `Dtor`, etc.), unions `U1..U6`, and template `Either<A,B>` generate diagnostics and instantiation notes. Integration/risk/study: this is core object-model checking; risks are incomplete propagation of non-triviality through nested structs, bases, templates, and deprecated extension warnings.

## `sources/llvm-project/clang/test/CXX/class/class.union/p2-0x.cpp`
Purpose: verifies C++11 relaxation allowing static data members in unions, while still enforcing initialization and anonymous-union bans. Symbols/config: `U1/U2/U3` cover `constexpr`, non-const static members, template unions, constructor member-initializer misuse, and anonymous unions inside class / namespace scope. Integration/risk/study: useful study point is that union static members behave like ordinary static members except anonymous unions still cannot host them.

## `sources/llvm-project/clang/test/CXX/class/p1-0x.cpp`
Purpose: smoke test that `final` on a class parses and diagnoses cleanly in C++11. Symbols/config: single `class A final { };` under `expected-no-diagnostics`. Integration/risk/study: tiny parser/Sema acceptance test.

## `sources/llvm-project/clang/test/CXX/class/p2-0x.cpp`
Purpose: tests semantic effects of `final` on classes, including templates, specializations, and abstract-final warnings. Symbols/config: `Test1..Test4` cover deriving from final classes, template instantiation notes, specialization-only finality, and warnings when an abstract class is also `final`. Integration/risk/study: good coverage for inheritance checks plus warning policy; risk is missed template-instantiation attribution.

## `sources/llvm-project/clang/test/CXX/class/p6-0x.cpp`
Purpose: tests Clang’s `__is_trivial` intrinsic against varied special-member-function patterns. Symbols/config: `Trivial`, `NonTrivial1..6`, `Trivial2`, and `static_assert`s differentiate user-declared, defaulted, move/copy, and out-of-class-defaulted destructors. Integration/risk/study: this is semantic trait computation coverage, relevant to ABI-sensitive optimizations that depend on triviality classification.

## `sources/llvm-project/clang/test/CXX/conv/conv.fctptr/p1.cpp`
Purpose: checks C++17 function pointer/member pointer conversions involving `noexcept`, including qualification-conversion non-composability. Symbols/config: typedefs `Nothrow` / `Throw`, assignments among `a/b/c/d`, static assertions on `&f` / `&S::f`, and a `std_example` conversion failure case. Integration/risk/study: important Sema type-system coverage; risks are exception-spec comparison, member-pointer diagnostics, and standard-library example conformance.

## `sources/llvm-project/clang/test/CXX/conv/conv.mem/p4.cpp`
Purpose: verifies conversion from pointer-to-member of base to pointer-to-member of derived only along valid inheritance paths. Symbols/config: `Base::*` data/function pointers are assigned into various `Derived::*` types in namespaces `test0..test5` for public, private, ambiguous, virtual, and mixed-path inheritance. Integration/risk/study: ABI-relevant member-pointer conversion legality; useful study note is that “has a non-virtual path too” still fails if any path is virtual/ambiguous.

## `sources/llvm-project/clang/test/CXX/conv/conv.prom/p2.cpp`
Purpose: validates integral promotion results for `wchar_t`, `char16_t`, and `char32_t` via unary `+`. Symbols/config: includes `<stdint.h>` and matches external variable declarations against `decltype(+L'a')`, `decltype(+u'a')`, and `decltype(+U'a')` under different `-fwchar-type` flags. Integration/risk/study: target/platform-facing type-system regression; the study point is promotion type stability across supported Clang platforms.

## `sources/llvm-project/clang/test/CXX/conv/conv.prom/p4.cpp`
Purpose: tests promotions for fixed-underlying-type enums, especially `bool`-backed enums and deferred DR1407 behavior. Symbols/config: enums `X`, `Y`, `B`, `B2`, template `T<bool>`, and namespace `GH56560` verify promoted type identities and that certain currently-accepted constructs are marked as “desired-error”. Integration/risk/study: semantic conformance test with known-standard-evolution notes; good place to study Clang’s intentionally not-yet-enforced DR behavior.

## `sources/llvm-project/clang/test/CXX/conv/conv.prom/p5.cpp`
Purpose: ensures integral promotion behavior for bit-fields, including enum-typed bit-fields. Symbols/config: `X::e` and `Y::e` are probed with `sizeof(+field)`, arithmetic, and conditional expressions; `E` forces a large underlying type. Integration/risk/study: this feeds correctness of overload resolution / arithmetic conversions; risk is mishandling bit-field promotions separately from ordinary prvalues.

## `sources/llvm-project/clang/test/CXX/conv/conv.ptr/p2.cpp`
Purpose: tiny regression for array-to-pointer / pointer-to-`void*` conversions in aggregate initialization. Symbols/config: `extern void* x[];` and `void* dummy[] = { &x };`. Integration/risk/study: likely guards a historical parser/Sema bug (`pr7801`) in nested pointer decay.

## `sources/llvm-project/clang/test/CXX/conv/conv.qual/pr6089.cpp`
Purpose: checks overload resolution where `T* const` does not trigger a qualification conversion and thus selects the intended template overload set. Symbols/config: `is_char_ptr`, overloaded `make_range`, and `first_finder(const char*&)`. Integration/risk/study: narrow but useful for template deduction vs qualification-conversion ordering.

## `sources/llvm-project/clang/test/CXX/cpp/cpp.predefined/p1.cpp`
Purpose: verifies predefined macro `__STDCPP_DEFAULT_NEW_ALIGNMENT__` matches target / `-fnew-alignment` configuration. Symbols/config: four RUN lines vary target and alignment macro `ALIGN`, then a preprocessor `#if` enforces equality. Integration/risk/study: configuration-level regression for frontend predefined macros affecting ABI/new-expression behavior.

## `sources/llvm-project/clang/test/CXX/cpp/cpp.predefined/p2.cpp`
Purpose: checks presence/absence of `__STDCPP_THREADS__` based on thread model and language mode. Symbols/config: `split-file` creates `defined.cpp` and `not-defined.cpp`; RUN lines cover default, `-mthread-model posix`, `single`, and `-x c`. Integration/risk/study: preprocessor configuration coverage; relevant because standard library feature-test macros must reflect backend/thread runtime mode.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/namespace.memdef/p3.cpp`
Purpose: broad friend-in-namespace test for friend declarations first introducing entities into enclosing namespaces, plus lookup restrictions. Symbols/config: `N::S0/S1::IS1`, templates `X0`, `test5..test7d`, using-directive/declaration corner cases, and private-access checks via friend vs non-friend access. Integration/risk/study: heavy name-lookup regression coverage; biggest risks are incorrect namespace attachment of friends and misapplication of using-directive lexical context.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/namespace.unnamed/p1.cpp`
Purpose: tests unnamed-namespace visibility, ambiguity, and the rule that all unnamed namespaces in one TU are the same context. Symbols/config: global and nested anonymous namespaces define `i`, `j`, and repeated `Test3/Test4` classes; `using namespace A;` creates ambiguity in `test2()`. Integration/risk/study: this matters for name mangling / internal linkage semantics and for correct merging of anonymous namespaces.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/p1.cpp`
Purpose: C++03-mode warning test for inline namespaces as an extension. Symbols/config: repeats ordinary and `inline namespace` openings, including unnamed inline namespace, under `-std=c++98 -pedantic`. Integration/risk/study: mainly parser + extension-warning policy.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/p2.cpp`
Purpose: regression for reopening / nesting namespaces after `using namespace` interactions. Symbols/config: `N`, `M`, nested `namespace N { namespace M {} }`, and later `A *getA();`. Integration/risk/study: small name-lookup/namespace-definition stability test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/p7.cpp`
Purpose: tests reopening inline vs non-inline namespaces, unnamed namespace variants, and the special prohibition on making `std` inline. Symbols/config: `NIL`, `IL`, anonymous namespaces, `foo::std`, and nested-namespace syntax under `-std=c++20`. Integration/risk/study: parser/Sema conformance with nuanced diagnostics and a FIXME about warning suppression policy.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.def/p8.cpp`
Purpose: exercises inline-namespace lookup, ADL, specialization placement, overload sets, and redeclaration behavior. Symbols/config: inline namespaces `X::Y`, `ADL::IL/IL2`, overload `over`, and `redecl` / `redecl2` compare ordinary redeclarations with entities inside inline namespaces. Integration/risk/study: important lookup model regression; study how inline namespaces participate in both qualified/unqualified lookup and template specialization placement.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p1.cpp`
Purpose: large test of using-declarations bringing in types/functions, ambiguity with ADL, `typename` misuse, access control for inherited conversion operators, and friend-exposed operators. Symbols/config: `Test0`, `Test1`, `test2`, `test3` each isolate a rule; many expected notes document candidate selection. Integration/risk/study: core lookup/access-control coverage; risk is conflating unqualified lookup with ADL or mishandling `using typename` in namespace context.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p10.cpp`
Purpose: regression tests for duplicate using-declarations and recursive use across namespaces/classes. Symbols/config: `test0` permits repeated imports of the same names; `test1` and `PR14768` check namespace/class interactions and self-using operator declarations inside a template-derived class. Integration/risk/study: mostly redeclaration-merge behavior.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p11.cpp`
Purpose: enforces DR101 rule that namespace/block-scope declarations conflicting with functions introduced by using-declaration are ill-formed. Symbols/config: `test0..test7` cover before/after ordering, local/class/template scopes, unresolved dependent cases, and recursive using within a namespace. Integration/risk/study: strong diagnostic regression for overload-set conflicts; note the FIXME that templates are still underdiagnosed.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p12.cpp`
Purpose: exhaustive test of using-declarations importing base members into derived classes, including hiding/overriding, dependent bases, member templates, access control, and assignment-operator inheritance. Symbols/config: namespaces `test0..test6`, helper `Opaque<N>`, and many call sites demonstrate which base overloads remain visible. Integration/risk/study: high-value overload-resolution coverage; risks cluster around dependent bases and member-template hiding.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p13.cpp`
Purpose: verifies that functions introduced into a derived class via using-declaration are treated as if members of the derived class for overload resolution’s implicit object parameter. Symbols/config: `Base`/`Derived` overload pairs in `test0`, plus typedef redeclaration check in `rdar8018262`. Integration/risk/study: subtle overload-resolution rule; important when diagnostics or candidate ranking depend on the adjusted `this` type.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p15.cpp`
Purpose: tests inherited constructors/assignment from multiple bases and the odd interaction with implicitly generated special members. Symbols/config: `D1/D2` show constructor ambiguity vs local override; namespace `default_ctor` stresses inherited move/copy/default construction and assignment, including volatile conversion paths. Integration/risk/study: critical C++11 constructor-inheritance corner cases; risk is accidentally considering inherited constructors when implicit special members should hide them.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p18.cpp`
Purpose: access-control test for inherited constructors and functions via `using`, especially across private/protected/private-friend boundaries. Symbols/config: classes `A/B/C`, friend `Friend`, `NonFriend`, and `ProtectedAccessFromMember` namespace exercise constructor forwarding and member access diagnostics. Integration/risk/study: study how inherited constructors preserve source access while acting through the derived class.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p3.cpp`
Purpose: validates member using-declarations must refer to base-class members, and covers enum/class-member imports including C++20 scoped-enumerator syntax warnings. Symbols/config: `D2` imports from `B` and incorrectly from unrelated `C`/`D`; `test1::C` checks early diagnosis in templates. Integration/risk/study: useful for name-lookup validation before instantiation and for standard-version gating of `using B::EC::ec`.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p4.cpp`
Purpose: pre-C++11 and dependent-context test for using-declarations that import base-class types, values, anonymous-union members, and enumerators. Symbols/config: `test0..test5` contrast non-class targets, correct base imports, dependent-base `typename` requirements, and inherited constructors/operators. Integration/risk/study: dense parser/Sema coverage where a single `using` can denote type, value, or enumerator; the main risk is wrong dependent classification.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p5-cxx0x.cpp`
Purpose: confirms using-declarations cannot name a template specialization directly. Symbols/config: `B : A` attempts `using A::f<double>;` and `using A::X<int>;`, both rejected. Integration/risk/study: straightforward parser/Sema rule for the C++11 using-declaration grammar.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p6-cxx11.cpp`
Purpose: diagnostic-quality test that `using A::B;` on a namespace suggests `using namespace`. Symbols/config: `CHECK` line validates parseable fix-it insertion before `using`. Integration/risk/study: this is a user-facing diagnostic test more than a semantics test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p7-cxx20.cpp`
Purpose: comprehensive test for C++20 `using scoped_enum::enumerator` support in namespace and class scope, with pre-C++20 extension diagnostics. Symbols/config: namespaces `Zero` through `Nine` cover scoped/unscoped enums, class members, dependent bases, access control, repeated using-declarations, and undefined enum members. Integration/risk/study: this is the main regression file for P1099-style enumerator using; risk is mixing ordinary class-member using rules with new enumerator-specific ones.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p7.cpp`
Purpose: minimal version-gated test for `using EC::ec;` from a scoped enum. Symbols/config: accepted in C++20, warned as extension before that. Integration/risk/study: tiny smoke test complementing the larger C++20 file.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p8-cxx0x.cpp`
Purpose: rejects namespace-scope using-declarations that refer to class members, while validating diagnostic fix-its that suggest alias/reference alternatives. Symbols/config: many `using X::...` / `using S::...` cases, dependent examples in `PR21933`, partial substitution cases, and `RepeatedMember` ambiguity. Integration/risk/study: notable for diagnostic UX and dependent-context handling; study the distinction between importing a class member into namespace scope vs aliasing a type/value.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p8.cpp`
Purpose: tests that repeated using-declarations in namespace/function scope are valid, but dependent duplicate using-declarations can become invalid after instantiation. Symbols/config: `test0/test1` show overload-set growth after later declarations; `test2` catches dependent redeclaration; `test3` covers local-scope repetition. Integration/risk/study: merge behavior must be context-sensitive and sometimes deferred to instantiation.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udir/p1.cpp`
Purpose: checks using-directive placement rules plus lookup through deepest common ancestor and transitive/synthetic directives. Symbols/config: `test0..test5` cover class-scope ban, ambiguity formation, namespace-scope directives, transitivity, and default-argument parsing after `using namespace`. Integration/risk/study: important for lookup graph construction; risks are missing transitive imports or applying them at parse time incorrectly.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udir/p6.cpp`
Purpose: smoke test that `using namespace` merges typedef names sanely when types are equivalent. Symbols/config: `pid_t` and `A` are defined both globally and in `ns`, then used unqualified after `using namespace ns;`. Integration/risk/study: tiny lookup/ambiguity suppression regression.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.align/p1.cpp`
Purpose: verifies `alignas` cannot be applied to typedefs. Symbols/config: file-scope typedef `A` and template-local typedef `B` both reject `alignas(...)`. Integration/risk/study: parser attribute appertainment check.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.align/p5.cpp`
Purpose: broad test of minimum-alignment enforcement on variables, members, structs, inheritance, templates, and function-local declarations. Symbols/config: `n1..n10`, `S1..S8`, templates `X` and `f`, plus `enum E6 : IntAlign16` probe both user-requested and effective alignments. Integration/risk/study: alignment semantics are ABI-relevant; main risk is failing to compute the true minimum alignment of composite/member-containing types.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.align/p6.cpp`
Purpose: checks redeclaration consistency and “must appear on definition” rules for `alignas` across variables, types, templates, and static data members. Symbols/config: globals `n1..n9`, structs `S/T/U/V/W/X`, and an incomplete-type crash regression at the end. Integration/risk/study: ABI-facing declaration-merging logic; notable risk is mismatched alignment after template substitution.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.align/p7.cpp`
Purpose: tests type-based `alignas(T)` / `alignas(A)` computation in templates and rejects malformed `alignof int` syntax. Symbols/config: templates `X` and `Y`, `static_assert(alignof(...))`, and `pr16992`. Integration/risk/study: combines attribute semantics with template instantiation and parser recovery.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.align/p8.cpp`
Purpose: verifies `alignas` rejects functions, and redeclarations with different type-based alignments conflict. Symbols/config: `alignas(double) void f();`, array `c`, later `alignas(float)` redeclaration. Integration/risk/study: small appertainment + redeclaration test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.depend/p1.cpp`
Purpose: validates placement rules for `[[carries_dependency]]`. Symbols/config: functions `m1..m3`, `f1..f10`, struct `S`, local declarations, and lambdas show where the attribute is allowed on functions/parameters and where it incorrectly lands on pointer/type syntax. Integration/risk/study: parser attribute attachment is the main concern; good study point is that lambda attribute placement targets the call-operator type, not the function result.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.depend/p2.cpp`
Purpose: ensures `[[carries_dependency]]` cannot be added after the first declaration of a function/parameter. Symbols/config: `f`, `g`, and `h` cover function result, parameter, and alternate declaration spellings. Integration/risk/study: declaration-merging policy test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.deprecated/p1.cpp`
Purpose: extensive deprecation-attribute coverage across classes, typedefs, variables, members, functions, enums, templates, aliases, local structs, and specialization interactions. Symbols/config: `C`, `t`, `old`, `X/X2/X3/A/B`, `GH58547`, and `GH44496` cover marking sites, warning propagation, specialization override behavior, and instantiated alias/base warnings. Integration/risk/study: user-facing warning quality is central; risk is duplicate/missed warnings during template instantiation.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.fallthrough/p1.cpp`
Purpose: verifies syntactic/CFG placement rules for `[[fallthrough]]` and rejects use on declarations/types. Symbols/config: one large `switch` in `f(int)`, additional declaration misuse at namespace and function scope, and multi-attribute / argument-list checks. Integration/risk/study: tied to statement parsing rather than optimization; a few FIXMEs note currently-accepted edge cases.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.grammar/p2-1z.cpp`
Purpose: tests C++17 attribute namespace syntax, especially `[[using clang: ...]]` grammar and diagnostics. Symbols/config: accepted `disable_tail_calls/noduplicate` under `using clang:`, then malformed `[[using]]`, missing `:`, numeric namespace, and scoped-attribute misuse. Integration/risk/study: parser grammar regression with some warning-only unknown-attribute cases.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.grammar/p6.cpp`
Purpose: parser regression for ambiguity between attributes and lambda syntax inside brackets. Symbols/config: expressions like `p[[x] { return x; }()]` and `y[[] { return 2; }()]` force recovery diagnostics. Integration/risk/study: this is purely syntactic robustness.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.nodiscard/p1.cpp`
Purpose: basic acceptance/appertainment test for `[[nodiscard]]` in C++20-ish mode. Symbols/config: nodiscard on structs, function, enum is accepted; on namespace `N` it only warns. Integration/risk/study: tiny attribute-placement smoke test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.nodiscard/p2.cpp`
Purpose: major warning-behavior test for `[[nodiscard]]`, including C++17/C++20 extension gating, reasons strings, constructors/conversion operators, function pointers, aliases, and discarded member access. Symbols/config: `S/E/get_*`, `PR31526`, `p1771`, and `discarded_member_access` model many discard contexts and suppression via `(void)`. Integration/risk/study: high diagnostic value; risk is warning the wrong entity (function vs return type vs constructor-created temporary) or missing reason strings.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.nodiscard/p3.cpp`
Purpose: compact standard-style example proving nodiscard warns on discarded return objects but not references. Symbols/config: `error_info`, `enable_missile_safety_mode`, `foo()` returning reference. Integration/risk/study: simple complement to the larger nodiscard matrix.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.noreturn/p1.cpp`
Purpose: validates `[[noreturn]]` semantics, placement, redeclaration rules, and interaction with templates, function types, and constructors/destructors. Symbols/config: functions `a..h`, template `a3/a4`, `test_type`, and `GH63009::S1/S2` cover warning on returning, illegal argument lists, type attachment, first-declaration rule, and type-system differences from `[[gnu::noreturn]]`. Integration/risk/study: both diagnostics and type-classification matter here.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.unused/p1.cpp`
Purpose: basic parsing/appertainment test for `[[maybe_unused]]`. Symbols/config: duplicate attribute on structs accepted; argument list rejected. Integration/risk/study: very small attribute grammar regression.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.unused/p2.cpp`
Purpose: checks valid `[[maybe_unused]]` placements on class, member, enum, enumerator, function, parameter, typedef, local variable, and warns on namespace. Symbols/config: struct `S`, enum `E1`, function `unused_func`, namespace `N`. Integration/risk/study: attribute appertainment coverage.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.unused/p3.cpp`
Purpose: warning-suppression test for `[[maybe_unused]]` under `-Wunused` / `-Wused-but-marked-unused`, plus extension warnings in C++11 mode. Symbols/config: unused variables/typedefs/enumerators contrasted with marked-unused counterparts and actual uses of a marked struct/type alias. Integration/risk/study: diagnostic policy regression; important that “marked unused” suppresses only the intended warnings.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.attr/dcl.attr.unused/p4.cpp`
Purpose: confirms adding `[[maybe_unused]]` on a redeclaration of a function is harmless. Symbols/config: `void f(); [[maybe_unused]] void f();`. Integration/risk/study: declaration-merging edge case.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.enum/p1.cpp`
Purpose: rejects qualified forward declarations/definitions of nested enums outside their owning scope. Symbols/config: templates `S0<T>::E0/E1`, `S3::E2/E3`, then out-of-line `enum ...` attempts with nested-name-specifiers. Integration/risk/study: parser/Sema rule that elaborated enum declarations cannot use a nested-name-specifier this way.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.enum/p2.cpp`
Purpose: tests that cv-qualifiers on a fixed underlying enum type are ignored, and `__underlying_type` reflects the unqualified type. Symbols/config: `enum class E : int const volatile { }; using T = __underlying_type(E); using T = int;`. Integration/risk/study: small type-system conformance check.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.enum/p5.cpp`
Purpose: exercises enumerator type determination when the enum has no fixed underlying type. Symbols/config: `Bullet1/2/3a/3b/3c`, helper `force_same`, and a final post-`}` check that enumerators then have the enum type. Integration/risk/study: important semantic corner case affecting overload resolution and constant evaluation; includes overflow/representation warning coverage.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.link/p2.cpp`
Purpose: parser test for linkage specifications using raw-string/macros/encoded string literals. Symbols/config: `extern "C"`, `extern R"(C++)"`, macro `plusplus`, and `u8/L/u/U` prefixed strings that warn in unevaluated-string contexts. Integration/risk/study: syntax + warning-policy coverage, especially around C++2c incompatibility notes.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.link/p7-2.cpp`
Purpose: AST-printing regression ensuring `extern "C"` prints correctly for function and variable declarations. Symbols/config: `FileCheck` expects `extern "C" int f()` and `extern "C" int v`. Integration/risk/study: printer fidelity test, relevant to tooling output rather than semantics.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.link/p7.cpp`
Purpose: LLVM IR emission test for `extern "C"` vs ordinary linkage on variables of class type. Symbols/config: globals `x1..x4`, `get(int)`, and `FileCheck` on global definitions/declarations under Itanium ABI. Integration/risk/study: ABI/binary-significant coverage; confirms language linkage does not alter object layout but affects emitted linkage/name handling.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/dtor.cpp`
Purpose: C++20/C++23 test for constexpr destructors: virtual-base prohibition, body-content restrictions before C++23, and subobject destructor requirements. Symbols/config: namespaces `vbase`, `contents`, `subobject`, with mode-split expected warnings/errors. Integration/risk/study: modern constant-evaluation semantics test; risks are version gating and recursive subobject checks.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p1.cpp`
Purpose: foundational constexpr declaration test covering valid/invalid objects/functions, redeclaration consistency, member constraints, template specialization behavior, and pre-C++14 implicit-const rules. Symbols/config: many globals/classes (`notlit`, `s1`, `s2`, `ConstexprDtor`, `S`, `pixel`, `ImplicitConstexprDef`) under multiple standard modes and MS ABI variation. Integration/risk/study: this is a central constexpr Sema regression file; study first-declaration rules, literal-type requirements, and standards evolution.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p2.cpp`
Purpose: checks that constexpr functions/constructors are implicitly inline in codegen. Symbols/config: `S::S(int)`, `f(S)`, `S::g()`, and `FileCheck` looking for `linkonce_odr` definitions in emitted LLVM IR. Integration/risk/study: ABI/codegen relevant, not just Sema.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p3-2b.cpp`
Purpose: C++23 compatibility-warning test for features newly allowed in constexpr functions: static/thread_local variables, goto/labels, non-literal locals. Symbols/config: functions `h/i/g/non_literal/...` use `-Wpre-c++23-compat` to ensure warnings, plus `_Thread_local` / `__thread` hard errors for block scope. Integration/risk/study: upgrade-path diagnostics for constexpr evolution.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p3.cpp`
Purpose: large rule-by-rule test for constexpr function constraints across C++11/14/20/23. Symbols/config: classes `T/U/V/Derived`, many `Allowed...` / `Disallowed...` functions, `DR1364`, `std_example`, and defaulted constructors with virtual bases track both hard errors and extension warnings by standard version. Integration/risk/study: one of the key constexpr conformance files; risk is version-specific behavior drift.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p4.cpp`
Purpose: analogous to `p3.cpp` but focused on constexpr constructors: parameter literal-type rules, virtual bases, function-try-blocks, body-content restrictions, full-member initialization, and constexpr sub-constructor requirements. Symbols/config: structs `S/T/U/V/W`, `AnonMembers`, `TemplateInit`, `ConstexprBaseMemberCtors`, `XU1..XU4`, `CtorLookup`, `PR14503`. Integration/risk/study: central constructor-specific constant-evaluation coverage; risks include anonymous aggregate member tracking and defaulted-copy constructor lookup.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p5.cpp`
Purpose: validates the “constexpr function must be able to produce a constant expression” rule and short-circuit/potential-constant-expression nuances. Symbols/config: `StdExample`, `PotentialConstant`, template `cmin`, system-header suppression in `PR14550`, and a C++14 `constexpr void f() { throw; }` case. Integration/risk/study: important for constant-evaluator front-end checks; watch distinctions between potentially constant and every specialization being constant.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p6.cpp`
Purpose: template/dependent-context constexpr test for virtual dispatch, non-literal return types/ctor params, and virtual-base-dependent templates. Symbols/config: `ImplicitVirtualFromDependentBase`, `ConstexprMember`, `ConstexprCtor`, and `TemplateVBase::T1/T2/T3`. Integration/risk/study: useful for seeing which constexpr checks are delayed until instantiation vs diagnosable immediately.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p8.cpp`
Purpose: checks out-of-class definitions of constexpr members, static members, operators, and template members, including pre-C++14 warnings around implicit constness. Symbols/config: class `S`, namespace `std_example`, and `NonLiteralClass`. Integration/risk/study: primarily declaration/definition matching for constexpr member functions.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constexpr/p9.cpp`
Purpose: verifies object-side constexpr rules: implicit `const`, required initializer, constant-expression initialization, and post-C++17 constant-destruction checks. Symbols/config: globals `a..d`, invalid `ni*` / `nc*`, `pixel`, and post-C++17 structs `A/B/Cons` with failing destructor constant-evaluation inside `static_assert`. Integration/risk/study: ties variable semantics directly into constant evaluator and lifetime/destructor analysis.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constinit/p1.cpp`
Purpose: parser/Sema test for `constinit` placement, redeclaration timing, interaction with `constexpr`, static data members, and illegal non-variable use. Symbols/config: globals, local statics, namespaces `missing`, structs `S/T`, and bad uses on functions/typedefs/aliases. Integration/risk/study: modern storage-duration semantic coverage; important distinction is “constant initialization required” vs “const object”.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constinit/p2.cpp`
Purpose: enforces that `constinit` variables actually have constant initializers. Symbols/config: `f()` is non-constexpr, then `b` and `c` fail, with notes tying requirement to `constinit`. Integration/risk/study: direct constant-initialization diagnostic test.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.constinit/p3.cpp`
Purpose: another `constinit` constant-initializer test, this time with a constexpr wrapper that can call a non-constexpr branch. Symbols/config: `g()`, `constexpr f(bool)`, `c` succeeds with `true`, `d` fails with `false`. Integration/risk/study: good study note is that constexpr function syntax alone is insufficient; the chosen path must still be constant-evaluable.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.fct.spec/p3.cpp`
Purpose: checks that `inline` declarations are not allowed for block-scope function declarations. Symbols/config: `f0a` contains illegal `inline void f1();`, `f0b` contains the allowed plain declaration. Integration/risk/study: small scope-rule regression.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.fct.spec/p4.cpp`
Purpose: validates that a prior non-inline definition prevents later inline declarations/definitions, including through friends and templates. Symbols/config: `f0`, `func_01..func_07`, and friend declarations/definitions inside classes/templates. Integration/risk/study: declaration-merging rule test with friend-specific coverage.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.fct.spec/p6.cpp`
Purpose: enforces legal `explicit` usage: only on constructors/conversion functions and only inside the class definition. Symbols/config: class `A`, out-of-class `explicit` definitions, bad `explicit void f0()`, and invalid friend `explicit A::A()`. Integration/risk/study: parser/Sema rule plus pre-C++11 extension warning for explicit conversion operators.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.inline/p1.cpp`
Purpose: C++17 inline-variable acceptance test with simple invalid appertainment cases. Symbols/config: `inline int f(); inline int n;` accepted; `inline typedef`, `inline struct S {}`, `inline struct T {} s;` separate legal/illegal forms. Integration/risk/study: parser attribute/specifier attachment check.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.inline/p5.cpp`
Purpose: tests where `inline` is forbidden: block scope variables/functions, while also allowing member inline declarations. Symbols/config: `x()` rejects block-scope inline decls; `struct X` allows member `inline void f();` and definition `h()`. Integration/risk/study: small scope-rule file with a noted FIXME for one ill-formed member redeclaration.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.stc/p1.cpp`
Purpose: rejects storage-class specifiers on explicit specializations/instantiations while warning for specialization-only `static` per standard wording. Symbols/config: templates `f/g/X::value/t1::f1`, with RUN lines toggling warning suppression. Integration/risk/study: template-declaration grammar and storage-class diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.stc/p10.cpp`
Purpose: verifies invalid uses of `mutable` on const/reference/function/non-member declarations. Symbols/config: `s0` fields `f0..f3`, nested struct, and member function. Integration/risk/study: straightforward appertainment and cv-rule enforcement.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.stc/p2.cpp`
Purpose: checks old storage-class specifiers `auto` and `register` are only valid for block objects/parameters and produce deprecation/removal diagnostics by standard mode. Symbols/config: file-scope, member-scope, parameter-scope, and local-scope uses are all exercised. Integration/risk/study: parser/Sema with standard-version-specific warnings/errors.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.stc/p9.cpp`
Purpose: ensures incomplete types are rejected when used as function arguments or returns, even through `extern` declarations. Symbols/config: forward `struct S`, `extern S a; extern S f(); extern void g(S);`, then calls in `h()`. Integration/risk/study: simple completeness checking.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p12-1y.cpp`
Purpose: dependent-name lookup regression involving `decltype(x)` where `x` comes from an `auto`-deduced lambda result. Symbols/config: template `S<T>::type`, functions `f/g`, lambdas returning `0`, and intentionally poor diagnostics noted by FIXME. Integration/risk/study: this is mainly about parser/Sema behavior around dependent `typename` requirements after auto deduction.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p2-1z.cpp`
Purpose: tests deduced return type from `if constexpr` branches, including `void` result, branch-dependent types, and lambda/variable consequences. Symbols/config: `same<T,U>` variable template, functions `a/b/c/d`, and lambdas assigned to `e/f`. Integration/risk/study: modern auto return deduction with discarded branches; risk is considering non-selected `if constexpr` returns.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p2.cpp`
Purpose: rejects `auto` in function types, casts, exception specs, template parameters, and other non-deduction contexts, while allowing trailing-return typedef forms. Symbols/config: `S`, typedefs `Fun/PFun`, `g/j`, template `C`, pointers `h/i/k`. Integration/risk/study: parser restrictions for pre-C++14 `auto` use; some cases deliberately produce two diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3-1y.cpp`
Purpose: tests `decltype(auto)` variable self-reference, required initializers, invalid declarator forms, and comparison with ordinary `auto`. Symbols/config: functions `f/g/h/i`, namespace `N`, and `p3_example` with deduced-return functions in C++14. Integration/risk/study: key distinction is that `decltype(auto)` preserves value category and cannot combine with other specifiers.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3-1z.cpp`
Purpose: class template argument deduction regression ensuring a variable with deduced class type cannot appear in its own initializer. Symbols/config: guide `A(T) -> A<T>;` and `A a = a;`. Integration/risk/study: tiny CTAD self-reference check.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3-generic-lambda-1y.cpp`
Purpose: early generic-lambda test bed for `auto` parameters, packs, member pointers, generic function pointers, and invalid `decltype(auto)` parameters. Symbols/config: many lambdas `GL1..GL4`, local `l1..l4`, struct `A`, and intentionally bad forms like `auto (*)(auto)` or `char auto::*`. Integration/risk/study: parser + deduction coverage for generic lambda parameters, with some historically rough diagnostics.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p3.cpp`
Purpose: core auto-variable deduction tests for self-reference, missing initializers, mixed declarations, storage-class confusion, dependent declarators, and weird cast/new forms. Symbols/config: functions `f/g/h`, namespace `N`, `p3example`, `PR13293`, and `fail((unknown))`. Integration/risk/study: foundational auto-deduction regression file; risk is deducing too early or accepting `auto` in non-deduced type-id positions.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p4.cpp`
Purpose: tests legal `auto` declaration contexts in C++14 (`if/switch/while/for`, range-for, `new`, lambda captures) and rejects non-static data members with `auto`. Symbols/config: `only<T>`, `f()`, `class X`, `struct S`, and parenthesized-initializer diagnostics `parens1..6`. Integration/risk/study: mixed parser/deduction coverage with C++14 feature gating.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p5-cxx14.cpp`
Purpose: tests explicit specialization syntax for variable templates declared with `auto`. Symbols/config: `A::x<N>` primary template plus explicit specializations for `1` and `2`, where `static` on specialization warns. Integration/risk/study: variable-template specialization grammar.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p5.cpp`
Purpose: rejects `auto` in non-deduced contexts like non-static data members, function parameters, casts, typedefs, enum bases, template args, aliases, and function return types in C++11. Symbols/config: struct `S`, functions `g/h/i/j`, templates `C/D/G`, and many expression-level bad casts. Integration/risk/study: comprehensive parser restrictions for pre-deduced-return `auto`.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p6.cpp`
Purpose: positive deduction tests for `auto` variable/member-pointer types plus a few intentional failures on incompatible initializers and overloaded members. Symbols/config: `only<T>`, namespace `N`, loops, struct `S`, and `PR10939`. Integration/risk/study: good study file for what exactly `auto` deduces from arrays, pointers-to-members, and overloaded function/member names.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p7-cxx14.cpp`
Purpose: contrasts `auto` vs `decltype(auto)` deduction for variables and return types, including reference preservation, initializer-list rejection, and multi-declarator conflicts. Symbols/config: aliases like `Int`, `IntLRef`, functions `f1a..f5dd`, and variable forms `x3a/x3d/...`. Integration/risk/study: this is the main semantics file for `decltype(auto)`; the key risk is losing/refusing value category in returns.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p7.cpp`
Purpose: tests multi-declarator consistency for `auto`, mixing pointers/references/functions with deduced types, and C++14 deduced return function grouping rules. Symbols/config: local variables in `f/g`, global `p/q`, namespace `DeducedReturnType`, template `h<T>`. Integration/risk/study: parser must forbid grouping when one declarator uses trailing return or deduced function return.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.auto.deduct/p2.cpp`
Purpose: C++23 test for `auto(x)` / `auto{x}` decay-copy semantics and access checking through decayed copies of `*this`. Symbols/config: `test_decay`, `cmdline_parser`, template `decay_copy`, class `A::test_access`, and post-C++17 `auto_x::Uncopyable`. Integration/risk/study: modern core-language feature test with subtle access-control consequences from decay-copy.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.class.deduct/p1.cpp`
Purpose: CTAD declaration-form test showing where deduced class template specializations require initializers and how mixed declarations can deduce inconsistently. Symbols/config: `A` with deduction guides, variables `a..g`, member `B::a`, and `extern/static` uses. Integration/risk/study: parser/Sema around placeholder class types in ordinary declarations.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.class.deduct/p2.cpp`
Purpose: rejects placeholder class template deduction in function parameter/return types, conversion-function types, template parameters, and pointer declarations. Symbols/config: template `A(T)`, variables `a..q`, `struct B`, functions `f`, and `template<A a>`. Integration/risk/study: CTAD is limited to object declarations; this file enforces those boundaries.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.decltype/p1.cpp`
Purpose: C++20 test for `decltype` on non-type template parameters, especially class NTTPs and references. Symbols/config: template `f<v,ParamT,ExprT>`, `ClassNTTP::X/Y`, and helper `TempParamObject`. Integration/risk/study: subtle core-language rule where unparenthesized NTTP names may be prvalues or lvalues depending on kind.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.elab/p1.cpp`
Purpose: rejects qualified elaborated-type declarations with nested-name-specifiers for classes/templates/enums in invalid contexts. Symbols/config: `N::A/B`, `D::A`, namespace `qualified_decl` with nested structs/templates/enums and alias uses. Integration/risk/study: parser/Sema restriction around out-of-line declarations vs references in type-id contexts.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.elab/p2-0x.cpp`
Purpose: ensures alias templates cannot be referenced with `struct` elaborated-type syntax. Symbols/config: alias templates `X` and `Id`, template `Y<F>` using `struct F<int>` and `struct Y<F>::template U<char>`. Integration/risk/study: elaborated-type lookup must distinguish aliases from actual tag types, including dependent aliases.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.elab/p3.cpp`
Purpose: tests tag-kind mismatch diagnostics (`class` vs `struct` vs `union` vs `enum`) for ordinary and dependent/nested types. Symbols/config: `A`, enum `E`, template `B<T>::Member`, and template `C<T>::foo` drive both direct and instantiated errors. Integration/risk/study: useful for understanding Clang’s tag-compatibility diagnostics in templates.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.elab/p4.cpp`
Purpose: rejects elaborated enum specifiers in friend declarations. Symbols/config: enum `E`, template `A<T>::F`, structs `B/C/D`, and both `enum` / `enum class` forms. Integration/risk/study: parser/Sema nuance with clear fix-it notes to remove `enum`.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.simple/p4-cxx0x.cpp`
Purpose: decltype rule test for expressions, member access, references/value categories, and overloaded-function ambiguity. Symbols/config: `is_same`, `foo`, `A`, `a`, `f0`, and a sequence of `static_assert`s ending with failing `decltype(f0)`. Integration/risk/study: foundational decltype semantics; value-category preservation is the main study note.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.type.simple/p5-cxx0x.cpp`
Purpose: stresses `decltype` interactions with deleted/private destructors, SFINAE, overloaded comma operators, incomplete types, and libc++-style detection idioms. Symbols/config: `std_example`, `PD/DD`, `A`, `libcxx_example::swappable`, `RequireCompleteType`, `Overload`. Integration/risk/study: one of the more subtle decltype files; risks are requiring completeness or destructor accessibility at the wrong stage.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/p3-0x.cpp`
Purpose: rejects defining types inline in forbidden type-specifier positions such as range-for declarations, casts, exceptions, `alignas`, `sizeof`, and `typeid`. Symbols/config: alias `X`, class `K`, local struct definitions `S/T/U/V/W/X/Y/Z`, and `Ex/Aa/So/Ao/Ti`. Integration/risk/study: parser robustness and grammar conformance.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.typedef/p2-0x.cpp`
Purpose: large test for alias declarations: redeclaration compatibility, illegal type-ids, syntax restrictions, VLA aliases, function-scope behavior, shadowing, access control, and tag-name interactions. Symbols/config: namespaces `RedeclAliasTypedef`, `IllegalTypeIds`, `IllegalSyntax`, `VariableLengthArrays`, `LookupFilter`, `InFunctions`, `ClassNameRedecl`, `CtorDtorName`, `TagName`, `StdExample`, `Access`, `VoidArg`. Integration/risk/study: primary alias-declaration conformance file; many cases are parser+Sema hybrids.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.typedef/p3.cpp`
Purpose: verifies typedef redefinition is allowed only for the same type. Symbols/config: `typedef int I; typedef I2 I;` then conflicting `typedef char I;`. Integration/risk/study: simple declaration-merging regression.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.typedef/p4.cpp`
Purpose: tests typedefs that name nested/anonymous structs and later conflicting/self-referential redefinitions inside a class. Symbols/config: `S::A/B/C/D`. Integration/risk/study: class-scope typedef/tag interaction coverage.

## `sources/llvm-project/clang/test/CXX/dcl.dcl/p4-0x.cpp`
Purpose: C++11 static_assert semantics test with explicit conversion operators and message literal parsing. Symbols/config: structs `S/T/U`, several `static_assert`s including ambiguous conversion in `U()`, plus a multiline message with raw and wide string pieces. Integration/risk/study: semantic + parser diagnostics, including unevaluated-string warnings.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.decl.general/p4-20.cpp`
Purpose: C++20 trailing `requires` placement test. Symbols/config: invalid non-template `f1`, valid templated `f2`, misordered `f3`, invalid function-pointer/new-expression uses, and `GH61748` friend/member/lambda cases. Integration/risk/study: parser/Sema boundary for requires-clauses and when a declaration is “templated enough”.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.decomp/p2.cpp`
Purpose: structured-binding test for array decomposition by copy/reference and element-count mismatch diagnostics. Symbols/config: arrays of `int` and non-copyable `X`, bindings `a..c`, `r0..r2`, and `static_assert`s on addresses/types. Integration/risk/study: study how array decomposition copies vs binds references and how declared names must exactly match extent.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.decomp/p3.cpp`
Purpose: exhaustive tuple-like structured-binding test covering missing `tuple_size/get/tuple_element`, member-vs-ADL `get`, reference categories, constant evaluation, and ambiguous base lookup. Symbols/config: types `A..E`, `wrap`, `constant::Q`, `InvalidMemberGet`, `ValidMemberGet`, `Derived`, `UsingGet`. Integration/risk/study: one of the central structured-binding semantic files; risks include choosing member `get` incorrectly, wrong referenced types, or lifetime issues in constexpr bindings.

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.decomp/p4.cpp`
Purpose: structured-binding test for class-member decomposition restrictions: non-public members, anonymous members, multiple base subobjects, binding types, bit-fields, constexpr bindings, and protected/private-base access. Symbols/config: namespaces `NonPublicMembers`, `AnonymousMember`, `MultipleClasses`, `BindingTypes`, `Bitfield`, `Constexpr`, `p0969r0`. Integration/risk/study: crucial decomposition-access-control coverage; bit-field binding and virtual-base ambiguity are the sharp edges.
