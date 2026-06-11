## `sources/llvm-project/clang/test/SemaTemplate/concepts-using-decl.cpp`
Purpose: C++20 semantic test for how `using` declarations interact with constrained member functions and overload hiding in inherited classes.

- Configuration: `%clang_cc1 -std=c++20 -verify`; expected diagnostics are encoded inline with `expected-error` / `expected-note`.
- Important symbols: `False`, `IsEmpty`, `Opaque<n>`, `expect`, and grouped namespaces such as `base_members_not_hidden`, `base_members_hidden`, `same_contraint_at_different_place`, `more_constrained`.
- Dependencies: pure front-end semantics only; no library dependency beyond core language concepts / requires clauses.
- Integration role: exercises overload resolution, partial ordering, hiding, and ambiguity rules when base members are imported with `using` and derived members add equivalent or stronger constraints.
- Risks: several cases are marked as regressions / known limitations (`FIXME(GH58571)`, `GH146614`), so behavior here is tightly coupled to Clang’s interpretation of constraint equivalence and member hiding.
- Study notes: compare cases where constraints are syntactically moved (`template<IsEmpty T>`, trailing `requires`, separate `requires`) versus logically identical; the file distinguishes “not hidden”, “hidden”, “ambiguous”, and “more constrained” outcomes.

## `sources/llvm-project/clang/test/SemaTemplate/concepts.cpp`
Purpose: broad C++20/C++2c concept-semantics regression suite covering pack expansion, requires expressions, deferred diagnostics, constrained placeholders, deduction, and many GitHub/PR regressions.

- Configuration: dual-mode `%clang_cc1` runs for `-std=c++20` and `-std=c++2c`, with `-ferror-limit 0`; some cases expect different warning behavior in C++2c.
- Important symbols: numerous tiny concepts (`C`, `True`, `False`, `same_as`, `__cpp17_*`, etc.), lambda constraints, constrained NTTPs, constrained alias/member templates, and explicitly labeled notes like `#FC2_CONSTR`, `#TRAITS_PTR`, `#CMVT_REQ`.
- Dependencies: front-end only; heavily uses Clang builtins such as `__builtin_is_constant_evaluated`, `__is_same`, `__is_convertible`, `__is_constructible`.
- Integration role: acts as a central regression battery for concept normalization, satisfaction diagnostics, parameter mapping, constraint instantiation depth, lambda/member/friend constraint handling, and CTAD/constrained placeholders.
- Risks: dense file with many historically crashing or misdiagnosed patterns; several `FIXME` blocks show intentionally incomplete support or known bugs. Small semantic changes can cascade into dozens of diagnostic deltas.
- Study notes: read by theme, not top-to-bottom. Useful clusters are pack-expansion failures, deferred instantiation scope, diagnostics quality, constrained return type deduction, template-template constraints, and friend/member constrained declarations.

## `sources/llvm-project/clang/test/SemaTemplate/constexpr-instantiate.cpp`
Purpose: checks when constexpr function / variable template instantiation is required, especially around use-before-definition, constant-expression contexts, and unevaluated contexts.

