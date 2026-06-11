## `sources/llvm-project/clang/test/SemaCXX/new-delete.cpp`
Broad semantic regression test for `new` / `delete` across C++98 through C++2c, also duplicated under `-fexperimental-new-constant-interpreter`. Key symbols are the intentionally overloaded allocation/deallocation operators (`S`, `U`/`V`, `X*` classes, `PairedDelete`, `PR*` namespaces) plus version-tagged `expected-*` diagnostics; it integrates with Clang Sema rules for overload lookup, placement new, array bounds, inaccessible ctors/dtors, destroying delete selection, incomplete/abstract types, and diagnostic text stability. Main risks are diagnostic brittleness, standard-version splits (`cxx17`, `cxx20`, `since-cxx26`), and subtle behavior coupling between overload resolution, access control, constexpr evaluation, and delete pairing.

## `sources/llvm-project/clang/test/SemaCXX/new-null.cpp`
Checks Clang’s warning policy for `operator new` / `operator new[]` implementations that return null, under C++98 and C++11. Important cases are `throw()`, `noexcept`, value-dependent returns, and template-instantiated exception specifications (`S4`, `S5`); this integrates with Sema’s null-return analysis for allocation functions. Risk is mostly wording / mode sensitivity between pre-C++11 null-pointer-constant rules and newer `noexcept` semantics.

## `sources/llvm-project/clang/test/SemaCXX/no-exceptions.cpp`
Verifies `-fno-exceptions` rejects `throw` / `try` in direct and templated contexts while still allowing dead `if constexpr(false)` branches to suppress invalid constructs. `test0` also checks access-control behavior around `new Foo()` without exception cleanup needs. Integration point is Sema’s exception-disabled gating and template instantiation timing; risk is regressions in discarded-statement handling.

## `sources/llvm-project/clang/test/SemaCXX/no-implicit-builtin-decls.cpp`
Tiny check that C++ mode does not implicitly declare undeclared functions like `malloc`. The later `int malloc(double);` ensures the earlier call really diagnoses undeclared use rather than later mismatch. Integration is core name lookup / declaration rules; low risk except diagnostic wording.

## `sources/llvm-project/clang/test/SemaCXX/no-rtti-data.cpp`
Exercises `-fno-rtti-data`, which keeps some RTTI syntax valid but warns where runtime RTTI data is actually required. `dynamic_cast<D1*>`, `typeid(*b)`, and `typeid(br)` are the important probes; `dynamic_cast<void*>` and non-polymorphic `typeid(int)` remain allowed. This integrates with Sema’s RTTI-data-disabled warning path and is ABI-relevant because it models missing typeinfo emission rather than full `-fno-rtti`.

## `sources/llvm-project/clang/test/SemaCXX/no-rtti.cpp`
Stricter RTTI test for `-fno-rtti`: `typeid(int)` and `dynamic_cast<B*>` must error, while `dynamic_cast<void*>` stays allowed because it does not need RTTI. Important symbols are polymorphic `A` / `B`. Integration role is front-end gating of RTTI-required language features; ABI relevance is explicit since RTTI generation is disabled.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-composite-pointer-type.cpp`
Confirms `-Wno-compare-distinct-pointer-types` suppresses diagnostics for pointer comparisons involving `int **` and `const int **`. There are no expected diagnostics by design. Integration is warning-option plumbing rather than core semantics.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-consumed-analysis.cpp`
Smoke test that `-Wconsumed` emits nothing on simple inheritance / return-by-value code. Symbols `foo` / `bar` / `baz` are deliberately inert. Integration is warning suppression / false-positive guard for consumed-state analysis.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-thread-safety-analysis.cpp`
Parallel smoke test for thread-safety warnings under C++11 and C++17, with and without `USE_CAPABILITY`. The code is trivial on purpose so any emitted warning is a regression in analysis setup. Integration target is warning-driver / analysis interaction, not semantics.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-unused-const-variables.cpp`
Checks `-Wno-unused-const-variable` only suppresses the internal-linkage `const int j`, while ordinary unused variable `i` still warns. Purpose is warning-option selectivity. Risk is low and tied to warning grouping.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.cpp`
Ensures reserved user-defined literal suffix warnings are suppressed for declarations coming from a system header, but still emitted in user code. Dependency is the adjacent header included via `-isystem`. Integration is source-location classification and warning suppression logic.

## `sources/llvm-project/clang/test/SemaCXX/no-warn-user-defined-literals-in-system-headers.h`
Support header for the previous test; it declares `operator "" foo(const char *)` using a reserved suffix from a system-header location. Its only role is to provide the “should not warn” half of the system-header behavior.

## `sources/llvm-project/clang/test/SemaCXX/no-wchar.cpp`
Tests `-fno-wchar` on Win32 targets: builtin `wchar_t` must be unknown, user typedef recovery must still allow wide string typing and subsequent diagnostics. Important probes are string-literal conversions, conditional expressions, and constness with `wchar_t` aliases. Integration is token/type setup for `wchar_t` plus C++ string-literal qualification rules.

## `sources/llvm-project/clang/test/SemaCXX/no_destroy.cpp`
Validates `-fc++-static-destructors=` modes and `[[clang::no_destroy]]` / `[[clang::always_destroy]]` attributes against private destructors and storage duration constraints. Key symbols are `SecretDestructor`, storage-class combinations, attribute incompatibility, and array/object cases. Integration role is Sema for attribute legality plus static/thread-local destruction policy; risk is mode-specific diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/noescape-attr.cpp`
Minimal attribute test: `noescape` may decorate pointer parameters but not arbitrary non-pointer parameters. `test1` leaves template dependence untouched, `test2` must warn. Integration is attribute target validation.

