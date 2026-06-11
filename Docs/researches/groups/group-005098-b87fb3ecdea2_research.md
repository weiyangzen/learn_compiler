## `sources/llvm-project/clang/test/CXX/special/class.copy/p23-cxx11.cpp`
- Purpose: negative `-verify` test for C++11 defaulted copy/move assignment deletion rules from `[class.copy] p23`; runs with `-Wno-defaulted-function-deleted` to focus on primary diagnostics.
- Key symbols: helper templates `CopyAssign`, `MoveAssign`, `MoveOrCopyAssign` instantiate many record shapes (`A*`..`E*`, `PR13381`, `Mutable`) covering unions with non-trivial variant members, const/reference members, ambiguous/deleted/inaccessible subobject assignment, and base-class propagation. Integration role is semantic diagnostics coverage for implicit deletion and overload-resolution fallbacks; risk/study: subtle cases are deleted move vs suppressed move causing copy fallback, plus exact note wording on fields/bases.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p25-0x.cpp`
- Purpose: positive static-assert test for trivial assignment classification across C++11, ABI-compat mode 14, and C++2b deducing-`this`; no diagnostics expected.
- Key symbols: `trivially_assignable_check`, `__has_trivial_assign`, `__is_trivially_assignable`, macro `EXPLICIT_PARAMETER`, and many probe types (`NonConstCopy`, `TNT`, `DerivedFromRefQualifier`, `TemplateAssignNoMove*`, `TrivialityDependsOnImplicitDeletion::*`). Dependencies are Clang builtins and ABI mode switches; risk/study: DR2171 behavior split, ref-qualified assignment selection, and implicit deletion changing whether move triviality is observed.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p28-cxx11.cpp`
- Purpose: C++11-only regression test that defaulted move assignment performs overload resolution and can select a templated base `operator=` rather than a canonical move/copy assignment.
- Key symbols: base `A` with templated forwarding `operator=`, derived `B` with defaulted move assignment defined out-of-line, and an expected error from `T::error` when the template is chosen. Integration role is semantic selection of synthesized assignment bodies; risk/study: this guards against assuming only special-member candidates participate.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p3-cxx11.cpp`
- Purpose: `-verify` test for move construction in returns and throws when copy constructor is inaccessible or deleted, across C++11/20/23 with exceptions enabled.
- Key symbols: `class X` with private copy and public move, `return_by_move`, `throw_move_only`, and `PR10142::X` with deleted copy used in direct and templated throw sites. Integration role is copy-elision / move-selection semantic coverage in exception and return paths; risk/study: thrown lvalues still need copyability in some cases, and template instantiation notes must point at the right specialization.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p3.cpp`
- Purpose: LLVM IR / `FileCheck` test for overload selection when passing derived temporaries to `f(X<int>)`, ensuring correct converting-constructor chain.
- Key symbols: template `X` with default, converting-template, and copy constructors; derived `Y : X<int>` and `Z : X<float>`; `main` checks emitted constructor calls. Integration role is codegen validation of copy/conversion sequencing; risk/study: constructor ranking between copy and templated converting ctor is ABI-visible in emitted calls.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p8-cxx11.cpp`
- Purpose: no-diagnostics C++11 test for the form of implicitly-declared copy constructors (`const X&` vs `X&`) depending on subobject copy constructors.
- Key symbols: `ConstCopy`, `NonConstCopy`, deleted and implicitly deleted variants, aggregate cases `A`..`G`, and friend declarations inside `Test` that only parse if the inferred constructor signature is correct. Integration role is semantic construction of implicit copy ctor types; risk/study: virtual bases, deleted members, and move-only members all affect whether copy becomes non-const.

## `sources/llvm-project/clang/test/CXX/special/class.copy/p9.cpp`
- Purpose: negative test that classes whose implicit copy ctor is `X(X&)` cannot be copy-constructed from `const` objects.
- Key symbols: `ImplicitNonConstCopy1`..`4` derived from or containing `NonConstCopy`, plus `test_non_const_copy` functional-style cast checks. Integration role is overload candidate construction for implicitly declared ctors; risk/study: arrays and virtual inheritance must still force non-const copy signatures.

## `sources/llvm-project/clang/test/CXX/special/class.ctor/p1.cpp`
- Purpose: parser test for constructor declarator syntax, especially parenthesized declarators, template-id constructors, and invalid extra qualification.
- Key symbols: `X0`, template `X1`, out-of-line definitions like `(X0::X0)(int)`, and invalid `X2::X2()` / `X3::X3(T1())`. Integration role is declarator parsing, not runtime semantics; risk/study: old parser ambiguities around constructor names vs ordinary member functions are explicitly pinned down.

## `sources/llvm-project/clang/test/CXX/special/class.ctor/p4-0x.cpp`
- Purpose: simple C++11 `-verify` test that constructors cannot have ref-qualifiers.
- Key symbols: `X() &` and `X(int) &&` with expected errors. Integration role is syntax/semantic enforcement of constructor declaration rules; risk/study: parallels destructor ref-qualifier tests elsewhere.

## `sources/llvm-project/clang/test/CXX/special/class.ctor/p5-0x.cpp`
- Purpose: broad C++11 test of when defaulted default constructors are implicitly deleted and when default constructors are trivial.
- Key symbols: many probe classes/unions (`Deleted1a`..`Deleted7h`, `NotDeleted*`, `NonTrivialDefCtor*`, `PR14558::A`) plus builtin `__has_trivial_constructor` checks. Dependencies are default member initializers, accessibility, destructor availability, virtual bases/functions, and union-like rules; risk/study: this file mixes deletion and triviality, so regressions can come from either semantic path or diagnostic-note wording.

## `sources/llvm-project/clang/test/CXX/special/class.ctor/p6-0x.cpp`
- Purpose: C++11 constexpr-default-constructor test, including inherited constructors and union/default-member-initializer corner cases.
- Key symbols: `NonConstexpr*`, `Constexpr*`, `UnionCtors::*`, and `PR48763` inherited-ctor scenarios with static asserts and friend redeclaration checks. Integration role is constexpr-ness of implicitly declared/defaulted ctors rather than just accept/reject construction; risk/study: literal-type rules, virtual bases, and inherited default constructors interact in non-obvious ways.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p10-0x.cpp`
- Purpose: negative test for pseudo-destructor expressions using `decltype(...)` in both class and scalar cases.
- Key symbols: template `b`, function `a`, object expressions `x`, `y`, `i`, `pi`, and expected errors for mismatched destroyed type / pointer-vs-dot syntax / bad `decltype` forms. Integration role is semantic checking of pseudo-destructor syntax and type matching; risk/study: `decltype(*x)` produces reference types, which is the core trap under test.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p2-0x.cpp`
- Purpose: C++11 syntax rule test that destructors cannot have ref-qualifiers.
- Key symbols: `~X() &` and `~Y() &&` with expected diagnostics. Integration role is parser/semantic rule parity with constructor restrictions; risk/study: very small but important grammar guard.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p2.cpp`
- Purpose: no-diagnostics regression that explicit destructor calls on `const A*` are accepted.
- Key symbols: `A::~A()` declaration and `x->~A();` in `a`. Integration role is basic destructor-call semantic acceptance for cv-qualified object expressions; risk/study: pins PR5548.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p3-0x.cpp`
- Purpose: LLVM IR / `FileCheck` test for inferred destructor exception specifications and resulting EH codegen in C++11.
- Key symbols: types `A`..`I`, templates `TA`..`TVC`, destructors with `throw(int)` / `noexcept(false)` / implicit specs, and block functions `foo`, `tfoo`, `tinst`, `tsw`. Integration role is emitted `invoke` vs `call`, `__cxa_call_unexpected`, and function attributes; risk/study: member/base destructor specs propagate into synthesized dtors and affect ABI/codegen.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p3.cpp`
- Purpose: diagnostic test that destructor declaration and out-of-line definition exception specs are matched before implicit adjustment.
- Key symbols: `DR1492::A`, `B`, and templated `C<T>`, with warnings for spec mismatch after adjustment and an error for template mismatch. Integration role is declaration matching rather than EH runtime behavior; risk/study: distinguishes “previously declared with implicit/explicit exception specification” from outright non-matching templates.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p5-0x.cpp`
- Purpose: negative C++11 test for implicitly deleted defaulted destructors.
- Key symbols: `NonTrivDtor`, `DeletedDtor`, `InaccessibleDtor`, probe groups `A*`..`D*`, especially virtual-dtor deallocation lookup cases (`D1`..`D6`). Integration role is semantic deletion logic for destructors including operator-delete lookup at virtual dtor definition; risk/study: deallocation-function ambiguity/accessibility is easy to miss because it is specific to virtual destructors.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p5-implicit.cpp`
- Purpose: AST-dump regression test for implicit destructor properties on inherited/deleted/non-trivial cases.
- Key symbols: `A`, `B`, `C`, `D`, `E`, union `U`, and `FileCheck` patterns like `needs_overload_resolution`, `defaulted_is_deleted`, `non_trivial`. Integration role is internal AST property validation rather than front-end diagnostics; risk/study: catches semantic-state regressions that may not surface in ordinary compile tests.