- Configuration: run twice under C++11, once with `-fexperimental-new-constant-interpreter`; expected diagnostics must match both evaluators.
- Important symbols: namespaces `UseBeforeDefinition`, `Unevaluated`, `Variables`, helpers like `consume`, `S<T>::k`, and many PR-specific minimized repros.
- Dependencies: semantic constant-evaluation machinery and template instantiation timing; no runtime/library behavior.
- Integration role: validates Clang’s rule for “instantiate only when constant evaluation could matter”, including braced-init-list narrowing checks and defaulted special member constexpr checks.
- Risks: comments explicitly note behavior following proposed-but-not-final standard direction; implementation may intentionally go beyond strict standard wording.
- Study notes: the key distinction is “syntactically referenced” versus “needed for constant evaluation”. The `Variables` section is especially useful for understanding when constexpr/static const variables trigger template instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/constraints.cpp`
Purpose: targeted regression for short-circuiting and partial ordering in constrained variable template partial specializations.

- Configuration: C++20 `-verify`, plus a second run with `-DDEPENDENT_OR` to force the `||` expression through a different AST shape (`CXXOperatorCallExpr` instead of `BinaryOperator`).
- Important symbols: `X<T>::value`, concepts `C`, and variable template `test<B, T>` with increasingly constrained partial specializations.
- Dependencies: front-end constraint satisfaction and substitution ordering; macro toggles AST form.
- Integration role: ensures logically equivalent constraint evaluation is stable across different AST node kinds, and that the second operand of `||` is not needlessly instantiated when the first is satisfied.
- Risks: subtle because this is both a diagnostics and partial-ordering test; failures can come from normalization, short-circuiting, or specialization ranking.
- Study notes: the `char` cases are the regression core: they verify Clang does not instantiate `X<char>::value` unnecessarily.

## `sources/llvm-project/clang/test/SemaTemplate/constructor-template.cpp`
Purpose: tests constructor-template overload resolution, copy-constructor interactions, self-by-value rejection, and inherited/default constructor instantiation behavior across pre-C++17 and C++17.

- Configuration: one run in pre-C++17 modes with `verify=expected,precxx17`, one in C++17.
- Important symbols: `X0` through `X6`, `Outer`, `self_by_value::*::A`, and scenarios involving constructor templates taking their own class type by value.
- Dependencies: semantic overload resolution, copy/move ctor synthesis rules, and constructor template constraints from language core.
- Integration role: guards against regressions where constructor templates either suppress valid copy construction or get instantiated illegally/recursively.
- Risks: standard-version-sensitive behavior is central here; pre-C++17 diagnostics differ because copy elision / overload sets differ.
- Study notes: the `self_by_value` namespaces are the high-signal cases for illegal copy constructors hidden inside templates; `DefaultCtorHasDefaultArg` confirms non-dependent constructor default arguments still instantiate.

## `sources/llvm-project/clang/test/SemaTemplate/copy-ctor-assign.cpp`
Purpose: verifies implicit copy constructor / assignment generation still works correctly when templated converting constructors or assignments are present.

- Configuration: simple `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X<T>` with templated copy/assignment from `X<U>`, `X1`/`X2`/`X3` inheritance case.
- Dependencies: semantic special-member synthesis and overload selection.
- Integration role: ensures the compiler prefers synthesized same-type copy/assign when templated conversions would be ill-formed, and that base assignment operators remain visible enough for derived assignment.
- Risks: errors are intentionally triggered in templated bodies (`other.value + 1`) only when conversion from mismatched `U` is selected; accidental eager instantiation would break valid cases.
- Study notes: `test2` / `test3` are the negative instantiation points; `test_X2` checks assignment operator inheritance and hiding.

## `sources/llvm-project/clang/test/SemaTemplate/crash-10438657.cpp`
Purpose: crash-reproducer ensuring Clang reports errors instead of crashing on malformed nested class/template code.

- Configuration: `not %clang_cc1 -fsyntax-only`, stderr piped to `FileCheck`; expected total is `10 errors`.
- Important symbols: incomplete/malformed `collate`, `locale::facet`, `wxGDIRefData`, `wxGDIObject`.
- Dependencies: parser + Sema robustness only.
- Integration role: negative stability test, not a semantics test; success is “diagnose and survive”.
- Risks: intentionally truncated/broken input means AST recovery paths are the real subject.
- Study notes: because the snippet is incomplete, only safe conclusion is that this exercises recovery through nested class definitions and member access on incomplete declarations.

## `sources/llvm-project/clang/test/SemaTemplate/crash-8204126.cpp`
Purpose: regression for invalid friend template syntax inside a class.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `A`, `foo`, and `bar`.
- Dependencies: parsing/Sema for friend templates and lookup.
- Integration role: ensures Clang diagnoses the extraneous nested template parameter list and does not accidentally inject `foo` into scope.
- Risks: simple but recovery-sensitive; second diagnostic (`foo` undeclared) depends on correct failure of the friend declaration.
- Study notes: the construct `template<int> template<typename T> friend void foo(T) {}` is the minimized bad pattern.

## `sources/llvm-project/clang/test/SemaTemplate/crash-unparsed-exception.cpp`
Purpose: ensures parsing / Sema survives templates with old-style exception specifications embedded in nested template classes.

- Configuration: C++11 with exceptions enabled; `expected-no-diagnostics`.
- Important symbols: `C::D`, `~D() throw()`, `C::E`, and `B<int>`.
- Dependencies: parser treatment of exception specs in nested templates.
- Integration role: crash-prevention regression for unparsed exception specifications during template handling.
- Risks: narrow; this does not validate much semantic behavior beyond “accept this structure”.
- Study notes: useful as a minimal example where a nested template destructor with `throw()` appears inside another non-template aggregate.

## `sources/llvm-project/clang/test/SemaTemplate/crash.cpp`
Purpose: minimal negative test for invalid out-of-line member definitions of an undeclared class template specialization.

- Configuration: `not %clang_cc1 -verify %s -std=c++11`.
- Important symbols: `S<T>::mem1`, `S<T>::mem2`.
- Dependencies: parser + semantic lookup for out-of-line definitions.
- Integration role: ensures missing primary template/class declaration is diagnosed rather than crashing during template member definition processing.
- Risks: intentionally incomplete source; mostly a recovery path check.
- Study notes: `mem2` includes a body so both declaration-only and definition paths are exercised.

## `sources/llvm-project/clang/test/SemaTemplate/ctad.cpp`
Purpose: C++17/C++20 class template argument deduction regression suite, especially access control, inherited constructors, alias/default interactions, and deduction-guide synthesis failures.

- Configuration: runs under C++17 and C++20 with `-Wno-c++20-extensions`.
- Important symbols: `A`, `D`, `Y`, `NoCrashOnGettingDefaultArgLoc::D`, `AsValueParameter::B`, alias-based deduction in `ConvertDeducedTemplateArgument`, and bug repros `GH69987`, `pr165560`, `GH167513`.
- Dependencies: CTAD machinery, deduction-guide generation, access checking, inherited constructors.
- Integration role: protects Clang’s guide synthesis and overload reporting, including error-note quality for implicit guides.
- Risks: many tests depend on exact diagnostic notes for implicit deduction guides; these are fragile but intentional.
- Study notes: the `Access` namespace shows deduction can fail because dependent nested types are inaccessible; `NoCrashOnGettingDefaultArgLoc` and `pr165560` are crash-oriented reductions.

## `sources/llvm-project/clang/test/SemaTemplate/current-instantiation.cpp`
Purpose: verifies canonical-type identity rules for members of the current instantiation versus unknown specializations.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X0`, partial specialization `X0<T*, U*>`, nested classes `X1`/`X2`, and later namespaces for constant members, dependent expressions, and typo recovery.
- Dependencies: current-instantiation semantics from [temp.type]/[temp.dep.type], plus dependent base/member resolution.
- Integration role: ensures redeclaration checking correctly recognizes equivalent dependent types written through different current-instantiation spellings.
- Risks: highly type-system-sensitive; small canonicalization changes can flip redeclaration versus distinct-overload behavior.
- Study notes: the repeated `f0`..`g8` pattern is deliberate: same logical type expressed via `X0::T_type`, `X0<T,U>::T_type`, nested typedefs, and partial-specialization aliases.