## `sources/llvm-project/clang/test/SemaCXX/noexcept-destroying-delete.cpp`
Targets C++20 destroying delete and `noexcept(delete expr)` computation. `Explicit`, `ThrowingDestroyingDelete`, and polymorphic `A`/`B` verify that delete-expression exception status depends on selected destroying delete for non-virtual cases, but on the virtual destructor path for virtual dispatch. Integration is delete semantic analysis plus exception-spec computation; risk is subtle interaction between destructor and deallocator rules.

## `sources/llvm-project/clang/test/SemaCXX/non-empty-class-size-zero.cpp`
ABI/layout regression: confirms a non-empty class containing multiple zero-length arrays still yields the expected containing-struct size on Apple x86_64 Darwin. `sizeof(Y) == 8` is the key invariant. Integration is record layout; highly ABI-sensitive.

## `sources/llvm-project/clang/test/SemaCXX/nonnull.cpp`
Checks `returns_nonnull` and `nonnull` diagnostics in templates and value-dependent code. `TS<I>` distinguishes value-dependent vs value-independent null returns; `Template::f` checks warning emission only for null passed to actually nonnull pointer-like calls. Integration is attribute-driven nullability diagnostics without overfiring in dependent contexts.

## `sources/llvm-project/clang/test/SemaCXX/noreturn-vars.cpp`
Large flow-analysis test for inferring whether calling a function pointer preserves `[[noreturn]]` semantics. It covers constants, globals, assignments, branches, switches, parameters, and escaping through references/pointers. Integration is Sema/CFG reasoning about possible callees; main risk is path-sensitivity regressions causing missed or spurious “should not return” warnings.

## `sources/llvm-project/clang/test/SemaCXX/noreturn-weverything.c`
C-mode `-Weverything` regression ensuring ordinary function-pointer locals named `free_func` and uses of `free` do not trigger bogus noreturn diagnostics. It is intentionally simple and exists as a warning-noise guard.

## `sources/llvm-project/clang/test/SemaCXX/nothrow-as-noexcept-ctor.cpp`
Verifies `__attribute__((nothrow))` and `noexcept` are treated compatibly on defaulted constructors in C++14. `Base`/`Derived` pairs cover both directions of spelling. Integration is exception-spec synthesis for special members.

## `sources/llvm-project/clang/test/SemaCXX/nothrow-vs-exception-specs.cpp`
Comprehensive compatibility test between GNU / MS `nothrow` attributes and C++ exception specifications. Important symbols are `f1`..`f8`, `foo1`..`foo7`, class `S`, `PR42100`, and function-pointer/reference conversions; it checks matching declarations, ignored-conflict warnings, override strictness, and type-system effects. Integration spans attribute merging, `noexcept` computation, redeclaration checking, and callable type conversion.

## `sources/llvm-project/clang/test/SemaCXX/ns_returns_retained_block_return.cpp`
Objective-C / blocks interop test: a C++ member function returning a block may be annotated `ns_returns_retained` without diagnostics, both inline and out-of-line. The code is intentionally minimal; integration is attribute propagation over block return types.

## `sources/llvm-project/clang/test/SemaCXX/null-cast.cpp`
Single-case UB warning test: binding a dereferenced null pointer to a reference through `static_cast<A&>(*(B*)0)` must warn. `B` virtually derives from `A` to force nontrivial reference binding. Integration is null-dereference diagnostics in cast expressions.