## `sources/llvm-project/clang/test/CXX/special/class.dtor/p9.cpp`
- Purpose: cross-ABI diagnostic test for operator-delete lookup for virtual destructors in C++98 and C++11.
- Key symbols: namespaces `test0`..`test3`, classes with inherited/protected/usual/non-usual `operator delete`, and differing expectations for pre-C++11 vs C++11 deleted virtual dtors. Integration role is destructor-definition-time deallocation lookup and override validity; risk/study: Itanium vs MS ABI differences and sized-delete treatment are explicit coverage points.

## `sources/llvm-project/clang/test/CXX/special/class.free/p1.cpp`
- Purpose: negative test that class `operator new` / `operator new[]` are static-like and cannot use `this`.
- Key symbols: `A::operator new(size_t)` and `operator new[](size_t)` returning `this` with expected errors. Integration role is semantic treatment of allocation functions as non-instance members; risk/study: very targeted parser/semantics check.

## `sources/llvm-project/clang/test/CXX/special/class.free/p6.cpp`
- Purpose: negative test mirroring `class.free/p1.cpp` for `operator delete` / `operator delete[]`.
- Key symbols: `A::operator delete(void*)` and `operator delete[](void*)` attempting `(void)this`. Integration role is semantic enforcement that deallocation functions also lack an implicit object parameter; risk/study: symmetry with allocation-function rules.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/elsewhere.cpp`
- Purpose: diagnostics for constructor inheritance rules that live outside `[class.inhctor]` wording proper, mainly `using`-declaration placement and direct-base requirements.
- Key symbols: `using B1::B1` at namespace scope, duplicate `using` in `I1`, dependent bases in templates `B`..`F`, and recursive delegating ctor in `G<T>`. Integration role is name lookup and class-member `using` validation; risk/study: dependent direct-base checks produce delayed template diagnostics.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p1.cpp`
- Purpose: inherited-constructor overload-resolution test after P0136R1 wording changes.
- Key symbols: highly overloaded `A` constructors, derived `B` with `using A::A`, many object initializations `a0`..`b9`, and `PR15755` variadic-template inheritance chain `X`->`Y`->`Z`. Integration role is ambiguity/deletion behavior for inherited ctor sets; risk/study: default arguments and ellipsis create many same-signature collisions.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p2.cpp`
- Purpose: verifies that inherited constructors preserve `constexpr` and `explicit` characteristics and interact correctly with local overloads/template constructors.
- Key symbols: tag types `X<0>`..`X<3>`, base `A`, derived `B`, `BothNonLiteral`, `BothNonConstexpr`, `ConstexprEval3`, and `UsingTemplateCtors`. Integration role is constructor property propagation and hiding/overload resolution; risk/study: inherited constructors can be selected yet fail constexpr requirements because other bases are non-constexpr or non-literal.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p3.cpp`
- Purpose: further inherited-constructor behavior for conversions, friendship, and template-base chains.
- Key symbols: `B1`/`D1`, explicit `B2`/`D2`, pointer ctor `B3`/`D3`, template hierarchies `T1`..`T4`, and invalid friend declarations befriending targets of `using`. Integration role is interaction between inherited ctors and ordinary language rules like friend syntax and copy-initialization; risk/study: constructors introduced only by `using` are not ordinary declared members for friendship.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p4.cpp`
- Purpose: access-control and deletion propagation test for inherited constructors.
- Key symbols: base `A` with public/protected/private ctors, derived `B` and `FA`, deleted base `G` inherited into `H`, and `DRnnnn::A/B` ambiguity case. Integration role is access and deletedness mapping from base ctor to inherited ctor; risk/study: same-signature inherited constructors can be deleted/ambiguous independent of the base declaration being otherwise valid.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p7.cpp`
- Purpose: tests ambiguity and preference when multiple bases or derived templates provide matching constructors.
- Key symbols: `D1` vs `D2` over `B1`/`B2`, template `B4`, and `D6`/`D7` mixing inherited ctors with derived function templates. Integration role is overload resolution among inherited constructors from different bases and derived overloads; risk/study: “derived class ctor beats base ctor” is explicitly guarded.