## `sources/llvm-project/clang/test/SemaTemplate/cwg2398.cpp`
Purpose: C++23 tests for CWG2398-related matching/partial-ordering behavior of template-template parameters, including defaults, packs, and non-type parameters.

- Configuration: `%clang_cc1 ... -std=c++23 -verify`.
- Important symbols: many small `A/B/C/f` templates across namespaces `issue1`, `type`, `value`, `templ`, `gcc_issue`, `ttp_defaults`, `constraints`, `nttp_*`.
- Dependencies: template-template parameter matching, partial specialization ordering, and template parameter consistency rules.
- Integration role: regression coverage for revised C++23 matching rules, especially where defaults on target templates interact with TTP arity and ambiguity.
- Risks: this file mixes accepted and intentionally ambiguous cases; several comments note remaining implementation gaps (`FIXME`).
- Study notes: useful slices are `issue1` for function deduction mismatch messaging, `gcc_issue` / `consistency::*` for ambiguous partial specializations, and `constraints::*` for TTPs with concepts.

## `sources/llvm-project/clang/test/SemaTemplate/cxx17-inline-variables.cpp`
Purpose: tests inline/static constexpr variable template/member instantiation in C++17, including explicit instantiation and delayed member-template instantiation.

- Configuration: `%clang_cc1 -std=c++17 -verify`.
- Important symbols: `DominatorTreeBase::IsPostDominator`, `CompleteType::X::arr`, `A<T>::n/m`, `InlineAuto`, `PartialInlineAuto`, and `Foo<>::kFilename`.
- Dependencies: C++17 inline variables, constexpr member initialization, and member template instantiation timing.
- Integration role: ensures inline constexpr members are usable as constants without requiring out-of-line definitions, and that static data member templates are instantiated lazily.
- Risks: `GH140773` is specifically about avoiding premature instantiation of a problematic member template initializer.
- Study notes: compare `A<T>::n` vs `A<T>::m`; one is non-inline constexpr with out-of-line definition, the other inline constexpr.