## `sources/llvm-project/clang/test/SemaCXX/null_in_arithmetic_ops.cpp`
Exhaustive `NULL` misuse warning test under `-Wnull-arithmetic`, including arithmetic, comparisons, pointer arithmetic, function/block/member pointers, and compound assignments. It intentionally distinguishes warning classes like “use of NULL in arithmetic” vs ordered pointer comparisons vs divide-by-zero. Integration is operator semantic diagnostics plus macro/null-pointer-constant classification; risk is very diagnostic-text sensitive.

## `sources/llvm-project/clang/test/SemaCXX/nullability-declspec.cpp`
Validates that `_Nullable` / `_Nonnull` applied to the wrong declarator level produce tailored fix-it-style diagnostics for pointers, function pointers, block pointers, member pointers, and member-function pointers. Integration is declarator parsing and nullability attachment rules.

## `sources/llvm-project/clang/test/SemaCXX/nullability.cpp`
Main C++ nullability test covering raw pointers, member pointers, `_Nullable` class types, templates, smart-pointer-like classes, conversions, conditional expressions, lambdas with array parameters, and completeness checks. Important symbols are `AddNonNull`, `SmartPtr`, `accepts_nonnull_*`, conversion functions, and `Template<int*>`; it integrates nullability parsing, template instantiation, argument checking, and nullable-to-nonnull conversion warnings. Risks are high because class nullability, aliases, and dependent types all exercise rarely used corners.

## `sources/llvm-project/clang/test/SemaCXX/nullability_redecl.cpp`
Checks that nullability-capable class declarations can be forward-declared, redeclared, and used through aliases without losing the class-level `_Nullable` marker, while non-nullability-capable incomplete types still reject `_Nonnull`. `Foo`, `Bar`, and `std::unique_ptr` are the key redeclaration probes. Integration is redeclaration merging for nullability-on-classes.

## `sources/llvm-project/clang/test/SemaCXX/nullptr-98.cpp`
Regression that Clang’s pre-C++11 extension `__nullptr` remains usable in C++98 and converts to `void*` cleanly. Purpose is compatibility. Low semantic risk.

## `sources/llvm-project/clang/test/SemaCXX/nullptr-arithmetic.cpp`
C++11-specific diagnostic test for pointer arithmetic from `nullptr` / null pointers. It distinguishes zero-offset GNU inttoptr-style cases from nonzero undefined-behavior warnings, and suppresses warnings in value-dependent template cases. Integration is pointer-arithmetic diagnostics with constant-evaluation awareness.

## `sources/llvm-project/clang/test/SemaCXX/nullptr.cpp`
Core C++11 `nullptr` semantic test: conversions, operators, overload resolution, address-of, reinterpret_cast, template non-type arguments, sentinel/printf use, type traits, static assertions, and null-pointer-constant restrictions. Important symbols are overload sets `o1`/`o2`, template `T`, `nullptr_t`, and namespace probes `test1`..`null_pointer_constant`. It integrates almost every `nullptr` rule in Sema; risk is broad because overload ranking and constant-expression behavior are both involved.

## `sources/llvm-project/clang/test/SemaCXX/nullptr_in_arithmetic_ops.cpp`
Counterpart to `NULL` arithmetic but for true `nullptr`, which should hard-error rather than warn in arithmetic/comparison contexts. It also checks valid equality/inequality with pointer-like entities. Integration is built-in operator selection for `std::nullptr_t`.

## `sources/llvm-project/clang/test/SemaCXX/offsetof-0x.cpp`
C++11 `__builtin_offsetof` test for non-standard-layout warnings, including nested member access into a non-standard-layout field. `StandardLayout` ensures no false positive. ABI relevance is record-layout querying; interpreter duplication checks consistency with the new constant interpreter.

## `sources/llvm-project/clang/test/SemaCXX/offsetof-ucrt.cpp`
Validates `_CRT_USE_BUILTIN_OFFSETOF` predefinition only in MSVC-compatible modes and confirms the chosen `offsetof` macro path compiles. This is both preprocessing- and ABI-tooling-related because Windows CRT headers depend on this contract.

## `sources/llvm-project/clang/test/SemaCXX/offsetof.cpp`
Older/C++98-oriented `__builtin_offsetof` test covering non-POD warnings, base-class members, array indexes, bit-fields, anonymous structs, virtual bases, and invalid inline type definitions. It integrates record-layout semantics and constant-expression treatment; risks are mostly layout/diagnostic regressions.

## `sources/llvm-project/clang/test/SemaCXX/old-style-cast.cpp`
Checks `-Wold-style-cast` warns on C-style casts and still permits equivalent `static_cast` or typedef-to-`void` expression use. Purpose is warning coverage, not semantics. Low risk.

