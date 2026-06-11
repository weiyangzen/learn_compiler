## `sources/llvm-project/clang/test/SemaCXX/pseudo-destructors.cpp`
Sema regression test for pseudo-destructor parsing, lookup, and type checking under `-std=c++11` with `-verify`. Important symbols are `cv_test`, `AliasTemplate`, `TwoPhaseLookup::*`, and the many `expected-error` sites covering destructor name lookup, scalar vs non-scalar destruction, alias templates, pointer-vs-dot access, and dependent lookup. It integrates with Clang’s destructor-expression and two-phase lookup logic; risk areas are duplicate cases, dependent names, and extension-sensitive diagnostics around template / pseudo-destructor syntax.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-incomplete-virtual-member-function-return-arg-type.cpp`
Tests pointer-auth-enabled semantic checks when taking addresses of virtual member functions whose return or parameter types are incomplete, across Apple and GNU AArch64 triples. Key symbols are `S::virtual0/1/2/3`, `S2<T>::virtual0`, and the address-of expressions that distinguish valid nonvirtual uses from invalid virtual uses. Integration role is Sema for ptrauth call signing metadata on member-function pointers; main risk is delayed instantiation and different diagnostics between templated and non-templated virtual members.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-nested-incomplete-types.cpp`
Crash-resilience test combining `-fptrauth-intrinsics`, forced preprocessing errors, and trivially relocatable queries so template instantiation is skipped after hitting the error limit. Symbols are small holder structs (`test_polymorphic`, `test_struct`, `test_struct2`, `test_subclass`) plus `__is_trivially_relocatable` uses. Its integration role is “don’t crash when prior errors short-circuit later semantic work”; study note is that the leading invalid `#` directives are intentional harness setup, not feature coverage.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-qualifier.cpp`
Broad semantic test for `__ptrauth` qualifiers on pointers, unions, constexpr evaluation, lambdas, concepts, and assignment compatibility. Macros `AQ`, `AQ2`, and `IQ` define the qualifier variants; important scenarios are deleted union special members, composite-type formation, call diagnostics, lambda capture type deduction, constrained templates, and constexpr assignment failure in `test_ptrauth_conflict`. This is central coverage for qualifier-aware type system behavior under ptrauth; risk is high diagnostic coupling because one qualifier rule affects overload resolution, triviality, constexpr, and concepts at once.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-sign-constant.cpp`
Small negative test for `__builtin_ptrauth_sign_constant` in constant expressions. The only substantive symbol is `compare_result`, which asserts that comparing the signed opaque address against `&n` is not a constant expression. Integration role is constexpr diagnostics for ptrauth intrinsics; study note is that the test is intentionally minimal and targeted at opaque-address semantics.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-template-parameters.cpp`
Exercises ptrauth qualification through template parameters and template non-type arguments used inside `__ptrauth(...)`. `G<T>` rejects double-qualification, `Indirect<T>` records instantiation notes, and `TemplateParameters<K,A,D>` checks that only accepted constant-expression forms are allowed in ptrauth arguments. Integration role is template substitution and attribute argument validation; the main risk is that future loosening of constant-expression rules will require updating both expectations and comments.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-triviality.cpp`
Trait matrix for how ptrauth-qualified pointers and ptrauth-vtable-pointer attributes affect trivial construction, assignment, copyability, relocatability, and equality comparability. Key macros are `AQ`, `IQ`, `AA`, `IA`, `PA`; key types are `S1`–`S7`, `Holder<T>`, and `MultipleInheriter<Bases...>`. It integrates with ABI-relevant type traits and vtable-pointer authentication rules; study note is that deprecated `__is_trivially_relocatable` and newer `__builtin_is_cpp_trivially_relocatable` are both checked to catch divergence.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-type-discriminator.cpp`
Validates `__builtin_ptrauth_type_discriminator` and its relation to mangled-name string discriminators for member-function and function types. Important symbols are `dependentOperandDisc<T>()`, `S::foo`, and discriminator constants `d0`–`d5`, plus negative calls on values, arrays, and pointer types. Integration role is constexpr builtin evaluation and target gating for pointer authentication; risk lies in hardcoded numeric discriminator values, which are precise but brittle if encoding rules change.

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-type-traits.cpp`
Exhaustive no-diagnostics test of legacy and newer type traits under `__PTRAUTH__` and ptrauth-vtable attributes. Macros gate behavior (`PTRAUTH_ENABLED`, `ADDR_DISC_ENABLED`) and types cover address-discriminated scalars, fields, base classes, and embedded polymorphic objects, with many `static_assert`s on POD, triviality, relocatability, cloneability, and object representation. Integration role is ABI-facing semantic consistency across targets with and without ptrauth; study note is that the file doubles as specification-by-example for which traits flip under address discrimination.