## `sources/llvm-project/clang/test/SemaTemplate/cxx1z-decomposition.cpp`
Purpose: tests structured binding decomposition in templates with aggregates, arrays, tuple-like types, and mismatch diagnostics.

- Configuration: `%clang_cc1 -std=c++1z -verify`.
- Important symbols: `decomp`, tuple customization for `C`, and sample types `A/B/C/D/E`.
- Dependencies: structured bindings plus tuple protocol (`std::tuple_size`, `tuple_element`) and aggregate decomposition.
- Integration role: checks template instantiation produces correct diagnostics for wrong element counts and type mismatches after decomposition.
- Risks: one template function drives several different decomposition modes; errors from later return expression (`a + b`) are intentionally type-dependent on decomposed bindings.
- Study notes: `D` triggers element-count failure; `E` reaches the return-type mismatch because one binding is `int*`.

## `sources/llvm-project/clang/test/SemaTemplate/cxx1z-fold-expressions.cpp`
Purpose: fold-expression semantic suite for C++17/C++20, including empty folds, operator coverage, ADL/operator lookup, and diagnostics for invalid folds.

- Configuration: C++1z and C++2a `-verify`.
- Important symbols: `sum`, `product`, `all`, `dumb`, `increment_all`, `apply`, `PR41845::Sum`, `PR30738`, comparison-warning tests.
- Dependencies: fold-expression parsing and semantic rules, including pack lengths and operator lookup.
- Integration role: validates both positive constexpr folding and diagnostics for unsupported empty folds, non-fold operators (`<=>`, GNU `?:`), and misleading comparison folds.
- Risks: some diagnostics are specifically about warning wording / parse errors, not just semantic acceptance.
- Study notes: the `comparison_warning` namespace is about user-facing diagnostics, while `PR41845` and `PR30738` stress pack-length and operator lookup corner cases.

## `sources/llvm-project/clang/test/SemaTemplate/cxx1z-using-declaration.cpp`
Purpose: C++17 pack-expansion `using` declaration tests across constructors, operators, conversions, member functions, types, and block scope.

- Configuration: `%clang_cc1 -std=c++1z -verify`.
- Important symbols: templates `Unexpanded`, `A`, `B`, `C`, `fn1`, `fn2`, `lambda1`, and `Overloader`.
- Dependencies: pack expansion in `using` declarations, dependent bases, inherited constructors/operators, and lambda-local templates.
- Integration role: checks both successful pack-expanded `using` and failure modes such as empty packs, ambiguous imported members, and invalid block-scope member using.
- Risks: heavily recovery-sensitive because one bad expansion can suppress follow-on members; ambiguity tests rely on exact imported overload sets.
- Study notes: `p0195r2_example::Overloader` is the positive canonical case; most earlier namespaces are negative tests for expansion failure or ambiguity.

## `sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-caching.cpp`
Purpose: regression for caching of constraint-satisfaction results.

- Configuration: C++2a `-verify`, `expected-no-diagnostics`.
- Important symbols: concept `C`, function template `foo`, namespace `a::f`.
- Dependencies: constraint evaluation cache and lookup results.
- Integration role: proves that after a constraint is first satisfied, later introduction of another overload of `f` does not invalidate previously cached satisfaction for the same substituted expression.
- Risks: this intentionally depends on memoization behavior; changes in when Clang caches or re-evaluates constraints would affect it.
- Study notes: the second `a::f(A, int=2)` makes later calls ambiguous in normal lookup, but the cached constraint result must still preserve acceptance.

## `sources/llvm-project/clang/test/SemaTemplate/cxx2a-constraint-exprs.cpp`
Purpose: focused test for unevaluated-then-substituted behavior of constraint expressions, versus constant-evaluated cases that should instantiate and diagnose.