## `sources/llvm-project/clang/test/SemaCXX/opaque-enum-declaration-in-class-template.cpp`
Regression suite for opaque enum declarations inside templates, especially promotion-type setup on instantiated enums (Issue 117960). `S1`..`S15` cover fixed underlying types, promotions, scoped vs unscoped enums, redeclarations, deprecation, `packed`, invalid underlying types, and local-class cases. Integration is template instantiation of `EnumDecl`, integral promotions, and redeclaration checking; high risk because this area previously crashed.

## `sources/llvm-project/clang/test/SemaCXX/openmp_default_simd_align.cpp`
Tests `__builtin_omp_required_simd_align` on types only, including member `decltype`, incomplete types, arrays, unions, invalid records, and templates. The key behavior is rejecting expressions / incomplete types while still computing alignments for valid type forms. Integration is builtin semantic checking and type completion; ABI relevance comes from alignment computation.

## `sources/llvm-project/clang/test/SemaCXX/operator-arrow-depth.cpp`
Validates `-foperator-arrow-depth=N` recursion limiting for chained `operator->`. Templates `A<N>` / `B<N>` synthesize deep delegation, `good` stays under the limit, `bad` exceeds it and must produce a bounded diagnostic/backtrace. Integration is overload lookup recursion protection; risk is crash/diagnostic-quality regression.

## `sources/llvm-project/clang/test/SemaCXX/operator-arrow-temporary.cpp`
Ensures `operator->` on a temporary-returning proxy still instantiates the proxy destructor and surfaces its errors. `Lock<-1>` intentionally has an invalid destructor body. Integration is temporary materialization / lifetime semantics during arrow-operator rewriting.

## `sources/llvm-project/clang/test/SemaCXX/operator-new-size-diagnose_if.cpp`
Checks `diagnose_if` on allocation function size parameters fires for exact element counts in scalar and array `new`. `T0::operator new` and `T1::operator new[]` are the interesting hooks. Integration is attribute-triggered diagnostics after `new` size computation.

## `sources/llvm-project/clang/test/SemaCXX/out-of-line-def-mismatch.cpp`
Verifies out-of-line member definitions diagnose precise mismatches against declarations, especially namespace-qualified types and parameter kinds. `N2::N1::S2::func` overloads intentionally differ in namespace lookup, pointerness, and arity. Integration is declaration matching and note generation.

## `sources/llvm-project/clang/test/SemaCXX/overload-0x.cpp`
Mixed C++03/C++11 overload-resolution regression file, emphasizing how string-literal-to-`char*` ill-formedness changes best-candidate selection and SFINAE behavior. Important namespaces are `PR16314`, `warn_if_best`, `userdefined_vs_illformed`, and `sfinae_test`. Integration is overload ranking plus mode-dependent standard conversion legality.

## `sources/llvm-project/clang/test/SemaCXX/overload-ary-bind.cpp`
Tests overload resolution where array references bind from braced-init-lists in C++17/C++20. Namespaces `One`..`Five` cover exact-size matching, user-defined element construction, ambiguity from adjacent parameters, and `initializer_list` competition. Integration is overload resolution with list-initialization and array rvalue binding.

## `sources/llvm-project/clang/test/SemaCXX/overload-bitint.cpp`
Regression ensuring `_BitInt(N)` participates in builtin operator overload sets, including comparisons, arithmetic, shifts, bitwise ops, unary ops, and defaulted comparison operators. `S` converts to `_BitInt(12)`; `A` checks generated comparisons also compile. Integration is builtin operator candidate construction for newer scalar types.

## `sources/llvm-project/clang/test/SemaCXX/overload-call-copycon.cpp`
Focuses on overload resolution when passing objects by value requires copy construction with cv-qualification constraints. `copycon*` families plus classes `A`/`B`/`C` check const/volatile rejection and derived-to-base copies. Integration is candidate viability through copy-constructor accessibility/qualification.

## `sources/llvm-project/clang/test/SemaCXX/overload-call.cpp`
Large baseline overload-resolution suite covering arithmetic promotions, varargs, string literals, enums, qualifiers, derived-to-base, references, incomplete types, ADL, deleted functions, ambiguous callable objects, and candidate-note wording. It is effectively a semantic survey for ordinary function-call overload resolution. Risk is broad because many unrelated ranking rules are encoded in one file.

## `sources/llvm-project/clang/test/SemaCXX/overload-decl.cpp`
Declaration-side overload checks: duplicate signatures differing only by return type, static vs non-static member conflicts, cv/ref qualifiers in members, and multiple `main` definitions. `GH93456` adds modern static/non-static conflict coverage. Integration is redeclaration / overload-set formation.