## `sources/llvm-project/clang/test/SemaCXX/ptrtomember-overload-resolution.cpp`
Positive test for pointer-to-member overload ranking, specifically standard conversion ranking across inheritance chains. Symbols `f`, `g`, `pmfa/pmfb/pmfc`, and `X::operator pmf*` check that `&A::Ai` selects the better target and that `B::* -> C::*` beats `A::* -> C::*`. Integration role is overload resolution correctness in Sema; risk is low but the inheritance ladder is easy to misread, so it is useful study material for standard ranking rules.

## `sources/llvm-project/clang/test/SemaCXX/ptrtomember.cpp`
Negative test for misuse of member pointers: calling data members as functions, taking addresses of bit-fields, and referring to member functions without invoking them. Important symbols are `foo`, `pf/anon_pf`, and `f3`, which trigger distinct diagnostics for bit-fields, non-static member functions, and invalid casts from member function expressions. Integration role is basic member-pointer semantic checking; study note is that many failures are phrased as “must be called,” so this file helps distinguish expression formation from invocation.

## `sources/llvm-project/clang/test/SemaCXX/qual-id-test.cpp`
Covers qualified-id lookup in member access expressions, including base qualification, `operator->`, template instantiation, and scope ambiguities across C++98/C++11 modes. Important symbols are `A::sub`, `A::B::base`, `fun`–`fun6`, and the later PR cases around qualified typedef redeclaration and invalid static-member use. Integration role is Sema lookup and diagnostic quality for qualified member access; main risk is standard-version sensitivity, explicitly tracked with conditional expected notes in pre-C++11 mode.

## `sources/llvm-project/clang/test/SemaCXX/qualification-conversion.cpp`
Focused test for qualification conversions on raw pointers, member pointers, and array pointers. Functions `quals*`, `mquals*`, and `aquals*` encode the accepted and rejected conversions, especially the “multi-level qualification conversion” cases that stop being viable at deeper indirection. Integration role is conversion sequence checking in overload resolution; study note is that the test is compact but maps directly to the standard’s qualification-conversion rules.

## `sources/llvm-project/clang/test/SemaCXX/qualified-id-lookup.cpp`
Regression coverage for namespace/type/function name collisions and qualified lookup into nested scopes, including defining methods outside the class and incomplete-type misuse inside a class definition. Key symbols are `Ns::f`, `Ns::Enumerator`, `N::f1` as both function and struct, `Undef`, and the later PR namespaces. Integration role is qualified lookup, overload declaration merging, and incomplete-type diagnostics; risk areas are same-name function/type coexistence and parser recovery near trailing invalid qualified-ids.

## `sources/llvm-project/clang/test/SemaCXX/qualified-member-enum.cpp`
Tiny no-diagnostics crash test ensuring qualified lookup of an anonymous enum member through a temporary object (`A().A::LABEL`) is accepted. The only relevant symbol is `A::LABEL`. Integration role is parser/Sema robustness around qualified members on prvalues; study note is that its value is in non-crash coverage rather than breadth.

## `sources/llvm-project/clang/test/SemaCXX/qualified-names-diag.cpp`
Diagnostic-quality test for printing deeply qualified names and incomplete-type references in errors. It uses `foo::wibble::x`, `::foo::wibble::bar::wonka::x::y`, and `bar::incomplete` to force readable types in binary-operator and `sizeof` diagnostics, plus a fully-qualified pointer-to-member declaration at file scope. Integration role is user-facing diagnostic formatting; risk is mostly churn in pretty-printing output.

