## `sources/llvm-project/clang/test/CXX/drs/cwg7xx.cpp`
- Multi-standard `-verify` regression for CWG 705/712/713/727/730/743/777/794 using the Itanium ABI triple. It probes unqualified lookup (`cwg705::f`), local-class access to enclosing locals (`cwg712`), builtin cv-traits on function types (`__is_const`, `__is_volatile`), placement rules for explicit / partial member template specializations (`cwg727`), `decltype`-based member access, parameter packs, and pointer-to-member conversions.
- Important symbols are the many labeled declarations (`#cwg727-*`, `#cwg712-*`) consumed by `expected-note` diagnostics, plus version gates such as `since-cxx11` / `cxx14`. Integration is purely with Clang’s parser/sema test harness; main risks are intentional `FIXME` gaps documenting missing or unstable diagnostics, especially around local-class captures and duplicate member specializations.

## `sources/llvm-project/clang/test/CXX/drs/cwg8xx.cpp`
- Short DR test file covering CWG 820, 873, and 882 across C++98 through C++2c. It checks `export` template handling before and after modules, deleted explicit specializations of forwarding-reference templates, and the rule that `main` cannot be deleted.
- Key symbols are `cwg820::B` / `f`, `cwg873::f(int&)` / `f(int&&)`, and the deleted `main`. Dependencies are the `-verify` directive sets and standard-version feature gates; study focus is how the same syntax moves from “unsupported extension” warnings to module-interface hard errors in C++20+.

## `sources/llvm-project/clang/test/CXX/drs/cwg98.cpp`
- Single-issue DR test for control-flow restrictions around `switch`, `try`, and `catch`. It verifies that `case` labels and `goto` targets cannot jump into protected regions whose initialization would be bypassed.
- Labels `#cwg98-try` and `#cwg98-catch` anchor notes explaining why jumps are ill-formed. Integration is straightforward sema checking; the main study point is that exception regions behave like initialized scopes for jump analysis.

## `sources/llvm-project/clang/test/CXX/drs/cwg9xx.cpp`
- Mixed DR coverage for CWG 930/941/948/950/952/960/974/977/988/990, mostly C++11+. It exercises `alignof` on arrays, deleted functions and specializations, `constexpr` declarations in conditions, `decltype` as a base-specifier, access through private inheritance, override return-type compatibility with ref qualifiers, lambda default arguments, incomplete enum self-use, `decltype` on ref variables, and list-initialization corner cases.
- Key symbols are the synthetic `std::initializer_list`, `cwg960` virtual overrides, and `cwg990` aggregate / initializer-list constructors. Dependencies are Clang builtins (`__is_same`) and versioned diagnostics; risks are platform-conditional behavior in `cwg977` and dense cross-feature interactions that make this file a good entry point for sema regression debugging.

## `sources/llvm-project/clang/test/CXX/except/except.handle/p16.cpp`
- Tests catch-handler object semantics: unnamed catches copy-initialize a temporary, named catches instantiate destructor paths, and abstract types cannot be caught by value. Template `X<T>` deliberately fails in copy-ctor / dtor bodies to prove the correct path instantiates.
- `f()` distinguishes copy-construction via `catch (X<float>)` from destruction via `catch (X<int> xi)`, while `g()` checks abstract-class rejection for `catch (Abstract)`. Integration is sema-only; study note is that exception-declaration form directly changes which special members are instantiated.