## `sources/llvm-project/clang/test/SemaCXX/overload-member-call.cpp`
Member-call counterpart to `overload-call.cpp`, stressing cv-qualified object arguments, static member participation, inheritance, ref-qualified members, and exact candidate-note text. Key symbols are `X::f/g/h`, `X1`/`X2`, and `test1::A`. Integration is method overload resolution with implicit object parameter rules.

## `sources/llvm-project/clang/test/SemaCXX/overload-resolution-deferred-templates.cpp`
Advanced regression file for deferred instantiation during overload resolution, default arguments, constrained constructors, qualified members, concept failures, initializer-list constructors, pointer-to-member deduction, and several crash cases. Important patterns are `Invalid<T>` defaults, `Movable` self-dependent constraints, `Members<T>`, and `GH62096` / `GH179118`. Integration is delayed template instantiation, constraint satisfaction, and selection of non-template vs template candidates; risks are high because many cases used to instantiate too eagerly or crash.

## `sources/llvm-project/clang/test/SemaCXX/overload-template.cpp`
Smaller template-overload regression set. `optional`/`InsertRow` reproduces a no-matching-function diagnostic around converting constructors; C++23 `overloadCheck` exercises explicit object parameter redeclaration conflicts; `GH93076` checks pack placement in template parameter deduction notes. Integration is template constructor participation and newer explicit-object-member rules.

## `sources/llvm-project/clang/test/SemaCXX/overload-value-dep-arg.cpp`
Simple template case ensuring a value-dependent pointer argument converted via `reinterpret_cast<unsigned long>` selects the intended overload without diagnostics. Purpose is to keep dependent arguments from confusing overload resolution. Low risk.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-0x.cpp`
Minimal C++11 regression confirming `char16_t` participates correctly in builtin `==` after user conversion. `X<char16_t>` is the only key symbol. Integration is builtin operator set construction for new character types.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators-cxx17.cpp`
Checks the C++17 removal of builtin increment for `bool`, even through a user-defined conversion to `bool&`. `BoolRef br++;` must error. Integration is version-gated builtin operator availability.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-builtin-operators.cpp`
Extensive builtin-operator candidate test for user conversions, enums, references, pointers, member pointers, restrict-qualified pointers, and ambiguities. It covers unary/binary arithmetic, pointer ops, assignments, array subscripting, deleted/ambiguous operator generation, and several PR regressions. Integration is builtin operator candidate synthesis and ranking; risk is high because many implicit conversion categories meet here.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-name.cpp`
Exercises use of overloaded function names in expression contexts where a specific target cannot be chosen. `ovl`, member function `text`, and template `bar` show unresolved overloads vs explicit specializations. Integration is overloaded-function-to-pointer decay and diagnostic wording.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-operator-decl.cpp`
Declaration legality checks for overloaded operators: arity, class-or-enum operand requirement, default arguments, variadics, static member restrictions, postfix increment parameter type, invalid variable names like `operator+`, and C++23 static call-operator extension. Integration is parser/Sema validation of operator declarations.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-operator.cpp`
Large semantic test for overloaded operator use: binary operators, member vs non-member equality, enum restrictions, increment/decrement, dereference, subscript, address-of, comma, call operators, function-pointer conversions, arrow chaining/cycles, ADL, deleted operators, late ADL, template/member-only operators, and C++20 concept-constrained operators. Integration spans most operator-overload resolution paths; risk is broad and includes circular `operator->` detection.

## `sources/llvm-project/clang/test/SemaCXX/overloaded-operators-display-order-crash.cpp`
Regression for diagnostic stability: ambiguous / no-matching overload notes should be ordered sensibly and Clang must not crash while formatting them. `ambig`, `bad_conversion`, and `bad_deduction` are the three scenarios. Integration is diagnostic ranking / display, not core selection itself.

## `sources/llvm-project/clang/test/SemaCXX/override-in-system-header.cpp`
Ensures override-related macros originating in a system header do not cause stray diagnostics. The visible code just declares matching virtual methods and COM-style macros. Integration is system-header location handling.

## `sources/llvm-project/clang/test/SemaCXX/paren-list-agg-init.cpp`
Major C++20 aggregate parenthesized-initialization test, also run against the new constant interpreter and with extension warnings. `A`..`U`, many arrays, and `Construct` exercise valid paren-list aggregate init, narrowing, arrays, bases, unions, default members, references, accessibility, flexible arrays, `static_cast` to aggregates, and `__is_trivially_constructible`. Integration is `CXXParenListInitExpr` semantics plus constructibility traits; risks are substantial because this feature touches parsing, overload-like diagnostics, and constant evaluation.