## `sources/llvm-project/clang/test/CXX/special/class.inhctor/p8.cpp`
- Purpose: verifies forwarding/preservation of value category through inherited constructors and rejects out-of-class definitions of inherited constructors.
- Key symbols: `A` with lvalue/rvalue overloads, derived `B`, templated `C`/`D`, `static_assert` on `rval` and `v`, and invalid `template<typename T> constexpr D::D(T)` definition. Integration role is semantic modeling of inherited constructors as synthesized declarations, not definable members; risk/study: rvalue-vs-lvalue forwarding is the observable behavior.

## `sources/llvm-project/clang/test/CXX/special/class.init/class.base.init/p8-0x.cpp`
- Purpose: C++11 initialization test for required explicit initialization of reference members and single-active-member rules for unions.
- Key symbols: `S` with references `a`, `b`, anonymous union member `k`, union `U` with conflicting default member initializers, and `VariantMembers` regression. Integration role is constructor/member-initializer semantic checking; risk/study: variant members intentionally do not gain implicit initialization from default member initializers.

## `sources/llvm-project/clang/test/CXX/special/class.init/class.base.init/p9-0x.cpp`
- Purpose: LLVM IR / `FileCheck` test for default member initializers, `this` in member initializers, and initialization order in globals.
- Key symbols: `S` with `n` and `m = 2 * n`, nested `S::T` with `that = this`, template `U<T>` with `r = &q`, `q = 42`, `p = this`, and globals `a`..`e`. Integration role is constant initialization/codegen correctness; risk/study: member-initializer dependency order is observable in emitted global initializers.

## `sources/llvm-project/clang/test/CXX/special/class.init/class.inhctor.init/p1.cpp`
- Purpose: standard-example-heavy test for initialization semantics of inherited constructors, especially default member initialization and virtual-base handling.
- Key symbols: `std_example::D1/D2`, `W/X/Y/Z`, `Log<T>`, `vbase::*`, `constexpr_init_order::*`, and `default_args::Base/Derived`. Integration role is synthesized inherited constructor bodies and their implied initialization order/deletion; risk/study: virtual-base default construction and constant-evaluation ordering are the most fragile cases.

## `sources/llvm-project/clang/test/CXX/special/class.init/class.inhctor.init/p2.cpp`
- Purpose: checks ambiguity when the same constructor is inherited through multiple base subobjects versus virtual-base sharing.
- Key symbols: `A`, `B`, `C1/C2`, `D1`, `V1/V2`, `D2`, and `M/N/O/P`. Integration role is constructor inheritance across multiple inheritance graphs; risk/study: identical inherited paths are ill-formed for non-virtual duplicates but valid when the relevant base is virtual.

## `sources/llvm-project/clang/test/CXX/special/class.temporary/p1.cpp`
- Purpose: verifies that temporary materialization for passing arguments still respects deleted/private copy constructors, except in unevaluated contexts.
- Key symbols: `test0::A`, `test1::A`, `foo(...)`, and `test2::meta`/`sizeof(meta(a))`. Integration role is copy construction for by-value parameter passing and unevaluated-context suppression; risk/study: differentiates semantic checks that should not fire under `sizeof`.