- Configuration: C++2a `-verify`.
- Important symbols: variable template `f<T> = T::value`, namespaces `unevaluated` and `constant_evaluated`.
- Dependencies: concept/constraint substitution rules and constant evaluation.
- Integration role: distinguishes “false short-circuits before bad substitution matters” from “constraint expression itself needs instantiation/evaluation and should emit notes”.
- Risks: diagnostics quality is important here; the same bad expression is reused in multiple syntactic contexts (`concept`, `requires`, nested `requires`, member function).
- Study notes: `unevaluated` should fail only because `false` is false; `constant_evaluated` should actually instantiate `f<int[N]>` and report the array-type/member-access error path.

## `sources/llvm-project/clang/test/SemaTemplate/deduction-crash.cpp`
Purpose: collection of malformed-template crash reproducers spanning parsing, deduction, CTAD, partial specialization, and out-of-line specialization failures.

- Configuration: `%clang_cc1 -fsyntax-only %s -std=c++1z -verify`.
- Important symbols: many intentionally broken templates (`int_`, `ac`, `state_machine`, `pair`, `T1`, `T2`, etc.) plus PR/GH namespaces.
- Dependencies: parser recovery, template deduction, deduction guide synthesis, and specialization legality checks.
- Integration role: stability coverage; most tests assert Clang emits diagnostics instead of crashing or looping.
- Risks: intentionally ill-formed code means semantics are secondary; recovery ordering may affect downstream diagnostics.
- Study notes: useful subsections are `libcxx_test`/`PR14281_*` for template-template/NTTP deduction edge cases, `var_template_partial_spec_incomplete` for rejected variable template partial specialization, and `PR51872_part1` / `GH177545` for CTAD/parser crashes.

## `sources/llvm-project/clang/test/SemaTemplate/deduction-guide-partial-ordering.cpp`
Purpose: minimal regression for partial ordering among deduction guides with equivalent constraints.

- Configuration: C++20 `-verify`, `expected-no-diagnostics`.
- Important symbols: template `s`, two explicit guides `s(T)->s<int>` and constrained `s(T)->s<int>`.
- Dependencies: CTAD guide ranking and partial ordering with requires clauses.
- Integration role: confirms no ambiguity when one guide is effectively at least as specialized / equivalent in a benign way.
- Risks: tiny test but sensitive to guide ordering bugs.
- Study notes: `auto const y = s(0);` is the only observation point.

## `sources/llvm-project/clang/test/SemaTemplate/deduction-guide.cpp`
Purpose: AST-dump-heavy validation of synthesized and instantiated deduction guides, including packs, alias templates, aggregates, constraints, inherited constructors, and template-template parameters.

- Configuration: C++2a `-verify -ast-dump -ast-dump-decl-types`, filtered through `FileCheck`.
- Important symbols: templates `A`..`G`, alias templates `AG/BG/AFoo`, namespaces `TTP`, `GH64625`, `GH60777`, `GH98592`, `GH122134`, `GH128691`, `GH132616_DeductionGuide`, `GH133132`, `GH141425`, `GH134613`.
- Dependencies: CTAD guide synthesis, AST printing, alias-guide transformation, aggregate deduction, requires-clause rewriting.
- Integration role: this is structural coverage: it checks not just deduced results but the exact AST shape and template arguments of implicit deduction guides.
- Risks: extremely implementation-coupled. Any AST representation change, even if semantically neutral, can break `FileCheck`.
- Study notes: best read by feature cluster. `GH60777`/`GH98592` show how requires clauses are carried into synthesized guides; `GH64625` shows aggregate guides for arrays and designated initializers; alias template sections show `__is_deducible` scaffolding.

## `sources/llvm-project/clang/test/SemaTemplate/deduction.cpp`
Purpose: large general-purpose template argument deduction suite spanning TTPs, arrays, packs, dependent aliases, NTTP type matching, overload-vs-pack deduction, initializer-list deduction, and many regression cases.

- Configuration: syntax-only `-verify` in pre-C++11 and with experimental constant interpreter on duplicate run.
- Important symbols: `X0`, `Replace`, `vector`, `args_tag`, numerous namespaces (`PR6257`, `PR19372`, `multiple_deduction_different_type`, `nullptr_deduction`, `deduce_pack_from_argument`, `nested_packs`, etc.).
- Dependencies: core template deduction engine, ADL/overload interaction, array/reference deduction, alias templates, NTTP typing.
- Integration role: this is one of the broadest semantic regression files for deduction behavior across language eras.
- Risks: many tests depend on subtle rules like non-deduced contexts, dependent array bounds, pack-length merging, or conflicting NTTP types. Diagnostic wording is often part of the assertion.
- Study notes: high-value sections are `deduce_pack_from_argument` and `nested_packs` for pack-merging rules, `nullptr_deduction` for typed null-pointer NTTPs, and `overload_vs_pack` for deduction through overloaded function sets.