## `sources/llvm-project/clang/test/SemaCXX/range-for-lifetime-cxx23.cpp`
Positive C++23 test that range-for over a temporary subobject (`getData()[0]`) does not trigger dangling diagnostics. Minimal local `std::vector` and `std::string` stand-ins make the lifetime rule explicit without library dependencies. Integration role is lifetime analysis / warning suppression for the C++23 range-for model; study note is that this is policy coverage, not container semantics coverage.

## `sources/llvm-project/clang/test/SemaCXX/rdar42746401.cpp`
Parser recovery regression for an invalid qualified class member definition involving an incomplete class and a prefixed `::b<0>`. Key symbols are forward-declared `b` and incomplete `c`, with the malformed `struct c::d` line carrying both expected errors. Integration role is robust error recovery for malformed out-of-class declarations; risk is parser ambiguity around leading `::template-id` syntax.

## `sources/llvm-project/clang/test/SemaCXX/recovery-expr-type.cpp`
Large regression suite for recovery-expression typing: it verifies suppressed follow-on diagnostics and non-crashing behavior after many different primary semantic failures. Important namespaces `test0`–`test16` cover deleted destructors, failed overloads, constexpr failures, incomplete templates, invalid value categories, and default-argument recovery. Integration role is error-recovery infrastructure across Sema and constexpr; study note is that comments often state the precise secondary diagnostic policy being tested.

## `sources/llvm-project/clang/test/SemaCXX/recursive-lambda.cpp`
No-diagnostics test that recursive generic lambdas instantiated with different template arguments do not corrupt `LocalInstantiationScope`. Key symbols are `Number<v>`, `fun1`, and nested lambda `f(fs, i)` recursing from `Number<1>` to `Number<0>`. Integration role is template instantiation bookkeeping for lambdas; risk is assertion regressions rather than user-visible diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/redeclared-alias-template.cpp`
Checks alias-template redeclaration rules, including mismatched underlying types, mismatched template parameter counts, equivalent dependent forms, and downstream lookup impact. Important symbols are alias templates `A`, `B`, `FInt`, `SXRInt`, and `FilterLookup::f`. Integration role is declaration merging and canonicalization for alias templates; study note is that the “ok, redeclaration” case shows normalization through `typename` and template aliases.

## `sources/llvm-project/clang/test/SemaCXX/redeclared-auto.cpp`
Negative test for redeclarations involving deduced `auto` variables, including globals, static data members, and extern declarations without initializers. Symbols `a`, `b`, `S::a`, and `S::b` cover redefinition and deduced-type mismatch scenarios. Integration role is `auto` deduction plus redeclaration checking; risk is that diagnostics depend on whether the earlier declaration fixed the type or only declared storage.

## `sources/llvm-project/clang/test/SemaCXX/redefine_extname.cpp`
Single-purpose test that `#pragma redefine_extname` is ignored for C++ functions and warns accordingly. The only symbol is `foo_cpp`, whose out-of-line definition triggers the warning. Integration role is pragma handling and language-mode gating; ABI relevance is explicit because the pragma changes external symbol names in C but must not in C++ here.

## `sources/llvm-project/clang/test/SemaCXX/redundant-out-of-line-static-constexpr-member-def-diag.cpp`
C++17 diagnostic test for redundant out-of-line definitions of `constexpr` static data members. `A::n` and `A::m` deliberately use two spelling forms (`constexpr int` and `const int`) to ensure both warn under the deprecated redundant-definition rule. Integration role is standard-version-sensitive deprecation diagnostics; study note is that warning policy is validated even under `-Werror` with selective downgrade.

## `sources/llvm-project/clang/test/SemaCXX/ref-init-ambiguous.cpp`
Tests ambiguous reference initialization via multiple conversion operators and CWG2352 qualification-ordering behavior. Core symbols are `A::operator E2&`, `B::operator E2&`, derived `C`, and the overload sets `f`, `g`, `h1`, `h2` in namespace `CWG2352`. Integration role is overload resolution and reference binding ranking; risk lies in subtle standard defect-report behavior that can change ambiguity outcomes.