## `sources/llvm-project/clang/test/CXX/special/class.temporary/p6.cpp`
- Purpose: large lifetime-extension/codegen test, including C++23 `P2718R0` range-for temporary lifetime changes.
- Key symbols: `dtor`, `ctor`, many lifetime-extension forms (`ref_binding`, casts, member access, conditional/comma), lambda init-captures, `check_dr1815`, and extensive `P2718R0` namespaces for dependent contexts, default args, default init, and standard examples. Integration role is IR placement of destructors and changed lifetime rules in range-for initializers; risk/study: this is highly ABI/codegen-sensitive and encodes several known UB vs newly-extended-lifetime distinctions.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.ambig/p1-0x.cpp`
- Purpose: parser ambiguity test for C++11 statement/declaration forms involving functional casts, postfix operators, arrays, and initializer lists.
- Key symbols: `T(a)->m`, `T(a)++`, `T(a,5)<<c`, declarations `T(*d)(int)`, `T(e)[5]`, `T(f) = {1, 2}`, and corresponding `decltype(T())` forms. Integration role is disambiguation between expressions and declarations; risk/study: `T(*g)(double(3))` forces the parser down the declaration path and then diagnoses a bad initializer.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.dcl/p3-0x.cpp`
- Purpose: C++11 goto-across-initialization test, including non-trivial destructor barriers and a type with custom assignment.
- Key symbols: regression `test_ptr10034`, `Y` with destructor, `test_Y` with jumps past `Y` and nested block labels, and `Z` in `test_Z`. Integration role is control-flow restrictions around automatic objects; risk/study: in C++11 the `Z` case is no longer blocked merely by non-POD-ness, unlike older mode.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.dcl/p3.cpp`
- Purpose: same core goto/across-initialization coverage as the `-0x` variant, but with mode-dependent expectations for C++98 vs C++11.
- Key symbols: `test_ptr10034`, `test_Y`, and `test_Z` with preprocessor-guarded diagnostics. Integration role is historical language-mode behavior for jump restrictions; risk/study: the file explicitly documents the old “non-POD variable” rule.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.iter/stmt.ranged/p1.cpp`
- Purpose: comprehensive range-for semantic test across C++11/14/17, including member lookup, ADL `begin/end`, iterator operations, incomplete types, storage-class restrictions, and P0962R1 behavior.
- Key symbols: namespace `X` with multiple `begin/end` candidates, many local probe structs (`VoidBegin`, `Differ`, `NoIncr`, `NoNotEq`, `NoDeref`, `NoCopy`), templates `h`/`i`, ADL cases `NS`, and `p0962r1::*`. Integration role is front-end desugaring of range-for and lookup rules; risk/study: this file covers many independent failure modes, so a regression may only affect one of begin/end lookup, iterator validity, or loop-variable rules.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.label/p1.cpp`
- Purpose: basic label/switch diagnostics test.
- Key symbols: duplicate `label1`, undeclared `label2`, and duplicate `default` in `switch`. Integration role is statement-scope symbol management and switch-label validation; risk/study: intentionally minimal parser/semantic sanity checks.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.return/p6.cpp`
- Purpose: C++26 diagnostic test for returning references bound to temporaries, including `auto&&` and conversion-created temporaries.
- Key symbols: `f1`, `f2`, `id`, `f3`, unevaluated lambda in `decltype`, and convertibility static asserts. Integration role is new/later return-lifetime diagnostics rather than type system basics; risk/study: `f3` documents a still-accepted probably-buggy forwarding case.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.select/p3.cpp`
- Purpose: scope and extension-warning test for `if`/`switch` init-statements and redefinitions in selection statements.
- Key symbols: `g`, `h`, `ifInitStatement`, `switchInitStatement`, and invalid `while` init-statement attempts. Integration role is statement-scope management and language-extension diagnostics across pre/post-C++17 modes; risk/study: `while` init syntax is intentionally rejected and the comments note poor current diagnostics.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.select/stmt.if/p2.cpp`
- Purpose: broad `if constexpr` semantic test, including constant-expression requirements, discarded statements, jump legality, lambda/template instantiation behavior, and several regressions.
- Key symbols: `ccce`, `generic_lambda`, `potentially_discarded_branch_target`, `GH140449`, `GH146063`, `GH153884`, plus an `#ifdef UNDEFINED` branch about ODR use. Integration role is constexpr-if branch discard semantics and diagnostic quality; risk/study: discarded statements still participate in some template/lambda deduction paths, which is the central subtlety.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.select/stmt.if/p4.cpp`
- Purpose: C++23 `if consteval` syntax and semantics test.
- Key symbols: syntax errors for parenthesized forms, constexpr lambdas returning different branches, jump restrictions (`test_consteval_jumps`, `test_consteval_switch`), consteval-vs-constexpr calls in `g`/`h`, warning cases in immediate contexts, and template transformation checks. Integration role is parser + semantic model for `if consteval`; risk/study: branch-controlled-statement jump barriers mirror `constexpr if` but are distinct and easy to mishandle.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.select/stmt.switch/p2-0x.cpp`
- Purpose: no-diagnostics C++11 test for user-defined conversions in `switch` conditions and `case` labels.
- Key symbols: `Value`, enum `E`, `Alt`, `constexpr short s = Alt()`, and two `switch` forms including init-statement. Integration role is constant-expression conversion handling in switch statements; risk/study: mixed enum/integer converted case labels are accepted here, with comments noting missing warnings.

## `sources/llvm-project/clang/test/CXX/stmt.stmt/stmt.select/stmt.switch/p4.cpp`
- Purpose: C++20 diagnostic that falling into a case label across initialized variables is invalid, even with `[[likely]]`.
- Key symbols: `Func`, `[[likely]] case 0`, `int i = 3`, and `case 2`. Integration role is switch jump-over-initialization checking; risk/study: attribute presence should not alter control-flow legality.

## `sources/llvm-project/clang/test/CXX/temp/concept/p4.cpp`
- Purpose: tiny C++20 concepts test that a concept definition cannot itself have associated constraints.
- Key symbols: `template<typename T> requires true concept C = true;`. Integration role is parser/semantic enforcement for concept declarations; risk/study: guards a niche but grammar-critical rule.