## `sources/llvm-project/clang/test/SemaTemplate/dedup-types-builtin.cpp`
Purpose: tests Clang builtin `__builtin_dedup_pack`, mostly negative/diagnostic coverage plus a few dependent expansion success cases.

- Configuration: `%clang_cc1 %s -verify -Wno-c++20-extensions`.
- Important symbols: `TypeList`, `Dependent`, `Twice`, `__builtin_dedup_pack`, many unsupported-context probes (`DedupBases`, `dedup_params`, `InFriends`, `InUsingDecl`, `AlignAs`).
- Dependencies: Clang builtin template-pack machinery, not standard C++.
- Integration role: verifies canonical type deduplication and rejects unsupported expansion sites with stable diagnostics.
- Risks: builtin-specific and incomplete by design; many contexts intentionally say “not supported yet”.
- Study notes: the early `Dependent` / `Foo` cases establish canonical-type behavior, while later sections enumerate unsupported syntactic contexts for expansion.

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments-ast-print.cpp`
Purpose: AST-printing regression for preserving default template arguments and typedef spelling in printed explicit specializations and typedefs.

- Configuration: `%clang_cc1 -ast-print | FileCheck`.
- Important symbols: `Foo<T, U = double>`, explicit specialization `Foo<int, double>`, alias `int_type`.
- Dependencies: AST printer, specialization spelling preservation.
- Integration role: checks that printed output uses the instantiated/sugared forms users expect (`Foo<int_type, double>::method1`, `typedef Foo<int>`).
- Risks: presentation-only but easy to regress when printer canonicalizes too aggressively.
- Study notes: this is not a semantic test; it is about emitted source-like text.

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments-cxx0x.cpp`
Purpose: C++11+ regression tests for default template arguments on function templates, constructors, lambdas, and repeated instantiation side effects.

- Configuration: runs under C++11, C++14, C++20; `expected-no-diagnostics`.
- Important symbols: `f0`, `f1`, `tuple`, `bar`, `rdar23810407::f/g`, `use_of_earlier_param::f`, lambda section with templated lambdas and specialized member functions.
- Dependencies: default template argument substitution timing, constexpr/default-arg instantiation, lambda templates in C++14/C++20.
- Integration role: confirms valid uses are accepted and that repeated instantiation of the same default argument does not create ODR/signature problems.
- Risks: the `rdar23810407` case is specifically about accidental double-instantiation of a lambda-type default argument.
- Study notes: the lambda namespace is the modern high-signal portion, especially templated lambda default arguments referencing enclosing template parameters.

## `sources/llvm-project/clang/test/SemaTemplate/default-arguments.cpp`
Purpose: broad default template argument semantics suite, covering class/function templates, nested default arguments, template-template defaults, friend declarations, and context-sensitive substitution.

- Configuration: verified in default, C++98, and C++11 modes.
- Important symbols: `X`, `Z`, `p`, `X2::Inner1/NonType1/Inner3`, `X3`..`X7`, `DR1635::X`, `PR26134`, `friends::ns`, `GH68490`.
- Dependencies: default template argument parsing/substitution across type, non-type, and template-template parameters.
- Integration role: validates both immediate syntax rules and deferred substitution into defaults within nested templates and dependent contexts.
- Risks: many cases intentionally instantiate invalid defaults only when referenced; eager instantiation would over-diagnose.
- Study notes: `X2` is the core nested-substitution example; `PR26134` checks defaults are substituted in the current context, not the original declaration context.

## `sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-2.cpp`
Purpose: AST-dump regression ensuring constructor default arguments are instantiated even when the enclosing function type is otherwise non-dependent.

- Configuration: `%clang_cc1 -ast-dump | FileCheck`.
- Important symbols: `PR6733::bar<T>::bar(int x = kSomeConst)` and local variable `tmp`.
- Dependencies: default function argument instantiation and AST emission.
- Integration role: guards against dropping the `CXXDefaultArgExpr` for instantiated constructor calls.
- Risks: structural/AST-focused rather than semantic.
- Study notes: the important check is presence of `CXXDefaultArgExpr` on `bar<int> tmp;`.