## `sources/llvm-project/clang/test/SemaCXX/references.cpp`
Wide coverage for reference declarations, binding rules, cv/ref collapsing, arrays/functions as references, reference members, vector element binding, self-reference initialization, and template corner cases across language modes. Key symbols include `test3`–`test10`, `RefCollapseTypePrinting::*`, and many expected errors on invalid bindings and duplicate type aliases. Integration role is baseline Sema for references; study note is that this file mixes normative rules with historical crash/regression tests, so it is useful as a survey.

## `sources/llvm-project/clang/test/SemaCXX/reinterpret-cast.cpp`
Comprehensive semantic and warning test for `reinterpret_cast`, including allowed self-casts, pointer/integer conversions, const-correctness, refs, member pointers, bit-fields, vector elements, and the `-Wundefined-reinterpret-cast` warning on suspicious dereferences. Important clusters are `self_conversion`, `constness`, `memptrs`, `dereference_reinterpret_cast`, and `templated::*`. Integration role is cast legality plus UB-oriented diagnostics; risk is high because the file spans parser, type system, and analysis-style warnings.

## `sources/llvm-project/clang/test/SemaCXX/reinterpret-fn-obj-pedantic.cpp`
Pedantic-mode test that function-pointer/object-pointer casts via `reinterpret_cast` are accepted only as an extension and warn both directions. Symbols are minimal: `fnptr`, `fp`, and `vp`. Integration role is extension diagnostics in cast semantics; ABI/tooling relevance is obvious because it touches representation-converting casts.

## `sources/llvm-project/clang/test/SemaCXX/remove-nested-immediate-invocation-crash.cpp`
Deliberately malformed reduced testcase for a crash in nested immediate-invocation cleanup under GNU C++20. There are no stable semantic symbols beyond the broken template/alias fragments; the value is entirely in parser/semantic recovery through a sequence of syntax errors. Integration role is crash prevention after invalid consteval/immediate-invocation constructs.

## `sources/llvm-project/clang/test/SemaCXX/requires-nested-non-constant.cpp`
Targeted C++23 concepts test for a nested requirement that depends on a non-constant function parameter. The lambda in `A<C>::f` forms `requires (int x) { requires (x > 0) && (x < 10); }`, and the expected diagnostics trace substitution into a non-constant expression. Integration role is constraint satisfaction and diagnostic note chaining; study note is that it isolates the “unknown value in nested requirement” path cleanly.

## `sources/llvm-project/clang/test/SemaCXX/reserved-identifier.cpp`
Warning test for `-Wreserved-identifier` across functions, variables, templates, concepts, namespaces, enums, literals, friends, and macros. The file intentionally samples nearly every declaration form, with notable exceptions like `void *_;` explicitly documented as skipped. Integration role is naming-policy diagnostics rather than core semantics; risk is breadth, since pretty much any declarator formatting change can affect emitted warnings.

## `sources/llvm-project/clang/test/SemaCXX/restrict-this.cpp`
Positive test for `__restrict` on member functions and propagation to `this` inside nested lambdas, while ensuring by-value `*this` capture drops restrictness. Important symbols are `C::f`, `TC<T>::f`, and namespaces `gh18121`, `gh42411`, `gh82941`. Integration role is type formation for implicit object parameters and lambda captures; study note is that the static asserts document the exact `decltype(this)` and `decltype((v))` expectations.

## `sources/llvm-project/clang/test/SemaCXX/return-noreturn.cpp`
Large CFG / warning-analysis regression suite showing that `[[noreturn]]`-style destructors affect control-flow and missing-return diagnostics. Key symbols are `pr6884_abort_struct`, `other`, the many `abort_struct_complex_cfgs::*` functions, plus later ternary/logical-expression, lambda, and function-try-block cases. Integration role is return-path analysis over implicit destructor edges; risk is subtle CFG modeling, especially for temporaries, conditionals, and delete-induced destruction.

## `sources/llvm-project/clang/test/SemaCXX/return-stack-addr-2.cpp`
Checks warnings for returning addresses/references tied to temporaries and parameters, especially through default arguments and reference extension. Symbols in `LocalTemporary` (`int4`–`int9`) show which bindings are diagnosed as local temporary or stack-parameter escapes, while `PR26599` provides template-based no-crash coverage. Integration role is escape analysis for return-local-address diagnostics; study note is that the file distinguishes temporary lifetime extension from safe pointer-return cases.