## `sources/llvm-project/clang/test/CXX/temp/p3.cpp`
- Purpose: negative parsing/semantic test for malformed template declarations that attempt to declare multiple entities or combine definitions incorrectly.
- Key symbols: `S<T>::a, S<T>::b` out-of-line declaration, malformed `A`, `B`, `C`, and member templates `D::x` / `D::g,y`. Integration role is template declaration syntax enforcement; risk/study: many errors are about “single entity” rules, not template semantics per se.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p1-11.cpp`
- Purpose: C++11 non-type template argument test for `nullptr`, object/function/member pointers, thread-local references, and constant-expression validity.
- Key symbols: templates `IP`, `IR`, `PM`, `PMF`, `NP`, helpers `get_nullptr`, `np`, `nonconst_np`, `tl`, and many accepted/rejected instantiations. Integration role is constant-expression evaluation and conversion rules for NTTPs; risk/study: distinguishes raw `0` from typed null pointer/member pointer constants.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p1-cxx20.cpp`
- Purpose: C++20 positive test for class-type NTTPs and CTAD in template arguments.
- Key symbols: `CTAD::A`, alias `DeducedA`, `B<const char[N]>`, and `str<"hello world">()`. Integration role is modern NTTP support with deduced class template arguments; risk/study: type identity of deduced NTTP objects is the main observable.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p1.cpp`
- Purpose: large multi-standard NTTP test for addresses, references, functions, null pointer constants, linkage, local objects, arrays, thread-local objects, and mode-dependent diagnostics.
- Key symbols: namespaces `non_type_tmpl_param`, `addr_of_obj_or_func`, `bad_args`, and C++11-only lambda default-arg case. Integration role is core NTTP acceptance and conversion semantics before and after C++17 converted constant expressions; risk/study: many diagnostics intentionally differ across standards, especially for linkage and address-taking requirements.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.nontype/p5.cpp`
- Purpose: tests conversions applied to non-type template arguments for integral, pointer, reference, function, and member-pointer parameters across standards.
- Key symbols: namespaces `integral_parameters`, `pointer_to_object_parameters`, `reference_parameters`, `pointer_to_function`, `reference_to_function`, `pointer_to_member_function`, `pointer_to_member_data`. Integration role is exact conversion-rule enforcement during NTTP substitution; risk/study: reference-parameter cases intentionally allow cv-qualification asymmetry but no other conversions.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.template/p3-0x.cpp`
- Purpose: C++11 template-template-argument compatibility and undefined-template-instantiation test, including parameter-pack matching.
- Key symbols: `eval<TT<T1, Rest...>>`, templates `A`..`E`, parameter-pack templates `X0`/`X1` and their candidate arguments, plus undefined `X2`/`X4`. Integration role is template-template parameter matching, deduction, and specialization recognition; risk/study: value-parameter kind mismatches surface as converted-constant-expression or narrowing errors.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.template/p3-2a.cpp`
- Purpose: C++20 template-template-argument constraints test.
- Key symbols: concepts `C`, `D`, `F`, wrappers `S1`..`S5`, constrained templates `X`, `Y`, `W`, alias template `N`, and `GH57410` constrained TT parameter failures. Integration role is comparing constraint strength/equivalence on template-template arguments; risk/study: “more constrained than template template parameter” is the key failure mode.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.type/p2-cxx0x.cpp`
- Purpose: positive C++11 test that formerly restricted local/unnamed types now work as template type arguments and function template arguments.
- Key symbols: local `struct A`, unnamed enum constant `e1`, local typedef `B`, `X<A>`, `X<B>`, and calls `f(e1)`, `f(unnamed_obj)`, `f(b)`. Integration role is modernized type-argument acceptance; risk/study: mainly historical compatibility coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.arg/temp.arg.type/p2.cpp`
- Purpose: diagnostics for invalid type template arguments / instantiations involving function types, unnamed types, and VLAs in deduction.
- Key symbols: `A<function>`, `B<function>`, `f0`, `N0::f0/f1`, unnamed enums `e`, `e1`..`e3`, and partial specialization `X<T*>`. Integration role is substitution failures and warnings around unnamed types as template args in older modes; risk/study: VLA and unnamed-type diagnostics are intentionally different by standard version.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.atomic/constrant-satisfaction-conversions.cpp`
- Purpose: C++20 constraint checking test that atomic constraints must already be `bool`, not merely convertible-to-bool.
- Key symbols: concepts `C`, `C2`, struct `S` with `operator bool`, constrained overloads `f`..`f4`, variable templates `Nullptr`, `Struct`, and `static_assert`s. Integration role is constraint normalization/satisfaction semantics; risk/study: this forbids user-defined conversion participation inside atomic constraints.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/function-templates.cpp`
- Purpose: constrained function template overload-resolution test with both boolean constraints and ill-formed substituted expressions.
- Key symbols: helper traits `is_ptr_v`, `is_same_v`, constrained `dereference`, `foo`, `bar`, and probe type `A`. Integration role is diagnosing unsatisfied or ill-formed constraints as candidate rejection rather than hard errors at call sites; risk/study: note text distinguishes false evaluation from ill-formed substitution.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/non-function-templates.cpp`
- Purpose: constrained class/variable/alias/member template instantiation test with satisfaction diagnostics and delayed instantiation.
- Key symbols: constrained `A`, variable templates `SizeDiff`, `SumSizes`, concept `IsBig`, alias `BigPtr`, constrained `S`, nested `AA::B/b/getB`, `B<T>::type`, `C`, `D`, and `DelayedInst::AAA`. Integration role is non-function template constraint checking and when failures are triggered; risk/study: delayed instantiation of constrained members is explicitly guarded.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.constr/partial-specializations.cpp`
- Purpose: constrained partial-specialization matching for class and variable templates, including invalid atomic constraints and duplicate specialization forms.
- Key symbols: `class_templates::is_same`, `B<T*>` / `B<T**>`, `same_as`, and analogous variable-template namespace. Integration role is constraint satisfaction during partial ordering and specialization selection; risk/study: this mixes true specialization ordering with hard errors from malformed constraint expressions.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/class-template-decl.cpp`
- Purpose: redeclaration matching test for constrained class templates and members.
- Key symbols: `nodiag::A/B`, `diag::A`..`E`, `AA::A`, and dependent nested template `TA<N>::A/B`. Integration role is determining when requires-clauses/type-constraints are considered the same declaration; risk/study: equivalent-looking but syntactically different constraints can still be rejected here.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/func-template-decl.cpp`
- Purpose: out-of-line declaration/definition matching test for constrained function templates.
- Key symbols: `diag::orig::A/B/C`, `AA::A`, and `TA<N>::A`. Integration role is namespace/member lookup plus constrained redeclaration equivalence; risk/study: an out-of-line definition without the matching requires-clause is treated as a different declaration.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/p3.cpp`
- Purpose: small constraint-declaration test showing ordering of failure reasons on a function template with both a false concept and an invalid dependent concept.
- Key symbols: `X<T>`, concepts `Invalid`, `False`, `True`, constrained `g2`, and `decltype(g2<int>())`. Integration role is candidate rejection ordering for constrained functions; risk/study: false top-level constraints suppress deeper invalid concept issues.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/p4.cpp`
- Purpose: constrained member-template redeclaration/specialization test inside a class template.
- Key symbols: concept `D`, `A<T>::f/g`, nested templates `B/C`, and variable templates `x/y`, with many primary/specialization/out-of-line forms. Integration role is how constraints participate in member specializations and out-of-line declarations; risk/study: comments mark several FIXME cases Clang still rejects even though they should be accepted.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.decl/var-template-decl.cpp`
- Purpose: redeclaration matching for constrained variable templates.
- Key symbols: `nodiag::B::A` and `diag::B::A` with matching vs inverted requires clauses. Integration role is the variable-template analogue of the function/class tests; risk/study: even simple boolean negation changes declaration identity.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.normal/p1.cpp`
- Purpose: normalization and equivalence test for concepts/constraints in partial specializations and overload sets, including substitution failures inside concept arguments.
- Key symbols: `True/Foo/Bar/S`, `True2/Foo2/Bar2/S2`, pack-based `type_pack` / `template_pack` / `non_type_pack`, and `PR47174` overload ambiguity/deleted function cases. Integration role is constraint normalization and subsumption; risk/study: failed substitution inside concept arguments is not SFINAE during normalization.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/class-template-partial-specializations.cpp`
- Purpose: ordering/subsumption test for constrained class template partial specializations.
- Key symbols: templates `A`..`I`, concepts `C1`, `C2`, nested template `S::F`, and parameter-mapping-sensitive `I<T,U>`. Integration role is partial ordering under concepts and detection of non-specializing partials; risk/study: identical-looking atomic constraints only subsume if parameter mappings line up.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/function-templates.cpp`
- Purpose: constrained function overload ordering and ambiguity test.
- Key symbols: overload sets `a`..`g`, concepts `C1`..`C4`, `BiggerThan`, `BiggerThanInt`, and regression `h(X<0>{})`. Integration role is subsumption-based overload resolution among constrained function templates; risk/study: similar but non-equivalent constraint expressions remain ambiguous.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/non-template-functions.cpp`
- Purpose: no-diagnostics regression for ordering between constrained non-template member functions within a class template specialization.
- Key symbols: `PR56154::C0/C0x/C00`, `A<N1,N2>::f`, and static overload `g`. Integration role is requires-clause ordering for ordinary functions after template substitution into the enclosing class; risk/study: ensures the more constrained overload wins and pointer-to-function type reflects that.

## `sources/llvm-project/clang/test/CXX/temp/temp.constr/temp.constr.order/var-template-partial-specializations.cpp`
- Purpose: constrained variable-template partial specialization ordering and non-specializing-definition diagnostics.
- Key symbols: variable templates `a`..`f`, concepts `C1`, `C2`, and nested `S<I>::f`. Integration role is variable-template analogue of constrained class/function ordering; risk/study: partials that do not specialize any argument are rejected even if constraints differ.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/p3.cpp`
- Purpose: alias-template declaration restrictions test.
- Key symbols: alias template `A`, attempted partial specialization, explicit specialization, explicit instantiation, and malformed alias redeclaration. Integration role is enforcing that alias templates cannot be specialized or instantiated like class/function templates; risk/study: all failures are structural language rules.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.alias/p1.cpp`
- Purpose: positive baseline for alias templates.
- Key symbols: `template<typename T> using U = T;`, uses as template-name in variable, function parameter, and nested alias composition. Integration role is basic parser/semantic acceptance; risk/study: minimal canonicalization smoke test.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.alias/p2.cpp`
- Purpose: alias-template equivalence/redefinition test and standard example about matching template-template parameters after alias substitution.
- Key symbols: `U`, `Fst`, `Snd`, `StdExample::vector`, alias `Vec`, overloaded `process`, template-template functions `f` and `g`. Integration role is alias expansion during declaration matching and TT-parameter matching; risk/study: `Vec<T>` and `vector<T, Alloc<T>>` are semantically identical for redefinition purposes.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.alias/p3.cpp`
- Purpose: alias-template instantiation behavior and recursive alias edge case.
- Key symbols: incomplete `A<T>`, alias `B = typename A<T>::U`, subsequent `A<T>::U = B<T>`, variadic `f(U<T>... )`, and self-referential `using U = U<T>`. Integration role is alias instantiation timing and recursion handling; risk/study: the standard example is rejected here because `A<T>::U` is unavailable at alias declaration time.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/p6.cpp`
- Purpose: member class-template partial specialization test, including out-of-line definitions, conflicts after instantiation, and specialization of members of partial specializations.
- Key symbols: `X0::Inner0`, `A<T>::C::B<T2*>`, `Outer::Inner`, and `rdar8651930::Outer::Inner`, plus `print_dependent_TemplateSpecializationType::Foo::Bar`. Integration role is member-template specialization machinery and partial-order conflict detection; risk/study: dependent pretty-printing of specialized names is itself under test.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/p8-0x.cpp`
- Purpose: C++11 test for non-deducible expressions in partial specializations involving parameter packs and DR1315 behavior.
- Key symbols: `X1<0, Values+1...>` rejected as non-deducible, and `X2<X1<Values...>, Values+1...>` accepted, with `x2`/`x3` instantiations. Integration role is deduction from partial-specialization argument lists; risk/study: arithmetic on pack elements is only valid when deduced from another argument.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/p8-1y.cpp`
- Purpose: variable-template partial-specialization validity test in C++14.
- Key symbols: `v1`..`v4`, and member variable templates `X<Outer>::y`/`z` with invalid specializations. Integration role is rejecting partial specializations identical to primaries and diagnosing non-deducible/member template issues; risk/study: comments note repeated diagnostics/fixme behavior.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/p9-0x.cpp`
- Purpose: simple C++11 diagnostic that a class template partial specialization identical to the primary is invalid.
- Key symbols: `X1<T, Types...>` and invalid specialization `X1<T, Types...> {}`. Integration role is the class-template counterpart to the variable-template identity checks; risk/study: very focused rule test.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/p9.cpp`
- Purpose: no-diagnostics regression for partial specializations with converted integral template arguments.
- Key symbols: `X<C1,C2>` specialized as `X<C1,C1>`, and `int_values` specialized with `unsigned char` parameters matching `int` arguments. Integration role is partial specialization matching with integral conversions; risk/study: confirms that value matching is not purely textual.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/temp.class.order/p2.cpp`
- Purpose: positive test for class-template partial-specialization ordering, including dependent-substitution ordering.
- Key symbols: `X<I,J,T>` with progressively more specialized partials, and `DependentSubstPartialOrdering::X` with traits `is_a`/`is_b`. Integration role is primary-vs-partial selection by specialization ordering; risk/study: dependent default arguments participate in choosing the most specialized match.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/temp.class.spec.mfunc/p1-neg.cpp`
- Purpose: negative test for out-of-line member definitions attached to the wrong class template partial specialization.
- Key symbols: primary `A`, partial `A<T*,2>`, explicit specialization `A<int,1>`, and invalid definitions `A<T*,2>::f0` / `A<T,N>::f1`. Integration role is template-parameter matching for out-of-line member definitions; risk/study: diagnostics should explain the definition does not name an existing class specialization member.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class.spec/temp.class.spec.mfunc/p1.cpp`
- Purpose: positive counterpart showing valid out-of-line definitions for members of a class template partial specialization.
- Key symbols: partial specialization `A<T*,2>` with ctor, dtor, member `f`, conversion operator, and static `value`, all defined out of line. Integration role is syntax and lookup for specialized member definitions; risk/study: good compact reference for correct spelling of such definitions.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.class/p1.cpp`
- Purpose: out-of-line definition/instantiation test for a nested class of a class template.
- Key symbols: `X0<T,U>::Inner`, members `x` and `y`, and `f()` assigning `x = y`. Integration role is dependent nested-class definition and later instantiation diagnostics; risk/study: the error is intentionally delayed until an incompatible instantiation (`int*` from `float*`) occurs.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.enum/p1.cpp`
- Purpose: extensive test for enum members of class templates: forward declarations, scoped/unscoped behavior, explicit specialization, access control, and friend oddities.
- Key symbols: templates `A`, `B`, `C`, `D`, access-control case `Access::Priv<T>::E`, and numerous uses before/after enum definitions. Integration role is template member enum declaration/definition semantics; risk/study: unscoped enumerator injection into already-instantiated class scope is explicitly called out as inconsistent/FIXME territory.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/p1-retmem.cpp`
- Purpose: positive test for out-of-line definitions of member functions using dependent return types.
- Key symbols: `X0<T>::size_type`, `value_type`, `f0`, `f1`, `f2`, and wrapper `X1`. Integration role is correct use of `typename` and dependent return spelling in member definitions; risk/study: concise reference for syntax, not edge semantics.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/p1.cpp`
- Purpose: broad member-function-template definition test with both correct and incorrect out-of-line definitions.
- Key symbols: `X0<T,U>` members `f0`..`f4`, `operator[]`, conversion operator, ctor/dtor, plus nested template case `X1<T>::B<U>::f`, and template-template classes `X2`, `X3`. Integration role is checking template-parameter-list matching, definition identity, and out-of-line syntax; risk/study: includes deliberate misuse of `template` after a declarative nested-name specifier.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/p1inst.cpp`
- Purpose: instantiation-time diagnostic test for out-of-line member function templates of class templates.
- Key symbols: `X0<T,U>::f(T*, const U&)`, overload `f(T*)`, and instantiations with `float` vs `void`. Integration role is deferred checking of member definitions until used; risk/study: void instantiation produces two independent errors from dereference and assignment.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.mem.func/pr5056.cpp`
- Purpose: no-diagnostics regression that a template member named `malloc` does not interfere with global `extern "C" malloc`.
- Key symbols: `A<T>::malloc(int)` and free call `malloc(10)`. Integration role is name lookup / overload resolution separation between class members and globals; risk/study: reduced from a historical bug.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.static/p1-inst.cpp`
- Purpose: static data member instantiation test for out-of-line definitions with ill-formed initializers.
- Key symbols: `X<T>::value = 17`, probe types `InitOkay`, `CannotInit`, and functions referencing `X<int>`, `X<float>`, `X<InitOkay>`, `X<CannotInit>`. Integration role is deferred instantiation of static data members and when invalid conversion is diagnosed; risk/study: `sizeof(X<CannotInit>::value)` is okay because it need not instantiate the initializer.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.class/temp.static/p1.cpp`
- Purpose: similar static data member test defined directly in the TU, plus a variable-template extension warning.
- Key symbols: `X0<T>::value = 0`, `X1`, `X2`, `get_int`, `get_X1`, `get_double_ptr`, `get_X2`, and `template<typename T> T x;`. Integration role is static member initialization/conversion semantics; risk/study: pointer/reference return mismatch shows instantiated member type is fixed by template argument, not use site.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.func.order/p2.cpp`
- Purpose: no-diagnostics C++20 regression for function-template partial ordering with constrained `auto` NTTPs.
- Key symbols: concept `C`, primary `A`, and partial `A<N>` with constrained `auto N`. Integration role is ordering of templates that differ only by NTTP constraints; risk/study: tiny but targeted GH77377 coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.func.order/p3.cpp`
- Purpose: positive overload-ordering tests involving static member templates, ref-qualified operators, and deleted members.
- Key symbols: `OrderWithStaticMember::A::g`, `OperatorWithRefQualifier::B::operator*` plus free `operator*`, and `PR17075::S` with deleted `operator>>`. Integration role is template partial ordering with member/non-member and deleted overload interaction; risk/study: ref-qualification and rvalue object category change the selected operator template.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.func.order/p4.cpp`
- Purpose: diagnostics for ambiguous function template partial ordering in several classic patterns.
- Key symbols: overload sets `f`, `g`, `h`, `core_26909::f/g`, and `PR22435::foo`. Integration role is ambiguous ordering between pointer/const/reference and deduced-parameter arrangements; risk/study: good examples where neither template is strictly more specialized.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.func.order/p5.cpp`
- Purpose: no-diagnostics regression that default arguments and ellipsis affect partial ordering as expected.
- Key symbols: overload sets `f(T)` vs `f(T*, int=1)` and `g(T)` vs `g(T*, ...)`, used with `int*`. Integration role is call ranking for overloaded function templates; risk/study: confirms pointer-specific template wins despite defaults/ellipsis.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.func.order/p6.cpp`
- Purpose: large C++20 constrained partial-ordering test for functions, conversion operators, class partial specializations, and constrained NTTPs.
- Key symbols: concepts `C`, `D`, `E`, template families `S`, `S2`, `X`, overloaded `foo`, `bar2`, conversion-operator case `TestConversionFunction::Y`, and many `Y*`/`W*` partial-specialization probes. Integration role is concepts-aware function/class ordering; risk/study: several FIXMEs mark standard corner cases Clang does not fully implement.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.over.link/p4-neg.cpp`
- Purpose: negative test for function template redefinition under signature canonicalization.
- Key symbols: repeated `f0` templates differing only by parameter names, typedef spelling, or equivalent dependent return types via `MetaFun`. Integration role is template signature equivalence and ODR-style redeclaration checking; risk/study: expression canonicalization gaps are documented in comments.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.over.link/p4.cpp`
- Purpose: positive baseline showing distinct function templates with different parameter/template parameter lists may overload cleanly.
- Key symbols: multiple `f0` overloads distinguished by arity, template parameter count, pointer parameter, non-template overloads, and NTTP form. Integration role is template linkage/overload-set formation; risk/study: useful contrast with `p4-neg.cpp`.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.fct/temp.over.link/p6.cpp`
- Purpose: redefinition/equivalence test for function templates taking partially specialized class template arguments with reordered parameter names/expressions.
- Key symbols: `A0<N,M>`, overload sets `f0`, `f1`, and member `A0<X,Y>::g0`. Integration role is canonical comparison of dependent template-ids in function signatures; risk/study: `X+Y` vs `A+B` is equivalent, `X-Y` is not.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.friend/p1.cpp`
- Purpose: extensive friend-template semantics test spanning friend functions, friend classes, dependent friend declarations, access control, and many regressions.
- Key symbols: namespaces `test0`..`test18`, including `Num`/`Rep`, `has`, `HasChecker`, `transform`, `bar`, `foo`, `Role`, dependent operator+ friendship, and multiple invalid dependent friend specializations. Integration role is access-control granting and lookup for templated friends; risk/study: this file mixes many distinct friend rules, so failures can stem from lookup, specialization matching, or access propagation.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.friend/p3.cpp`
- Purpose: diagnostics for invalid friend template type declarations.
- Key symbols: `A<T>::Member` and `friend typename A<T>::Member;` inside `B`. Integration role is enforcing that friend type templates require an elaborated type form; risk/study: short parser/semantic rule check.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.friend/p4.cpp`
- Purpose: tests inline friend function definitions inside class templates and resulting redefinition behavior across instantiations.
- Key symbols: `X1<T>::friend void f6(int)`, `X2<T>::friend void f(int)`, and `X3<T>::friend void h(int);` with use through conversion operators. Integration role is linkage/ODR behavior of friend definitions introduced by each instantiation; risk/study: inline friend definitions are not per-instantiation overloads here.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.friend/p5.cpp`
- Purpose: unsupported-but-parsed friend declarations naming members of dependent types, plus examples that currently overgrant access.
- Key symbols: `A<T>::Member`, `A<T>::f`, `A<T>::g`, `A<T>::Inner`, `X<V>::operator+=`, and template-template case `A<U>::foo`. Integration role is documenting unsupported friend-member-template behavior; risk/study: comments explicitly say some cases should fail but currently do not.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.friend/p8.cpp`
- Purpose: single-rule test that a class template partial specialization cannot be declared as a friend.
- Key symbols: `template<class T> friend class A<T*>;`. Integration role is friend declaration validity for template specializations; risk/study: tight grammar/semantic guard.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.mem/p1.cpp`
- Purpose: member-template and nested-template test in class templates, including extern template variable use, dependent base syntax, and out-of-line definitions for constrained member specializations in C++20.
- Key symbols: `A<T>::B<U>::twice`, `PR6376::X::Y1`, and namespace `OutOfLine` with member function/variable/class templates `f/g/x/C` and their partial specializations. Integration role is dependent member template definition syntax and redefinition checking; risk/study: non-type member template parameter of dependent nested type `A<T>::B` is the notable C++20 feature.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.mem/p2.cpp`
- Purpose: diagnostic that local classes cannot declare templates.
- Key symbols: local struct `foo` inside `fun` declaring template struct/function/alias/static variable templates. Integration role is parser/semantic enforcement of local-class restrictions; risk/study: covers all main template declaration forms.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.mem/p3.cpp`
- Purpose: diagnostic that member function templates cannot be virtual.
- Key symbols: `AA<T>::template g(C)` marked `virtual`. Integration role is class member template rule enforcement; risk/study: concise negative check.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.mem/p5.cpp`
- Purpose: conversion-function-template test across standards, including specialization/instantiation, parsing of nested template-ids, and partial ordering with cv/ref differences.
- Key symbols: `A::operator T*`, `Foo::operator T`, `X0` conversion operator templates, explicit instantiations to `const char*`, `B<V>`, `C<T[V]>`, `D<decltype(V),V>`, and `PR14211::X::foo/bar`. Integration role is syntax, specialization, explicit instantiation, and overload ordering for conversion function templates; risk/study: comments note canonical-type printing issues and mode-dependent rvalue/lvalue diagnostic wording.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.spec.partial/temp.spec.partial.member/p2.cpp`
- Purpose: C++20 test for partial specializations of member class templates and member variable templates, plus full specialization layering.
- Key symbols: `A<T>::B<U>`, `A<T>::x<U>`, out-of-line `U[]` partials, and explicit specializations for `A<int>` / `A<long>`. Integration role is partial-specialization selection inside member templates; risk/study: file documents current Clang failures for `A<int>::B<int&>` and `A<int>::x<int&>` with FIXME assertions.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/deduction.cpp`
- Purpose: positive variadic-template deduction test for explicit instantiation and for partial-specialization matching with converted non-type pack elements.
- Key symbols: `X<I, Types...>`, `f0(X<sizeof...(Types), Types&...>)`, explicit instantiations with varying explicit template args, and `char_values` / `int_values`. Integration role is pack deduction during explicit instantiation and integral conversion in pack-based partial specialization matching; risk/study: comments note unsupported extension for partially explicit argument lists beyond the deducible prefix.