## `sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-3.cpp`
Purpose: AST-dump regression for instantiated default function arguments inside lambdas and local classes within templates.

- Configuration: C++14 `-verify -ast-dump | FileCheck`; no diagnostics expected.
- Important symbols: `PR28795::func`, `class2<T>::bar`, `f1<T>` and local enum `foo`.
- Dependencies: lambda/local-class instantiation, enum-scope references in default args, AST dumping.
- Integration role: ensures default arguments referencing local enum constants survive template instantiation and are attributed to the instantiated function/lambda declarations.
- Risks: local-scope entities in instantiated default args are historically easy to lose/misbind.
- Study notes: each block checks the AST keeps `foo::a` as the default initializer after instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments.cpp`
Purpose: main semantic test for default function/constructor expression arguments inside templates, including delayed instantiation and error propagation.

- Configuration: verified in default, C++98, and C++11 modes.
- Important symbols: `f1/f2/f3`, `F<T>`, `X0/X1/X2`, `PR5283`, `PR5810*`, `rdar8427926::Boom`, `PR8401`, `PR13758`.
- Dependencies: default argument instantiation timing, overload resolution, constructor calls, destructors, and template member instantiation.
- Integration role: ensures default expressions are instantiated only when needed and that errors point back through the default-argument use site.
- Risks: many negative cases rely on deferred instantiation notes; eager or suppressed instantiation changes behavior.
- Study notes: compare valid default construction (`f2`) with failing conversions (`f1`) and invalid expressions (`f3`). The PR5810 family is about nested template instantiation triggered by defaults.

## `sources/llvm-project/clang/test/SemaTemplate/default-member-init.cpp`
Purpose: tiny regression that dependent names imported from a base do not break default member initializers.

- Configuration: C++20 `-verify`, no diagnostics.
- Important symbols: `Q::F`, `A<T>::E`, `using Q::F`, member `Q::F F = f;`.
- Dependencies: dependent base name lookup plus default member initialization.
- Integration role: ensures imported enum names/types remain usable as both type and enumerator source in a templated derived class.
- Risks: name hiding between enum type `F` and member `F` is the tricky part.
- Study notes: this is a concise name-lookup sanity check.

## `sources/llvm-project/clang/test/SemaTemplate/defaulted-destructor-in-temporary.cpp`
Purpose: IR-level regression that a defaulted destructor for a template-instantiated temporary gets emitted.

- Configuration: C++11, emits LLVM IR and checks for `Str::~Str()` symbol with `FileCheck`.
- Important symbols: `Str`, defaulted `~Str()`, template member `E::h`, `s = {};`.
- Dependencies: codegen for defaulted destructors during template instantiation and temporary assignment.
- Integration role: ensures template instantiation/codegen does not omit required destructor emission when a temporary `Str{}` is assigned.
- Risks: ABI/codegen oriented, not just Sema.
- Study notes: the key observable is emitted `linkonce_odr` destructor definition.

## `sources/llvm-project/clang/test/SemaTemplate/defaulted.cpp`
Purpose: minimal regression that defaulted `<=>` implies usable `operator==` in a class template.

- Configuration: C++20 `-verify`, no diagnostics.
- Important symbols: `SpaceshipImpliesEq::A`, defaulted `operator<=>`, `f()`.
- Dependencies: C++20 comparison synthesis.
- Integration role: checks synthesized equality is available in a templated class when three-way comparison is defaulted.
- Risks: tiny but tied to comparison synthesis rules.
- Study notes: `static_assert(A<int>().f())` is the whole proof.

## `sources/llvm-project/clang/test/SemaTemplate/deferred-concept-inst.cpp`
Purpose: regression for deferred concept instantiation in CRTP member constraints.

- Configuration: C++2a `-verify -fsyntax-only -Wno-unused-value`; no diagnostics.
- Important symbols: `CRTP<D>::call_foo`, nested `requires(D &v) { v.foo(); }`, `Test`.
- Dependencies: constrained member functions, requires-expressions, CRTP.
- Integration role: ensures member constraint checking is deferred until a concrete derived type exists, then succeeds for `Test`.
- Risks: small but representative of delayed substitution in CRTP patterns.
- Study notes: this is a clean “constrained CRTP call-through” example.

## `sources/llvm-project/clang/test/SemaTemplate/delegating-constructors.cpp`
Purpose: tests delegating constructor semantics in templates, including detection of delegation cycles.

- Configuration: C++11 `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `PR10457::string`, templated array-ref constructor delegating to `string(str)`, `Foo(T,int) : Foo(i)`, `Document(T&&) : Document()`.
- Dependencies: delegating constructor rules and constructor-template instantiation.
- Integration role: catches invalid self-delegation through template instantiation while accepting valid delegating patterns.
- Risks: the `string` case is subtle because template argument `N` appears in the diagnostic (`string<6U>`).
- Study notes: contrast the cyclic `string` constructor with valid delegation in `Foo` and `Document`.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-base-classes.cpp`
Purpose: semantic suite for dependent base classes, required `template` disambiguators, member lookup through dependent bases, ambiguity, and current-instantiation interactions.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X0/X1/X2`, `PR6031::HasDepBase`, `Ambig::Derived`, `PR6081::B/C`, `PR5812::Derived`, `GH13826::A<T>::B`.
- Dependencies: dependent base lookup, `typename`/`template` disambiguation, ambiguous inherited members.
- Integration role: ensures Clang distinguishes dependent-base lookup from ordinary lookup and diagnoses missing disambiguators or missing members correctly.
- Risks: lookup in dependent bases is notoriously fragile; false eager lookup can over-diagnose.
- Study notes: `HasDepBase` versus `NoDepBase` is the clearest comparison; `Ambig` shows ambiguity across different base members of same name.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-base-member-init.cpp`
Purpose: verifies member/base initializer syntax works with dependent base classes and dependent member types.

- Configuration: `%clang_cc1 -fsyntax-only -verify`, no diagnostics.
- Important symbols: `Y : X<T>::X`, `B1 : A1`, `B2/B3`, `PR6062::A`, `X0 : T::template apply<U>`, `PR7698::A`.
- Dependencies: dependent base/member construction syntax, especially qualified base initializers.
- Integration role: acceptance coverage for forms that previously triggered parse/Sema failures when the initialized base/member type was dependent.
- Risks: mostly parser + dependent-name handling.
- Study notes: `PR6062::A` is the richest example, using both `T::type` and `U::other_type` in initializer lists.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-class-member-operator.cpp`
Purpose: regression for taking addresses of dependent class member operators.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `C1::operator()`, nonexistent `operator+`, incomplete `C2`.
- Dependencies: lookup of overloaded operator members in class templates and address-of-member expressions.
- Integration role: ensures valid operator member lookup works and invalid/incomplete cases diagnose cleanly.
- Risks: simple but touches unusual syntax `&C1<int>::operator()`.
- Study notes: this is essentially a lookup/recovery test.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-expr.cpp`
Purpose: assorted dependent-expression regressions covering casts, statement expressions, local classes, constexpr members, destructors, and binding-count tricks.

- Configuration: `%clang_cc1 -fsyntax-only -verify -std=c++2a`.
- Important symbols: namespaces `PR6045`, `PR7198`, `PR10837`, `PR45083`, `BindingInStmtExpr`, `PR65153`, plus helper template `CastDependentIntToPointer`.
- Dependencies: expression instantiation, GNU statement expressions, dependent decltype, local binding decomposition, NTTP references.
- Integration role: catches Sema crashes / wrong typing in obscure dependent expression forms.
- Risks: mixes GNU extensions with template dependence; some failures are intentionally type alias mismatches after instantiation.
- Study notes: `PR45083` and `BindingInStmtExpr` are the richest modern cases, especially for dependent `decltype(({}))` and statement-expression-based structured binding counting.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-names-no-std.cpp`
Purpose: verifies dependent-name diagnostics remain correct even when `std` is absent.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `PR10053::A`, `ns::Data`, unqualified call `f(t)`.
- Dependencies: two-phase lookup and ADL diagnostics.
- Integration role: ensures Clang reports the classic “neither visible in template definition nor found by ADL” message without relying on incidental `std` contents.
- Risks: intentionally minimal environment; diagnostic quality is the target.
- Study notes: `A<ns::Data>` instantiation demonstrates ADL failure despite a later `f(ns::Data)` declaration in the surrounding namespace.