## `sources/llvm-project/clang/test/SemaCXX/return-stack-addr.cpp`
Broad warning test for returning addresses or references to locals, array elements, locals hidden behind casts, lambdas capturing locals by reference, and member aggregates carrying local addresses. Important groups are the `ret_local*` helpers, lambda-return cases in `ret_from_lambda`, and `HoldsPointer`/`PR47861` lifetime diagnostics. Integration role is stack-address escape detection with C++23-specific reference-binding differences; risk is cross-version behavior, explicitly split by `cxx11_20` vs `cxx23`.

## `sources/llvm-project/clang/test/SemaCXX/return-void.cpp`
Straightforward negative test that `void` functions, constructors, and destructors must not return braced values. Symbols `f1`, template `f2`, `S`, and `ST<T>` cover ordinary, specialized, and templated member cases. Integration role is return-statement semantic checking; study note is that it specifically uses braced-init syntax rather than ordinary expressions.

## `sources/llvm-project/clang/test/SemaCXX/return.cpp`
Mixed return-semantics test covering missing returns in templates, warnings for ignored qualifiers on return types, invalid array returns, constructor/destructor return expressions, and recovery from malformed unresolved constructs. Important clusters are `ignored_quals::*`, `PR10057`, `return_has_expr`, `ctor_returns_void`, and `GH43054`. Integration role is return-type diagnostics plus qualifier warning policy; risk areas are spelling-sensitive warnings on elaborate declarators and trailing return types.

## `sources/llvm-project/clang/test/SemaCXX/riscv-rvv-explicit-casts-fixed-size.cpp`
Positive RVV test ensuring explicit casts between fixed-length RVV vectors (`riscv_rvv_vector_bits`) and scalable RVV vector types are accepted across several fixed VLEN settings. Macros `FIXED_ATTR`, `CAST`, and `TESTCASE` generate the cross-product among fixed/scalable float and integer vector types. Integration role is target-specific vector cast semantics relevant to ABI/codegen-facing type compatibility; study note is that the file intentionally checks only explicit casts, not implicit conversions.

## `sources/llvm-project/clang/test/SemaCXX/riscv-rvv-lax-vector-conversions.cpp`
Matrix test for implicit vector conversions under `-flax-vector-conversions={none,integer,all}` using both RVV-fixed and GNU fixed-size vectors. Key types are `rvv_fixed_*`, `gnu_fixed_*`, and scalable `v*` RVV types; each function pairs an assignment with mode-specific `verify` prefixes. Integration role is target-specific implicit-conversion policy; main risk is keeping diagnostics aligned with the chosen compatibility mode across two vector families.

## `sources/llvm-project/clang/test/SemaCXX/rounding-math-crash.cpp`
Reduced crash test for dependent-name parsing under `-frounding-math`. The malformed `template <class b> b::a() {}` line is expected to emit both a missing-`typename` extension warning and a parse error, with no assertion. Integration role is parser robustness when floating-point evaluation mode is enabled, though the content itself is unrelated to arithmetic.

## `sources/llvm-project/clang/test/SemaCXX/rounding-math.cpp`
Semantic/constexpr test for `-frounding-math` and `#pragma STDC FENV_ROUND`, checking whether constant evaluation honors the active rounding mode in expressions, array bounds, bitfields, `static_assert`s, and increments near float precision boundaries. Important symbols are `f`, `Bitfield`, arrays `Arr01*`, structs `S1*`, and `incr_down` / `incr_up`. Integration role is constant interpreter and semantic evaluation under non-default FP environments; risk is divergence between translation-time and runtime rounding, explicitly called out in comments.

## `sources/llvm-project/clang/test/SemaCXX/runtimediag-ppe.cpp`
Verifies that runtime-controlled diagnostics are delayed correctly for potentially unevaluated contexts, especially `typeid`. Symbols `NP`, `P`, and `test1`–`test3` distinguish non-polymorphic and polymorphic cases so the bad shift in `1 << 32` warns only when the operand is actually potentially evaluated. Integration role is delayed diagnostic emission based on runtime semantic rules; study note is that `typeid` is the core trigger here.