## `sources/llvm-project/clang/test/SemaCXX/paren-list-init-expr.cpp`
AST-shape test for parenthesized aggregate init inside a template-instantiated `new Node(0)`. `FileCheck` expects a `CXXParenListInitExpr` in both template pattern and instantiation. Integration is AST construction fidelity rather than diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/parentheses.cpp`
Single warning test for `-Wlogical-op-parentheses`: `false && false || array[...]` should warn and suggest parentheses in a template context. Integration is precedence-warning emission on dependent expressions.

## `sources/llvm-project/clang/test/SemaCXX/pascal-strings.cpp`
Checks `-fpascal-strings` behavior with ordinary and wide literals, especially array size accounting for `"\p..."` forms. Overlong initializers `c` and `e` must error. Integration is lexer/string-literal interpretation.

## `sources/llvm-project/clang/test/SemaCXX/pass-object-size.cpp`
Comprehensive test for `pass_object_size` parameters: function addressability bans, overload resolution notes, template members, virtual overrides, odd address-of spellings, constexpr attribute arguments, lambda restrictions, and a prior ICE in direct `(&foo)(args)` form. Key namespaces are `simple`, `templates`, `virt`, `why`, `constexpr_support`, `lambdas`, and `ovlbug`. Integration is attribute semantics plus function-type formation and overload resolution; risk is high because it alters the callable type model.

## `sources/llvm-project/clang/test/SemaCXX/placement-new-bound-member-function.cpp`
Verifies placement-new arguments that are bound member function expressions must be actual calls, not references to member functions. The file systematically tests direct calls, pointer-to-member calls, template member calls, and all invalid non-called variants. Integration is placement-new argument parsing combined with member-function reference diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/placement-new-builtin.cpp`
Ensures builtin function identifiers like `__builtin_strchr` / `__builtin_strlen` are rejected as placement-new arguments unless directly called. Integration is builtin-function expression restrictions.

## `sources/llvm-project/clang/test/SemaCXX/placement-new-matrix.cpp`
Matrix-extension placement-new test: overloaded `operator new` taking matrix types should accept whole matrices or scalar elements, but reject single-subscript matrix expressions. Dependencies are `-fenable-matrix` and `matrix_type` attributes. Integration is matrix subscript semantics and overload matching.

## `sources/llvm-project/clang/test/SemaCXX/placement-new-ms-__noop.cpp`
MS-extension compatibility check that `__noop` and `(__noop)` are valid placement-new arguments. Purpose is pure compatibility; no diagnostics expected.

## `sources/llvm-project/clang/test/SemaCXX/pointer-forward-declared-class-conversion.cpp`
Tests diagnostics when converting pointers involving forward-declared classes/templates where a derived-to-base relationship is unknown, plus a const-dropping return mismatch. `B1* -> A1*` is the main incomplete-type note case. Integration is pointer conversion checking with incomplete types.

## `sources/llvm-project/clang/test/SemaCXX/ppc-pair-mma-types.cpp`
PowerPC MMA-type restrictions test for `__vector_quad` and `__vector_pair`: illegal value use in parameters, returns, fields, templates, lambdas, throws, and trailing return types, while pointer use / `new` / casts stay allowed. It is highly target- and ABI-specific, using `pwr10` builtins and layout-sensitive vector types. Integration is target semantic restrictions for opaque accelerator types; risk is high because misuse must diagnose without blocking legal pointer manipulation.