## `sources/llvm-project/clang/test/CXX/except/except.spec/canonical.cpp`
- PR10087 regression ensuring canonical type machinery does not conflate exception specifications from unrelated templates. It builds minimal `std`-like types whose constructors use dependent `noexcept(...)`.
- Important symbols are `_is_nothrow_constructible`, `basic_string`, and `__map_value_compare` with out-of-class definitions repeating the same dependent `noexcept`. The test has `expected-no-diagnostics`; integration role is semantic type canonicalization rather than user-facing diagnostics.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p1.cpp`
- Parser and sema coverage for dynamic exception specifications, `noexcept`, and illegal mixing of the two. It also checks that `noexcept` arguments are constant expressions and that template instantiation surfaces division-by-zero or side-effecting expressions in specifications.
- Key namespaces are `dyn`, `noex`, `mix`, `PR11084`, and `FuncTmplNoexceptError`. Dependencies are C++11 exception-spec parsing and constant-expression evaluation; study focus is how exception-spec expressions are instantiated lazily but still participate in template diagnostics.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p11-2a.cpp`
- C++20 comparison-operator regression for P2002R0: defaulted `==`, `<=>`, and synthesized secondary comparisons compute implicit `noexcept` from the generated definition. It covers direct members, synthesized comparison categories, and ordering/equality operators declared later with mismatched specs.
- Important symbols include helper `DEF`, `std::strong_ordering`, and namespaces `Eq`, `Spaceship`, `Synth`, `Secondary`, and `DefineBeforeComputingExceptionSpec`. Integration is deep sema for defaulted comparisons; main risks are subtle order-of-instantiation bugs, especially the explicit check that definition happens before exception-spec computation.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p11.cpp`
- Minimal semantic check for “non-throwing” functions that still contain `throw`. `noexcept` and `throw()` bodies should warn, while `throw(int)` allows throwing another type at compile time.
- Symbols are just `f`, `g`, and `h`; the file is about warnings rather than hard errors. Study note: this is the classic “user can still write UB/termination-triggering code” rule for non-throwing specs.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p13-friend.cpp`
- Validates friend declarations whose exception specifications reference class members, including template instantiation timing. `N0` is the accepted case; `N1` intentionally trips a not-yet-instantiated `x` member inside a friend `noexcept(x)`.
- Important symbols are `friend void g() noexcept(x);` inside templated `A<T>`. Integration role is friend + template exception-spec instantiation ordering; risk is the noted `FIXME` that error emission depends on broader compilation state.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p13.cpp`
- Overload-resolution and specialization test for function templates with dependent exception specifications. It checks that only the selected primary template’s exception spec is instantiated when declaring explicit specializations or taking function addresses.
- Key namespaces `N0`–`N4` vary which overload should be chosen and whether a failing `T::y` lookup should fire. Integration is template deduction plus exception-spec matching; study note is that this file isolates a very specific “instantiate only winner” rule.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p14-ir.cpp`
- LLVM IR test for implicit special members inheriting `nounwind` when their generated constructor paths are non-throwing. It covers copy constructors and default constructors across bases with differing exception specs.
- Symbols `X0`–`X9` drive emitted constructors, and `FileCheck` asserts `nounwind` calls plus absence of `__cxa_call_unexpected` for non-throwing cases. Integration is CodeGen rather than diagnostics; study focus is how semantic exception specs lower into IR attributes and EH paths.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p14.cpp`
- Broad semantic test for implicit and defaulted special-member exception specifications: virtual destructors, copy assignment, default constructors with in-class initializers, move/copy behavior through const members, defaulted `noexcept(true/false)` redeclarations, and inherited constructors.
- Important symbols are `CA*`, `IC*`, `PR13381::X`, `PR14141::Derived*`, and `InhCtor::Derived*`. Dependencies span core special-member synthesis and `noexcept(...)`; risks are documented by explicit `FIXME` comments where Clang still approximates thrown-type sets.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p15.cpp`
- Tests the rule that deallocation functions are implicitly `noexcept`, regardless of whether the declaration is implicit or explicit. Conflicting redeclarations should warn or error depending on whether an explicit non-matching spec exists.
- Important symbols are global `operator delete` / `operator delete[]` overloads with varying signatures. Integration is declaration merging for special global operators; study note is that delete functions get bespoke exception-spec treatment unlike ordinary functions.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-dynamic-types.cpp`
- Validates which types may appear in dynamic exception specifications. Incomplete types, references to them, and `void` are rejected, while `void*` is allowed; template instantiation errors are intentionally not suppressed.
- `Incomplete`, `TEx`, and `DR437` / `DR437_out` are the anchor symbols. Integration role is old-style dynamic-spec semantic checking; useful as a compact map of “complete type required except pointer-to-void”.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-places-1z.cpp`
- C++17-only acceptance test showing that exception specifications may appear on any function declarator, including nested pointer declarators, template parameters, and `decltype` uses. It expects no diagnostics.
- Key symbols are `fp`, `fpp`, `h`, template `B<void() noexcept>`, and `new decltype(f)**`. Integration is parser/type-system evolution across standards; study note is that this contrasts directly with the pre-C++17 rejection cases in `p2-places.cpp`.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p2-places.cpp`
- Pre-C++17 placement rules for dynamic and `noexcept` specifications. It enumerates where specs are valid (functions, single-level function pointers, parameters) and where they are rejected (typedefs, deeper pointer nesting).
- Namespaces `dyn` and `noex` mirror each other for old and new syntax. Integration is parser/type declarator validation; study value comes from the side-by-side before/after language-rule comparison with `p2-places-1z.cpp`.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p3.cpp`
- Declaration-compatibility matrix for dynamic specs, `noexcept(true/false)`, bare declarations, and special operator-new compatibility. It uses repeated extern declarations and function pointers to force merge rules.
- Symbols `r1`–`r21`, `f17`, `equivalent`, and `missing` encode the compatibility table. Integration is declaration merging and type comparison; risks are visible in the `FIXME` note for a confusing missing-spec diagnostic on templates.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p4.cpp`
- Tests out-of-class definitions against prior declarations when implicit vs explicit exception specs differ. Ordinary members reject mismatches, while destructors and deallocation functions are accepted with warnings as an extension; templates do not get the extension.
- Key symbols are `S`, `T`, and templated `U<T>`, plus `PR17110` for interaction with `__attribute__((noreturn))`. Study note: this file captures Clang’s compatibility extension boundaries.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-delayed.cpp`
- Regression for delayed parsing / checking of exception specifications in nested class relationships. Most structs are accepted delayed-resolution cases; `F` is the negative case where an override becomes more lax.
- The important pattern is nested `X` / `Y` where `Y` appears inside the base’s `throw(Y)` before its full definition. Integration is override checking with incomplete-yet-soon-complete types.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-pointers.cpp`
- Assignment and initialization compatibility test for function pointers, references, pointer-returning functions, and member-function pointers under dynamic specs / `noexcept`. It also checks out-of-class member definition matching.
- Symbols `s1`–`s12`, `Str1::f`, and locals `t1`–`t12` encode the compatibility lattice. Integration role is type conversion checking; study note is that thrown-type “superset” rules apply, but nested function types must still match exactly.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p5-virtual.cpp`
- Virtual override compatibility matrix for dynamic specs and `noexcept`. `Base` defines permissive and restrictive cases; `Derived` shows legal narrowing and illegal relaxation, including inheritance-based thrown-type subsets.
- Important symbols are `f1`–`f16` for valid combinations and `g1`–`g10` for expected failures. Integration is virtual override sema; this is a canonical reference for “overrider must be no more throwing than base”.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p9-dynamic.cpp`
- CodeGen test for dynamic exception specs lowering to landing pads, filters, and unexpected/terminate paths. `throw(int)` should use a type filter plus `__cxa_call_unexpected`; `throw()` changes behavior pre/post C++17.
- Key symbols are `target`, `target2`, and external `external()`, with `CHECK-PRE17` vs `CHECK-17` branches. Integration is ABI-sensitive EH lowering, so this file matters for backend-visible semantics.

## `sources/llvm-project/clang/test/CXX/except/except.spec/p9-noexcept.cpp`
- LLVM IR test for `noexcept` EH lowering. A potentially throwing call inside `target() noexcept` must land in `__clang_call_terminate`, while `target() noexcept(false)` may be emitted as a plain call.
- Important symbols are `target`, `reverse`, and the `NR_NUW` attribute check. Study note: this is the `noexcept` analogue to `p9-dynamic.cpp`, focused on termination lowering rather than type filtering.

## `sources/llvm-project/clang/test/CXX/except/except.spec/template.cpp`
- Tiny instantiation test using pointer compatibility to force evaluation of template exception specs. `f1<N>` uses old dynamic syntax, `f2<N>` uses dependent `noexcept(N > 1)`.
- `t1`–`t4` are the observable checks. Integration is simple but useful: exception-spec instantiation can be tested without ever calling the template.

## `sources/llvm-project/clang/test/CXX/expr/expr.arith.conv/p2.cpp`
- Warning/error matrix for arithmetic, comparison, three-way comparison, conditional, and assignment between different enums and floating types. It is version-split to add `<=>` behavior in C++20 mode.
- Symbols are anonymous enums `E1`/`E2`, `double d`, and `bool b`. Integration is sema diagnostics with `-Weverything`; study note is that plain arithmetic/comparison often warns, while assignment / compound assignment becomes ill-formed.

## `sources/llvm-project/clang/test/CXX/expr/expr.ass/p9-cxx11.cpp`
- Tests where braced-init-lists are permitted with assignment operators and where they are not. It covers standard-like `complex`, overloaded assignment on `T`, and chained expressions where initializer lists appear on invalid operator sides.
- Important symbols are `complex<T>`, `T::operator=` / `operator+=`, and constants `k1` / `k2`. Integration is expression parsing plus overload resolution; main study point is that braced-init-lists work only in specifically permitted assignment contexts.

## `sources/llvm-project/clang/test/CXX/expr/expr.cast/p4-0x.cpp`
- No-diagnostic acceptance test for C++11 lvalue-to-rvalue / xvalue cast rules dropping cv-qualifiers in casts to rvalue references. It mixes base/derived object references and scalar references.
- Symbols `X`, `Y : X`, and `test_lvalue_to_rvalue_drop_cvquals` define the matrix. Integration is core cast semantics; this is a compact “accepted cases” companion to the richer negative tests elsewhere.

## `sources/llvm-project/clang/test/CXX/expr/expr.cast/p4.cpp`
- AST-shape test for C-style casts between base and derived references/pointers, specifically around “casting away constness” paths. `FileCheck` inspects the generated AST conversion kinds (`DerivedToBase`, `BaseToDerived`).
- `casting_away_constness` is the only function, with `A`, `B`, and `C : A, B` providing the hierarchy. Integration is AST correctness rather than user diagnostics.

## `sources/llvm-project/clang/test/CXX/expr/expr.cond/p4.cpp`
- Minimal acceptance test for conditional expressions mixing a const class object and integer zero. It verifies construction/conversion rules around `true ? a : 0`.
- `A` has both default and `int` constructors to make the conversion path explicit. Integration is basic sema; study note is that this is a standard-example style sanity check.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p2-0x.cpp`
- Large constant-expression conformance suite covering almost every banned core-constant-expression category: `this`, non-constexpr calls, undefined constexprs, recursion depth, UB, pointer arithmetic, null dereference, reinterpret casts, pseudo-dtors, inc/dec, `typeid`, new/delete, unspecified pointer comparisons, assignment, throw, and more. It is version-split between C++11 and C++20 where rules evolved.
- Important symbols are the many thematic namespaces (`UndefinedBehavior`, `LValueToRValue`, `References`, `TypeId`, `NewDelete`, `UnspecifiedRelations`, etc.) and dense `expected-note` trails. Integration is core constexpr evaluation; this file is high-value for studying evaluator diagnostics and standard-version deltas.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p3-0x-nowarn.cpp`
- Single acceptance test ensuring a large hexadecimal case label (`0x80000001`) does not warn when `-Wno-c++11-narrowing` is active.
- The only symbol is `f(int)`. Integration role is diagnostic suppression regression coverage, not semantics breadth.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p3-0x.cpp`
- Tests converted constant expressions used in enums, non-type template arguments, switch cases, and function-pointer conversions. It distinguishes allowed implicit conversion sequences from forbidden ones such as narrowing, floating conversion, or invalid member/function pointer conversions.
- Important symbols are `NonConstE`, `S::operator int`, scoped enums `EE`/`EEE`, template `Val`, and the `noexcept` function-pointer case. Integration is constexpr + conversion-sequence checking; study note is that this file clarifies which conversions are permitted in “converted constant expression” contexts.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p5-0x.cpp`
- Checks when literal class types can serve as integral constant expressions via conversion operators. It contrasts usable, explicit-only, incomplete, and ambiguous conversions across arrays, `new`, enums, `alignas`, and bit-fields.
- Important symbols are `std_example::A`, global `OK`, `Explicit`, `Ambiguous`, and the repeated ICE contexts (`new1`..`new4`, `alignas*`, `array*`). Integration is constexpr conversion selection; risk area is ambiguity between multiple integral conversions.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p5-26.cpp`
- C++2c-specific constexpr test for casts from `void*` inside constant evaluation. It checks newly accepted “similar type” object casts, qualifier-preserving rules, and still-rejected casts to unrelated or cv-dropping targets.
- Important symbols are `S`, `T : S`, `test()`, `err()`, and `cvp`. Integration is standard-version-dependent constexpr semantics; the study focus is the new C++26 relaxation and the precise remaining similarity restrictions.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p6-2a.cpp`
- C++20 constant-destruction and consteval regression file. It tests whether constexpr variables of class type have constant destruction, especially with mutable members, temporaries bound through references, and consteval function pointers.
- Important symbols are `Mutable*`, `Temporary`, and namespace `P1073R3`. Integration is constexpr object lifetime / destruction analysis; main risk area is subtle reads or writes through mutable state during destruction.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p6.cpp`
- Instantiation-control test for constexpr functions and variables in unevaluated operands. Plain `sizeof` should not instantiate most templates, but potentially constant-evaluated contexts using constexpr functions or constant-expression-usable variables must instantiate and diagnose.
- Key symbols are the `not_constexpr*` / `is_constexpr*` templates and `test()`. Integration is an important bridge between template instantiation policy and constant-evaluation rules.