## `sources/llvm-project/clang/test/SemaCXX/rval-references-examples.cpp`
Example-driven test for move semantics, forwarding, and rvalue/lvalue overload resolution using a toy `unique_ptr`, `move`, `forward`, and perfect-forwarding helper. Key symbols are `unique_ptr<T>`, `make_unique_ptr`, `accept_unique_ptr`, and `perfect_forwarding::forward`. Integration role is C++11 move-only semantics and forwarding-reference deduction; risk is educational complexity rather than parser fragility, since the file encodes many textbook failure modes.

## `sources/llvm-project/clang/test/SemaCXX/rval-references.cpp`
Core rvalue-reference semantics test: collapsing rules, binding failures, overload resolution between lvalue/rvalue refs, conversion-operator use, exception catches, and return-value behavior for move-only types. Important symbols are `irr`, `ilr_c1/ilr_c2`, `over/over2`, `conv_to_not_int_rvalue`, and `MoveOnly`. Integration role is baseline Sema for C++11 rvalue references; study note is that it also checks return-value copy-elision eligibility by intentionally using deleted copy constructors.

## `sources/llvm-project/clang/test/SemaCXX/scope-check.cpp`
Very large jump-scope checking suite covering `goto`, indirect goto, switches, lifetime-extended temporaries, templates, GNU labels-as-values, MS SEH `__try/__except/__finally`, and statement-expressions with `break`/`continue`. Important namespaces `test0`–`test21`, `seh`, and `test_recovery` each target a different control-flow barrier. Integration role is scope/lifetime enforcement during control-flow analysis; risk is high because it mixes multiple front-end extensions and exception models in one file.

## `sources/llvm-project/clang/test/SemaCXX/self-comparison.cpp`
Warning test for tautological self-comparisons and array comparisons under C++20, including members, statics, pointers, arrays, templates, and user-defined operators. Important symbols are `foo`, `A::f/g/h/i`, `Y<T>::n`, and `member_tests::*`, which exercise both always-true and always-false operators. Integration role is semantic warning analysis with some deprecated array-comparison coverage; study note is that user-defined `operator==/!=` intentionally do not warn.

## `sources/llvm-project/clang/test/SemaCXX/shift.cpp`
Warns on invalid or suspicious shift expressions: negative counts, counts beyond width, sign-bit-setting shifts, shifting negative signed values, and vector shift shape mismatches. Important symbols are `WORD_BIT`, `test`, `test_shift_too_much`, and vector types `vec16` / `vec8`. Integration role is arithmetic warning diagnostics with C++17 vs C++2a differences for signed left shift; risk is target-width dependence, mostly normalized here via `CHAR_BIT` and `sizeof(int)`.

## `sources/llvm-project/clang/test/SemaCXX/short-enums.cpp`
Tiny `-fshort-enums` crash test involving an enum non-type template parameter inside `sizeof(B<VALUE_1>)` within a `switch`. Symbols `E`, `A<T>`, and `B<Enum>` are minimal scaffolding. Integration role is ensuring enum-size mode does not break template instantiation / `sizeof` use in sema.

## `sources/llvm-project/clang/test/SemaCXX/short-wchar-sign.cpp`
Positive configuration test asserting that `wchar_t` sign differs between short-unsigned configurations and regular 4-byte Darwin behavior. The single array bound uses `(wchar_t(-1) < wchar_t(0)) == (sizeof(wchar_t) == 4)` to encode the property. Integration role is target/configuration semantics for fundamental type signedness.

## `sources/llvm-project/clang/test/SemaCXX/single-element-init-list.cpp`
No-diagnostics test for single-element initializer-list behavior in C++17, especially the CWG2311-sensitive choice between direct constructor overloads and `initializer_list` construction. Important symbols are the local `std::initializer_list`, `std::vector`, and the two issue namespaces where `B(A)` must beat `B(vector<A>)`, and `{a}` must create a one-element vector. Integration role is overload resolution and list-initialization semantics; study note is that comments explicitly mark this area as subject to standards change.