## `sources/llvm-project/clang/test/SemaCXX/pr100095.cpp`
Crash/regression reproducer around dependent aliases (`Key<>`), function templates (`Parser`), and base-class constructor initialization in `D`. The key interaction is passing a function template-id where a `Helper` constructor argument is expected. Purpose is parser/Sema stability more than diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/pr13353.cpp`
Short regression where dependent member access `this->g()` inside a derived template is cast and used to call a virtual `foo::bar()`. There are no expected diagnostics; purpose is not to crash / mis-handle dependent base lookup.

## `sources/llvm-project/clang/test/SemaCXX/pr18284-crash-on-invalid.cpp`
Invalid out-of-class “constructor-like” definitions `A::RunTest()` are intentionally malformed; subsequent `new C` in composition and inheritance cases used to crash. Integration is error recovery in class member definition parsing plus later `new` analysis.

## `sources/llvm-project/clang/test/SemaCXX/pr25181-crash-on-invalid.cpp`
Template regression for shadowed template parameters and an invalid nested-name specifier `Foo<T>::method` inside the class template definition. Purpose is stable diagnostics without crashing. Integration is parser/Sema recovery around template member definitions.

## `sources/llvm-project/clang/test/SemaCXX/pr27047-default-init-expr-name-conflict.cpp`
Very small crash regression: a field named the same as its class template (`int A = 0;`) should parse and instantiate cleanly. Integration is name lookup in default member initializers.

## `sources/llvm-project/clang/test/SemaCXX/pr28050.cpp`
MSVC-target C++11 regression with a deleted move constructor and `A a("OK");`; no diagnostics expected. The test guards against misclassifying a string literal construction as needing the deleted move. Integration is copy elision / initialization analysis on Windows mode.

## `sources/llvm-project/clang/test/SemaCXX/pr30559.cpp`
Contains two dependent-`decltype` regressions: one around selecting a function template in a dependent trailing return / SFINAE context, and one around `decltype((x == nullptr), *x)` for pointer-like arguments. Purpose is successful parsing/instantiation without crashes. Integration is dependent expression handling in `decltype`.

## `sources/llvm-project/clang/test/SemaCXX/pr31042.cpp`
LLVM emission-triggered semantic regression involving `typeof(*(char(*)[i])a)` inside `sizeof`. The run line notes the used-bit verification only happens under `-emit-llvm`. Integration is semantic checks deferred until IR emission; risk is unusual phase-order coupling.

## `sources/llvm-project/clang/test/SemaCXX/pr36536.cpp`
Recovery-focused regression suite where malformed qualified function definitions previously caused `ActOnStartOfFunctionDef(nullptr)`. Namespaces `bar`, `tpl2`, and the invalid `decltype(TFoo<T>())::f()` form all exercise function-definition startup after prior errors. Integration is robust parser/Sema recovery.

## `sources/llvm-project/clang/test/SemaCXX/pr47804.cpp`
Regression ensuring typo-correction / delayed typo handling in generic lambda contexts does not crash; only undeclared `output` should diagnose. `all_of(output, [](T x){...})` is the minimal reproducer. Integration is lambda parsing with templated dependent calls.

## `sources/llvm-project/clang/test/SemaCXX/pr48848.cpp`
Delayed-template-parsing + MS compatibility regression: lambda capture/body contains undeclared `j`, and the error should surface on instantiation through `LS<int>()`. Integration is deferred parsing, generic lambdas, and template instantiation notes.

## `sources/llvm-project/clang/test/SemaCXX/pr50497-crash-typeid.cpp`
No-diagnostics crash regression around `typeid` inside generic lambdas, including nested unevaluated `typeid((typeid(*ex), ex))`. `Ex` is polymorphic so RTTI lookup is meaningful. Integration is unevaluated-expression handling inside lambda templates.

## `sources/llvm-project/clang/test/SemaCXX/pr51171-crash.cpp`
Error-recovery regression with an enum constant named `Class` hiding `struct Class`, plus overloaded `val`/`val()`. The file ensures multiple parse/type errors are emitted even under low error limits without crashing. Integration is tag-vs-enum name lookup recovery and overloaded-function references.

## `sources/llvm-project/clang/test/SemaCXX/pr62174.cpp`
C++20 inline variable template specialization regression: `lib::test` is introduced via `using impl::test`, then specialized for `foo`. `static_assert(lib::test<foo>)` checks the specialization attaches correctly through the aliasing namespace. Integration is variable-template redeclaration/specialization lookup.

## `sources/llvm-project/clang/test/SemaCXX/pr64462.cpp`
Constraint recursion regression: nested lambdas capture constexpr booleans `a`..`d`, then a requires-clause calls `c1(fs...)`, which becomes ill-formed when the pack is empty. Purpose is correct constraint diagnostics and no crash when substituted constraint expressions recursively reference the enclosing template. Integration is requires-clause substitution and callable object invocation diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/pr72025.cpp`
C++03 invalid constructor syntax regression: `banana V()` should diagnose as an unknown type / constructor with return type, and subsequent `_Static_assert(V().c[0], "")` must fail as non-ICE. Purpose is parser recovery around constructor declarations.

## `sources/llvm-project/clang/test/SemaCXX/pr98102.cpp`
No-diagnostics C++20 regression around inherited constructors with constrained `optional` converting constructor and multiply-inherited `TD : TB, MO`. `static_assert(Constructible<TD, TD>::value)` checks Clang sees the inherited path as constructible. Integration is inherited-constructor synthesis with constraints.

## `sources/llvm-project/clang/test/SemaCXX/pr9812.cpp`
Tiny parser/diagnostic check that `bool signed;` is rejected and also warns that the declaration declares nothing. Integration is type-specifier validation.