## `sources/llvm-project/clang/test/CXX/expr/expr.const/p8-2a.cpp`
- C++20 regression for P1937R2: `consteval` functions inside otherwise unevaluated contexts should not be eagerly evaluated. It also checks generic `constexpr` / `consteval` functions with `decltype`.
- Important symbols are `bad_assert_copyable`, `assert_copyable`, `declval`, `add1`, and `add2`. Integration is constant-evaluation triggering rules; study note is that the whole file is about “unevaluated really means unevaluated”.

## `sources/llvm-project/clang/test/CXX/expr/expr.mptr.oper/p5.cpp`
- Exhaustive pointer-to-member-function cv-qualification test. It verifies that member function pointer calls respect the cv-qualification of both the member function type and the object expression, across pointer and reference forms.
- Important symbols are `X0::f0`..`f3` and `test_object_cvquals`. Integration is overload/call semantics for `.*` and `->*`; study value is the fully enumerated acceptance/error matrix.

## `sources/llvm-project/clang/test/CXX/expr/expr.mptr.oper/p6-0x.cpp`
- C++11 ref-qualifier test for pointer-to-member-function calls on lvalues vs rvalues. It covers unqualified, `&`, and `&&` member function pointer types.
- Symbols `l_pmf`, `r_pmf`, and helper templates `lvalue` / `xvalue` / `prvalue` drive the cases. Integration is sema for call viability after member-pointer binding.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.call/p4.cpp`
- Default-argument rule test for ordinary functions and parameter packs: a later parameter without a default makes earlier defaults ineffective for omitted arguments. Calls are used to surface arity diagnostics.
- Important symbols are `a`, `f`, and template parameter pack `T...`. Integration is parser + call-arity checking; study note is that parameter packs do not exempt the usual “once one parameter lacks a default, trailing omissions stop” rule.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.call/p7-0x.cpp`
- Variadic-call legality test in C++11. It checks when objects with non-trivial copy/destruction can be passed through `...`, plus rejection of `void` expressions and initializer lists as varargs.
- Important symbols are `X1`–`X4`, `vararg`, and `PR11131::f(...)`. Integration is ABI/safety diagnostics for variadic calls; main risk is runtime abort behavior for non-trivial types.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.const.cast/p1-0x.cpp`
- C++11 classification and validity test for `const_cast` to lvalue/rvalue references, including object vs pointer cases and bit-field operands. It verifies when the result is an lvalue vs xvalue and where binding from rvalues or bit-fields is forbidden.
- Key symbols are `test_classification`, struct `A` with volatile bit-fields, and `test(A&)`. Integration is cast semantic analysis; study note is that bit-field handling is a distinct rejection path, not just a general reference-binding failure.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.dynamic.cast/p3-0x.cpp`
- Focused C++11 test for `dynamic_cast` to rvalue reference type, including the requirement that the source have complete class type. The incomplete `Z` case must fail.
- Symbols are `X`, `Y`, `Z`, and `test`. Integration is dynamic-cast semantic checking for new C++11 forms.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.ref/p3.cpp`
- Tiny acceptance test for `->` on an array of class objects decaying to pointer, inside a template. `n->lhs` should work when `n` is `Node<T>[1]`.
- `Node<T>::splay` is the only meaningful symbol. Integration is basic member-access / array-to-pointer decay sanity coverage.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.reinterpret.cast/p1-0x.cpp`
- C++11 value-category test for `reinterpret_cast` to references. It confirms function rvalue-ref casts yield lvalues, object rvalue-ref casts yield xvalues, and raw prvalues cannot be cast directly to reference types.
- Important symbols are `f`, `xvalue<char>()`, and `test_classification`. Integration is cast semantic classification, especially after DR1268.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.reinterpret.cast/p2.cpp`
- Qualifier-preservation test for `reinterpret_cast` through nested pointer-to-member types. It shows that casting away constness is rejected or warned even across very different member-pointer shapes.
- The single function `f` uses deeply nested member-pointer types as stress cases. Integration is qualification-conversion analysis; study note is that Clang even diagnoses pathologically unrelated member-pointer reinterpretations.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.static.cast/p3-0x.cpp`
- C++14 test for casting glvalues to rvalue references when base-class conversions, private inheritance, or ambiguous inheritance are involved. It covers accepted public-base casts plus diagnostics for inaccessible or ambiguous bases, including in templates and constant-evaluated contexts.
- Important symbols are `A`, `B : A`, and namespace `GH121429` with `C` and `D`. Integration is `static_cast` reference-compatibility plus access control; study focus is how explicit cast syntax still obeys base accessibility and ambiguity.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.static.cast/p3-p4-0x.cpp`
- Companion C++11 file testing `static_cast<T&&>(e)` via both direct reference-compatible casts and “invented temporary” conversion rules. It mixes real objects, conversion operators, prvalues, and cv-mismatch failures.
- Symbols `C::operator A&&`, `D::operator B`, and `test` cover the cases. Integration is core static-cast rule partitioning between paragraph 3 and paragraph 4 behavior.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.static.cast/p7.cpp`
- C++17 test for function-pointer `static_cast` involving `noexcept`. Casting from potentially throwing to non-throwing is rejected, while the reverse is allowed.
- Symbols are global pointers `p` and `q` and function `f()`. Integration is function-pointer conversion semantics after `noexcept` became part of the type.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.static.cast/p9-0x.cpp`
- Acceptance test for explicit casts from scoped enums to arithmetic types and a small `addressof` regression using enum references. It expects no diagnostics.
- Important symbols are `enum class EC` and `PR9107::addressof`. Integration is plain cast viability and a library-style corner case.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.type.conv/p1-0x.cpp`
- Simple C++11 test for functional-style type conversions written with `decltype(...)`. It exercises construction of `foo`, assignment from a `decltype(foo())` temporary, and scalar conversion via `decltype(3)`.
- The only symbols are `foo` and `func(foo&)`. Integration is parser/type deduction correctness for `decltype` in explicit conversion syntax.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.type.conv/p1-2b.cpp`
- C++23 diagnostics for functional-style casts to `auto`. It checks allowed single-expression forms and rejects empty, overloaded, nested-brace, parenthesized-init-list, and multi-expression initializers.
- Symbols are `foo(T)`, struct `A`, and `diagnostics()`. Integration is new C++23 placeholder-type conversion syntax; study point is that the deduction rules are intentionally narrow.

## `sources/llvm-project/clang/test/CXX/expr/expr.post/expr.type.conv/p1.cpp`
- C++17 deduction-guide test using `A{...}` in explicit type-conversion form. One construction succeeds, the mixed `int`/`double` initializer fails due to conflicting deduction.
- Key symbols are class template `A` and its guides. Integration is CTAD in functional-style / braced conversion contexts.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.general/p12-0x.cpp`
- Tests use of non-static members in member declarations, unevaluated operands, and `typeid`. It distinguishes allowed member-name references like `sizeof(S::m)` from forbidden evaluated uses such as `&nonexistent` or accessing a data member in a static member function.
- Important symbols are `S`, `T`, and the `typeid` examples with `Poly`. Integration is name lookup and “unevaluated but still constrained” semantics for member access.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.general/p3-0x.cpp`
- Rich `this`/member lookup test in trailing return types and `noexcept`, both for concrete and templated classes. It also covers friend functions inside templates, static-member misuse of `this`, and several PR regressions.
- Important symbols are `A::g1/g2`, `C<T>::g1`..`g8`, `PR14263::X::g`, `PR15290::add_to_v`, and `Static::X1/X2`. Integration is dependent-name lookup with implicit object members; risk lies in subtle declaration-context rules.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.general/p4-0x.cpp`
- Focuses on where `this` is usable in member declarations and lambda captures inside default member initializers. It rejects `decltype(this)` and `sizeof(this)` in class scope but allows `this` in initialized member expressions and nested lambdas.
- Symbols are `S` and `CaptureThis::X`. Integration is parsing/semantic context tracking for `this`.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.general/p8-0x.cpp`
- Extensive `decltype`-nested-name-specifier test. It covers member lookup through `decltype(expr)::inner`, constructor/destructor naming, invalid dependent names, enum underlying types, and template instantiation failures.
- Important symbols live in `PR10127`, especially `outer::middle::inner`, `str`, and template `templ<T>`. Integration is parser + name lookup around `decltype` as a scope qualifier; study note is that this file maps many accepted and rejected grammar forms.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/expr.prim.id.general/p4.cpp`
- Template instantiation regression showing that `T::x` names a non-static data member and cannot be used as a plain value in a dependent context. Operator `&` overloads are present to ensure parsing does not hide the issue.
- Symbols are `A::x`, overloaded `operator&`, and `B<T>::f`. Integration is id-expression semantic classification under template substitution.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/expr.prim.id.qual/p3.cpp`
- Tests out-of-class definitions using alias templates in declarative nested-name-specifiers. Clang warns that an alias template cannot name the declarative qualifier, except for the explicit specialization form that no longer depends on template parameters.
- Important symbols are `A`, alias `B`, `N::D`, and alias `N::E`. Integration is parser/sema for qualified-id declarations.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/mixed-constraints.cpp`
- Small C++20 constraints test where both the template-head constraint and trailing requires-clause must succeed. `foo<T>` requires a size range and then a stricter upper bound.
- `foo<char>`, `foo<char[9]>`, and `foo<char[20]>` deliberately demonstrate different failure notes. Integration is constraint diagnostics quality rather than syntax breadth.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/p3.cpp`
- Broad concept-usage test for concept ids as expressions, atomic constraint typing, short-circuiting, template-template concept predicates, fold-based concepts, access checking, and pack misuse. It also validates that concept specializations are `bool`.
- Important symbols are `C1`–`C9`, `Same`, `OneOf`, `T3`, `Large`, `AccessPrivate`, and `invoke`. Integration is core constraints evaluation and diagnostics; this is a major reference file for concept semantics.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/p4.cpp`
- Tests taking references to constrained functions, methods, and operators when constraints are unsatisfied. It proves constraint checking happens before body instantiation and also affects `decltype` and function-pointer formation.
- Important namespaces are `functions`, `methods`, and `operators`, with constrained members `foo`, `bar`, `baz`, and `operator-`. Integration is qualified-id lookup filtered by constraints.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/default-arguments.cpp`
- Lambda default-argument conformance and template-instantiation test. It covers valid defaults, missing trailing defaults, forbidden references to parameters or enclosing locals, and instantiation of default expressions only when used.
- Important symbols are `l1`, `l2`, `l3`, `NoDefaultCtor`, and template helpers `defargs_in_template_unused` / `defargs_in_template_used`. Integration is lambda call-operator synthesis plus default-argument instantiation timing.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/expr.prim.lambda.capture/p17.cpp`
- C++20 pack-expansion capture test. It covers pack captures by copy and init-capture (`args...`, `...xs = move(args)`), mutation inside lambdas, nested pack captures, and rejection of spurious ellipsis when no pack exists.
- Important symbols are `std_example::f`, `f(int,T...)`, `nested`, and the invalid `q = [...x = 0]`. Integration is lambda capture parsing plus pack-expansion semantics.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/expr.prim.lambda.capture/p5.cpp`
- C++20 shadowing diagnostics for lambda captures, parameters, and template parameters. It rejects a parameter shadowing an explicit capture and a template parameter shadowed by an init-capture name.
- Symbols are `g` and `h` inside `f()`. Integration is name lookup / redeclaration diagnostics within lambda introducers and parameter lists.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/expr.prim.lambda.closure/p3.cpp`
- Constrained generic-lambda call-operator test. It verifies overload candidate rejection messages for `requires` clauses on generic lambdas with single and pack parameters.
- Important symbols are `l1` and `l2` and their failing calls. Integration is lambda closure template `operator()` constraints.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p10.cpp`
- Tests explicit capture diagnostics: capturing overload sets, globals, ambiguous names, misspellings, and reaching-scope rules for nested local classes inside lambdas. It ensures only automatic-storage variables in the immediately reachable scope are capturable.
- Important symbols are `GlobalVar`, `AmbiguousVar`, `X0::explicit_capture`, and `test_reaching_scope`. Integration is capture-name lookup and scope modeling.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p11-1y.cpp`
- C++14 init-capture regression suite. It checks name hiding by init-captures, copy vs direct-init behavior, bad initializers (void, overload sets, packs), temporary lifetime, and template-instantiation diagnostics through init-captures.
- Important symbols are `with_float`, `ExplicitCopy`, `bad_init_*`, `a_copy`, `a`, `s`, and `instantiate_test`. Integration is lambda init-capture parsing, lifetime analysis, and template substitution.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p11.cpp`
- Simpler C++11-era reaching-scope test: a nested lambda inside a local class cannot implicitly capture an enclosing function variable unless that variable is capturable from the immediately enclosing lambda.
- The only symbols are `local`, `local_static`, and the nested lambdas in `test_reaching_scope`. Integration is scope/capture diagnostics.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p12.cpp`
- Tests `this` capture legality, immediate-enclosing lambda rules, and multi-level implicit-capture failures. It also checks interaction with member access in nested classes and with explicit/default captures.
- Important symbols are `ReachingThis`, `immediately_enclosing`, and `f1`’s nested lambdas. Integration is capture propagation rules; this is a key file for “which lambda owns the capture”.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p13.cpp`
- Covers lambdas in default arguments. Capturing lambdas are generally forbidden there, except for cases using globals or only unevaluated uses like `sizeof i`; C++17 structured bindings add more default-argument capture diagnostics.
- Important symbols are `g1`–`g7`, `global_array` structured bindings, and `lambda_in_default_args`. Integration is default-argument semantic restrictions intersecting lambda capture rules.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p14.cpp`
- Capture-by-copy tests for non-copyable, non-const-copyable, arrays, abstract types, incomplete types, and closure layout. It also checks that capture objects become fields with expected size/layout.
- Important symbols are `NonCopyable`, `NonConstCopy`, `CopyCtorDefault`, `ExpectedLayout`, `ExpectedThisLayout`, and namespaces `rdar14468891` / `rdar15560464`. Integration is lambda closure synthesis and capture object construction.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p15-star-this-capture.cpp`
- C++17 `[*this]` capture test emphasizing that star-this performs a copy of the enclosing object. Deleted copy constructors, read-only captures, and returning lambdas that reference local state produce the expected failures/warnings.
- The important symbol is `NonCopyable::foo` with lambdas `L`, `M`, `M2`, `M3`. Integration is new capture form semantics and lifetime analysis.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p15.cpp`
- Acceptance-only test for capture-by-reference of non-copyable objects and arrays. It exists as the contrast case to the by-copy failures in adjacent files.
- Symbols are `NonCopyable`, `nc`, `ncr`, and `array`. Integration is basic closure-field generation for reference captures.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p16.cpp`
- Nested-lambda capture test for deleted vs non-const copy constructors and constness of by-copy captures. It also shows that a by-copy capture becomes `const` inside non-mutable lambdas, affecting reference binding.
- Important symbols are `X`, nested `[x]` / `[&x]` lambdas, and integer `a`. Integration is capture object type qualification across nesting levels.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p18.cpp`
- `decltype` behavior for captures and references. It distinguishes the declared type of captured entities from the type of parenthesized expressions, including mutable nested lambdas.
- Important symbols are helper `is_same`, `r`, `ir`, `irc`, and the three lambdas in `f3()`. Integration is type deduction / value-category semantics of capture members.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p19.cpp`
- Closure special-member-function behavior test. A capturing lambda lacks a default constructor, has deleted copy/move assignment, but supports copy and move construction.
- Important symbols are `MoveOnly`, `lambda1`, and `lambda2`–`lambda6`. Integration is closure-type special-member synthesis.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-generic-lambda-1y.cpp`
- C++14 generic-lambda test covering prvalue binding, unevaluated operands, `typeid`, and implicit capture failures in generic lambdas. It mirrors the non-generic `p2.cpp` behavior with placeholder parameters.
- Important symbols are `prvalue()`, `unevaluated_operand`, and polymorphic `P`. Integration is generic lambda parsing plus the same unevaluated-operand rules as ordinary lambdas.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-template-parameter.cpp`
- Small C++17 restriction test: a lambda expression cannot appear directly in a non-type template argument context here.
- The only symbol is `Nothing<[]() { return 0; }()>`. Integration is context restrictions on lambda expressions.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2.cpp`
- Core C++11 lambda prvalue and unevaluated-operand regression. It checks binding of temporaries, `typeid` / `sizeof` restrictions, and when odr-use of captures in unevaluated contexts still instantiates copy constructors.
- Important symbols are `Boom<T>`, `odr_used`, and polymorphic `P`. Integration is a mix of lambda capture semantics and unevaluated-context instantiation rules.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p20.cpp`
- Acceptance test showing lambda closure types can have their destructors named and invoked via templates like ordinary class types.
- Symbols are `destroy(T*)` and local `lambda`. Integration is object model completeness for closure types.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p21.cpp`
- Acceptance test for direct-initialization of a capture from a type with an explicit copy constructor. It proves lambda capture uses direct-initialization semantics here.
- Symbols are `DirectInitOnly` and `direct_init_capture`. Integration is capture construction rule coverage.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p23.cpp`
- Parameter-pack capture and init-capture suite. It covers correct pack expansion syntax (`values...`, `&values...`, `...as = args`) and many malformed forms, plus interaction with generic lambdas and outer expansions.
- Important symbols are `do_print`, `bogus_expansions`, `std_example`, `variadic_lambda`, and `init_capture_pack_*`. Integration is parser correctness for one of the densest lambda syntaxes.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p3.cpp`
- Tests that lambda closure types are non-aggregates and only become literal types in C++17. It rejects brace initialization with arbitrary values and conditionally rejects `constexpr auto literal = []{}` before C++17.
- Symbols are `lambda`, `lambda2`, and `literal`. Integration is closure-type object-model evolution across language versions.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p4-cxx14.cpp`
- C++14/C++20/C++23 return-type deduction matrix for generic lambdas. It checks `auto`, `auto&`, and `decltype(auto)` return forms, dangling reference warnings, stricter C++23 errors, and multi-return deduction conflicts.
- Important symbols are `M`, `MRef`, `MPtr`, `MDeclType`, and helper tests `test_explicit_auto_return`, `test_multiple_returns`, `test_no_parameter_list`. Integration is lambda `operator()` return deduction across standards.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p4.cpp`
- C++11/C++14 return-type deduction and explicit result-type checks for lambdas, including void-return inference, class returns, incomplete result types, and VLA return rejection.
- Important symbols are `infer_void_return_type`, `infer_X_return_type`, `Incomplete`, and `test_result_type_tpl`. Integration is lambda declarator result-type formation.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p5-generic-lambda-1y.cpp`
- C++14 generic-lambda behavior suite: recursive self-passing patterns, overload sets built from lambdas, return type deduction, SFINAE vs hard instantiation failures, nested lambdas, and placeholder parameter interactions.
- Important symbols are `Fact`, `overload`, `NumParams`, `Base`, `glambda`, and the `test_*` namespaces. Integration is generic-lambda template operator instantiation.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p5.cpp`
- Tests lambda declarator attributes, constness/mutability of `operator()`, default arguments, and exception specifications. It also ensures closure call operators are not volatile / virtual.
- Important symbols are `nrl`, `bogus_override_if_virtual`, `l`, `ml`, and `test_exception_spec()`. Integration is closure call-operator declaration formation.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p6.cpp`
- Conversion-to-function-pointer tests for lambdas. Empty-capture lambdas convert, capturing lambdas do not, volatile closures fail conversion, and `noexcept` affects target pointer compatibility; generic lambdas are rejected for specific `noexcept` pointer targets in newer standards.
- Important symbols are `fp1`–`fp6` and local lambdas in `test_conversion` / `test_no_conversion`. Integration is synthesized conversion function behavior.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p7.cpp`
- Checks analysis-based warnings inside lambda bodies and the semantic type of captured variables under const / mutable / reference capture modes. It also exercises implicit `this` usage inside a lambda in `S1::f`.
- Important symbols are `check_const_int`, `test_capture_constness`, and `S1`. Integration is both static analysis warnings and capture-type modeling.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p8.cpp`
- Capture-list syntax and duplication diagnostics: repeated captures, explicit captures with defaults, `this` duplication, and C++20 `[=, this]` extension warnings.
- Important symbols are `X0::explicit_capture` and `S2::f`. Integration is lambda introducer parsing and duplicate-capture checking.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p9.cpp`
- Single regression asserting that lambda-to-function-pointer conversion is itself `noexcept` in C++17.
- The only symbol is `lambda` inside `test_noexcept()`. Integration is type-system modeling of the synthesized conversion operator.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/templates.cpp`
- Template-heavy lambda regression file. It checks attributes, calls with dependent zero/null arguments, captures with user-defined types, return-type inference, use through higher-order templates, unevaluated `typeid`, nested captures with non-const copy ctors, and non-local lambda instantiation in variable initializers, defaults, and member initializers.
- Important symbols are `captures`, `infer_result`, `accept_lambda`, `p2::Boom`, `p5::double_capture`, and `NonLocalLambdaInstantiation::{X,defaults,X2}`. Integration is broad template instantiation behavior for lambda-generated entities.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/compound-requirement.cpp`
- C++20 requires-expression tests for compound requirements `{ expr }`, optional `noexcept`, and trailing type constraints. It exercises substitution failure in both expressions and return-type requirements, value categories, and access checking inside return-type concepts.
- Important symbols are templates `r1`–`r11`, concepts `Same`, `Large`, and the `std_example` / `access_checks` namespaces. Integration is constraint normalization and diagnostic quality for compound requirements.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/equivalence.cpp`
- Redeclaration-equivalence test for requires-clauses. It varies type requirements, expression requirements, nested requirements, parameter lists, and order to show which syntactic/semantic changes produce “requires clause differs”.
- Important symbols are `r1`–`r13` and concepts `C1`/`C2`. Integration is template redeclaration matching; study note is that this file is about structural equivalence, not satisfiability.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/nested-requirement.cpp`
- Tests nested requirements `requires <constraint>;` inside requires-expressions, including satisfaction diagnostics, substitution failures, short-circuiting behavior, and some known FIXME cases. It also includes a no-crash regression for malformed deduction-guide syntax.
- Important symbols are `r1`–`r4`, `std_example::{C1,C2,D}`, `SubstitutionFailureNestedRequires::*`, and `no_crash_D138914::j`. Integration is constraint evaluation inside nested requirements.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/p3.cpp`
- Small standard-example file for requires-expressions used as constraints on templates and functions. It demonstrates type requirements plus expression requirements in concepts and directly on function templates.
- Important symbols are `convertible_to`, concept `R`, struct `S`, concept `C`, and functions `add` / `add2`. Integration is basic front-door constraints syntax with user-facing notes.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/requires-expr.cpp`
- General requires-expression tests covering simple, nested, type, and compound requirements; boolean type of `requires`; unevaluated-context behavior; dependent invalid members; and parser diagnostics for illegal `void` parameters.
- Important symbols are `same_as`, `Y::r`, templates `r1`–`r4`, and namespace `GH109538`. Integration is the umbrella sanity file for raw requires-expression parsing/evaluation.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/simple-requirement.cpp`
- Tests simple requirements `expr;` inside requires-expressions, including invalid expressions, deleted overloads, construction expressions, polymorphic `typeid` becoming potentially evaluated, and nuanced access control in requires, concepts, and trailing requires-clauses.
- Important symbols are `r1`–`r7`, `std_example::C`, and the large `access_checks` namespace. Integration is simple-requirement semantics plus access-check timing; this file is especially useful for comparing hard errors vs substitution failure.

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.req/type-requirement.cpp`
- Exhaustive type-requirement test for `typename ...;` inside requires-expressions. It covers alias templates, class templates, member types, non-type confusion, ambiguous lookup, incomplete types, constrained templates, variable templates misused as types, and dependent member templates.
- Important symbols are `identity_t`, `identity`, `r1`–`r9`, `chars_only`, `F`, `G`, `H`, `I`, and the `std_example` / `PR48656` namespaces. Integration is type-requirement lookup and substitution behavior; risks are mostly in subtle distinction between invalid type names, constraint failures, and hard syntax errors.