## `sources/llvm-project/clang/test/SemaCXX/size_t-literal.cpp`
Tests C++23 `z`/`Z` literal suffixes for signed `ssize_t` and unsigned `size_t`, pre-C++23 extension/compat warnings, 32-bit overflow diagnostics, and outright rejection in C mode. Important symbols are `size_t`, `ssize_t`, `is_same`, and the grouped functions `SSizeT`, `SizeT`, and `oor`. Integration role is literal parsing and target-width typing; ABI relevance is direct because the resulting type depends on platform `size_t`.

## `sources/llvm-project/clang/test/SemaCXX/sizeless-1.cpp`
Extensive AArch64 SVE sizeless-type semantic test covering storage duration, `sizeof`/`alignof`, initialization, assignment, casts, pointer arithmetic, overload resolution, exceptions, templates, lambdas, range-for, type traits, and more across C++98–17. Key types are `svint8_t`, `svint16_t`, plus template helpers like `s_template`, `wrapper<T>`, and `constructible_from_sizeless`. Integration role is the core semantic contract for sizeless SVE vector types, which is ABI/toolchain-relevant; risk is enormous surface area, but the file is well-partitioned by operation class.

## `sources/llvm-project/clang/test/SemaCXX/source_location.cpp`
Comprehensive positive test for `__builtin_LINE`, `__builtin_COLUMN`, `__builtin_FILE`, `__builtin_FILE_NAME`, `__builtin_FUNCTION`, `__builtin_source_location`, and on MS builds `__builtin_FUNCSIG`, including default arguments, templates, lambdas, aggregate initialization, `#line`, out-of-line initialization, and constexpr/consteval evaluation. Important dependencies are the local `std::source_location` model and the included `"Inputs/source-location-file.h"`. Integration role is builtin semantics and constant-evaluation placement rules; main risk is location provenance, especially where default arguments and immediate invocations are evaluated.

## `sources/llvm-project/clang/test/SemaCXX/source_location_err.cpp`
Negative companion to the prior file that validates structural requirements for `std::source_location::__impl` and template-argument restrictions on `__builtin_source_location()`. The `TEST` macro selects variants for missing `__impl`, wrong layout, inheritance, and a valid odd layout with deduplication / NTTP checks. Integration role is builtin contract enforcement and recovery diagnostics; study note is that case 5 also checks deduplication semantics by comparing pointer identity after `#line` remapping.

## `sources/llvm-project/clang/test/SemaCXX/specialization-diagnose-crash.cpp`
Reduced template-partial-specialization regression ensuring that a failed `decltype(X<T2>{T1()})` specialization path does not crash and correctly reports a deleted constructor when forming `Variant<V1, V2>()`. Important symbols are `Variant<T1,T2,void>`, the partial specialization, and `V2`’s reference member making aggregate construction invalid. Integration role is template specialization matching and diagnostic stability under substitution-dependent class templates.

## `sources/llvm-project/clang/test/SemaCXX/statements.cpp`
Miscellaneous statement-semantics test for jump checking, inline asm operand validity, GNU statement expressions, and member-initializer interaction with statement expressions. Important symbols are `test2`, overloaded `test4`, templated `test7` / `test9`, and `GH48405::S`. Integration role is statement parsing and semantic diagnostics; risk is mixed extension coverage, especially GNU statement expressions inside templated return contexts.

## `sources/llvm-project/clang/test/SemaCXX/static-array-member.cpp`
Positive test for incomplete static array members declared in-class and defined later with concrete extents, including a template form. Symbols `X0::array` and `X1<T,N>::array` ensure `sizeof(X0)` can be used in the out-of-class definition and that template static arrays instantiate correctly. Integration role is class static data-member declaration/definition handling.

## `sources/llvm-project/clang/test/SemaCXX/static-assert-cxx17.cpp`
C++17 diagnostic test for failed `static_assert` requirement printing with inline variables, dependent arrays, aggregate/value expressions, destructor-type expressions, and constexpr function templates. Important symbols are `S1`, `global_inline_var`, `S2::var`, `foo`–`foo6`, `X<T>`, and `constexpr_return_false`. Integration role is quality of failed-requirement text in C++17 constant expressions; study note is that many assertions are chosen specifically to exercise printed spellings, not just failure.