## `sources/llvm-project/clang/test/SemaCXX/pragma-init_seg.cpp`
MS extension pragma test for `#pragma init_seg`, including malformed forms, Apple non-support warning, and interaction with thread-local initialization. It also checks `_declspec(thread)` initializer constant-expression rules with a C++11 note about `thread_local`. Integration is pragma parsing plus Microsoft TLS semantics.

## `sources/llvm-project/clang/test/SemaCXX/pragma-optimize.cpp`
IR-level test for `#pragma clang optimize off/on`: function definitions inside “off” regions should get `optnone`/`noinline`, while declarations, conflicting attributes (`always_inline`, `minsize`), macro definitions, later template specializations, and code after `on` should not. Dependencies include `FileCheck` and an included header reopening an off-region. Integration is pragma state tracking through preprocessing and codegen attributes; ABI/tooling relevance is direct because it inspects emitted LLVM attributes.

## `sources/llvm-project/clang/test/SemaCXX/pragma-pack-packed-2.cpp`
z/OS-specific pragma-pack state test using `show`, `twobyte`, `packed`, `reset`, and `pop`. The expected warnings encode the active pack value transitions. Integration is target-specific pragma stack behavior.

## `sources/llvm-project/clang/test/SemaCXX/pragma-pack.cpp`
Record-layout tests for `#pragma pack(push,1/2)` across inheritance and templates. `Sub` sizes and `__alignof(X<...>)` assertions are the key ABI checks. Integration is layout computation under active packing pragmas.

## `sources/llvm-project/clang/test/SemaCXX/pragma-unused.cpp`
Confirms `#pragma unused(x,y,z)` suppresses unused-parameter / unused-variable warnings inside a member function. Pure pragma-to-warning integration test.

## `sources/llvm-project/clang/test/SemaCXX/pragma-visibility.cpp`
Tests balancing and scope rules for `#pragma GCC visibility push/pop`, especially around namespaces with visibility attributes and template declarations. It also verifies these pragmas are allowed in class/function scope syntactically. Integration is visibility-stack bookkeeping and diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/pragma-vtordisp.cpp`
MS pragma `vtordisp` parser/state-machine test: stack push/pop behavior, reset semantics, invalid arguments, scope restoration across functions/methods, and target applicability. `B`, local `F`, and later `pop` expectations are the state probes. Integration is Microsoft-ABI pragma handling.

## `sources/llvm-project/clang/test/SemaCXX/pragma-weak.cpp`
Simple acceptance test for `#pragma weak` on a function and aliasing `test = Test`. It checks Clang parses the pragma around C linkage and static declarations. ABI relevance is symbol linkage decoration.

## `sources/llvm-project/clang/test/SemaCXX/predefined-expr-msvc.cpp`
No-diagnostics check that `__func__` works in templated C++17 code, including with `-fms-extensions`. `StringRef s = __func__;` is the only behavior. Integration is predefined identifier support under MSVC-compatible parsing.

## `sources/llvm-project/clang/test/SemaCXX/predefined-expr.cpp`
Detailed size/content-shape checks for `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` in free functions, templates, lambdas, blocks, and `#pragma clang __debug captured` regions. The static assertions lock down exact strings/sizes for Itanium ABI formatting. Integration is predefined-expression synthesis; diagnostics are absent by design but the test is string-format sensitive.

## `sources/llvm-project/clang/test/SemaCXX/prefetch-enum.cpp`
Regression ensuring enum constants are accepted as the locality argument to `__builtin_prefetch`. `A = 3` is the key probe. Integration is builtin argument type checking.

## `sources/llvm-project/clang/test/SemaCXX/primary-base.cpp`
Itanium ABI layout test: verifies primary-base selection through virtual inheritance yields `sizeof(F) == sizeof(A)`. Classes `A`, `B`, `C`, `F` encode the hierarchy. This is directly ABI-sensitive record-layout coverage.

## `sources/llvm-project/clang/test/SemaCXX/printf-block.cpp`
Format-checking test for variadic blocks annotated with `__format__(printf,2,3)`. It ensures normal `%s/%d` cases pass and non-POD / wrong-type arguments diagnose appropriately, with C++03 vs C++11 wording differences. Integration is block-type format checking.

## `sources/llvm-project/clang/test/SemaCXX/printf-cstr.cpp`
Variadic format-checking counterpart for ordinary functions and constructors, with C++ object arguments that may or may not provide `c_str()`. `HasCStr`, `HasNoCStr`, `printf`, `sprintf`, and constructor `Printf(const char*,...)` check both hard type mismatches and the special C++03 “did you mean to call `c_str()`?” note. Integration is format checking plus non-POD varargs diagnostics across language modes.
