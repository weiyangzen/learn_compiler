## `sources/llvm-project/clang/test/SemaCXX/extended-usual-deallocation-functions.cpp`
Purpose: regression test for delete-expression overload selection when aligned, sized, and destroying delete forms are treated as usual deallocation functions, including extension behavior before C++17. Symbols/config: synthetic `std::align_val_t`, `std::destroying_delete_t`, macro `HAS_ALIGN`, and classes `A`-`E` with deleted `operator delete` variants; RUN lines vary dialect plus `-fsized-deallocation` / `-faligned-allocation`. Dependencies/integration: relies on `-verify` notes/errors to pin which deleted overload is selected under each language mode. Risks/study: the `FIXME` documents open policy around enabling destroying delete in older dialects; `alignas(128)` cases are the key place where alignment support changes the chosen deallocator.

## `sources/llvm-project/clang/test/SemaCXX/extern-c.cpp`
Purpose: broad semantic coverage for `extern "C"` linkage in C++, especially redeclaration, scope crossing, symbol kind conflicts, overloadability, ADL/name lookup, and ill-formed but accepted extensions. Symbols/config: many namespace-scoped scenarios (`test1`-`test5`, `linkage::*`, `tag_hiding`, `PR35697`, `PR46859`), plus `__attribute__((overloadable))` and expected diagnostics for linkage conflicts. Dependencies/integration: this is a pure front-end `-verify` test stressing language-linkage bookkeeping, redeclaration matching, and diagnostic quality. Risks/study: several comments explicitly note accepted extensions and imperfect diagnostics, so this file doubles as a behavior lock for non-standard compatibility decisions.

## `sources/llvm-project/clang/test/SemaCXX/externc-ifunc-resolver.cpp`
Purpose: tests `ifunc` resolver name handling inside `extern "C"` when multiple internal C++ functions named `resolve_foo` suppress alias creation. Symbols/config: two `static` resolver functions (`::resolve_foo` and `NS::resolve_foo`), an `ifunc("resolve_foo")` declaration for `foo`, and `FileCheck` fix-it expectations for mangled names. Dependencies/integration: tied to LLVM IR emission and Sema diagnostics on platforms where `ifunc` is supported; the parseable-fixit runs ensure concrete replacement strings stay stable. Risks/study: the `FIXME` calls out confusing current diagnostics; the real invariant is that the user must spell the mangled resolver name, not the source-level C++ identifier.

## `sources/llvm-project/clang/test/SemaCXX/extra-semi.cpp`
Purpose: verifies warnings for extra top-level semicolons across dialects and warning groups. Symbols/config: RUN lines cover C++98 through C++2a, `-Wextra-semi`, `-Weverything`, and re-enabling `-Wc++98-compat-extra-semi`; tests a free function, namespace/class declarations, and an out-of-line method definition. Dependencies/integration: uses `__cplusplus`-conditioned expected text to ensure dialect-specific wording stays correct. Risks/study: useful for tracking warning-group plumbing, especially compatibility warnings that invert meaning between pre-C++11 and later modes.

## `sources/llvm-project/clang/test/SemaCXX/flexible-array-test.cpp`
Purpose: exercises GNU flexible array members in C++ and the semantic limits around unions, inheritance, non-trivial element types, and copy/use contexts. Symbols/config: types like `Rec`, `inotify_event`, `X`, `A`/`B`/`C`, `rdar9065507::Storage`, and `FlexNonTrivDtor`; also a template `QMap` to force copying/assignment of flexible-array-containing types. Dependencies/integration: front-end `-verify` test for extension warnings and hard errors such as “not at end”, virtual-base prohibition, and non-trivial destruction. Risks/study: some cases are explicitly undecided (`FIXME`), so this file captures current implementation boundaries rather than a fully settled language model.

## `sources/llvm-project/clang/test/SemaCXX/fntype-decl.cpp`
Purpose: checks that function type aliases participate in redeclaration and redefinition rules exactly like spelled-out function declarations. Symbols/config: `typedef void fn(int);`, alias `g_type`, declarations/definitions for `f`, `g`, and `h`. Dependencies/integration: pure Sema test for “differ only in return type” and duplicate definition diagnostics. Risks/study: minimal file but useful for name lookup through typedef’d function types and note attachment on prior declarations.

## `sources/llvm-project/clang/test/SemaCXX/fold_expr_expansion_limit.cpp`
Purpose: verifies that pack-expanded fold expressions respect `-fbracket-depth` nesting limits. Symbols/config: `seq<T, V...>::zero()` uses `(true && ... && (V == 0))`; `__make_integer_seq` instantiates a 3-element pack with bracket depth set to `2`. Dependencies/integration: the expected error and note lock the diagnostic path from template instantiation into fold-expression expansion. Risks/study: this is specifically about expression nesting accounting, not fold semantics in general.

## `sources/llvm-project/clang/test/SemaCXX/fold_expr_typo.cpp`
Purpose: checks that typo/undeclared-name diagnostics inside fold-expression contexts do not suppress correct pack-expansion errors. Symbols/config: template function `foo` and member template `A::foo` combine undeclared `Unknown` with unexpanded packs `T` and `U`. Dependencies/integration: front-end diagnostic regression test for multiple simultaneous errors in variadic contexts. Risks/study: useful when studying error recovery order around fold parsing versus template-pack validation.

## `sources/llvm-project/clang/test/SemaCXX/fold_lambda_with_variadics.cpp`
Purpose: large regression suite for fold expressions that interact with generic lambdas, captures, default template arguments, concepts, and nested pack expansions. Symbols/config: namespaces `GH85667`, `GH99877`, `GH101754`, `GH131798`; helpers like `identity`, `ElementType`, `Overloaded`, concepts `same_as`, `C`, `same_as_v`, plus many `static_assert`s and expected errors. Dependencies/integration: covers both successful instantiation and failure diagnostics, including notes on constraint satisfaction, unexpanded packs, and historical crash/workaround cases under `#if 0`. Risks/study: dense file; best studied by scenario group, especially the transition points where captures/default template args should preserve pack information.

## `sources/llvm-project/clang/test/SemaCXX/for-range-crash.cpp`
Purpose: regression test ensuring malformed range-for constructs do not crash even when diagnostics are truncated by `-ferror-limit`. Symbols/config: intentionally broken `error e;`, template `Bar`, incomplete type `X`, and structured binding misuse with `S [x, y]`. Dependencies/integration: two RUN lines cover normal verify mode and a crash-prevention run with `-ferror-limit=1`. Risks/study: emphasis is recovery robustness rather than exact semantic modeling.

## `sources/llvm-project/clang/test/SemaCXX/for-range-dereference.cpp`
Purpose: tests range-for diagnostics around pointers to ranges, missing/hidden `begin`/`end`, ADL lookup, deleted functions, and the “did you mean to dereference it with `*`?” suggestion. Symbols/config: range-like `T`, broken variants `NoBegin`, `DeletedEnd`, `DeletedADLBegin`, `PrivateEnd`, `ADLNoEnd`, and `OverloadedStar`. Dependencies/integration: pins both candidate-note quality and specific invalid-range diagnostics in C++11 range-for lowering. Risks/study: the file distinguishes member lookup, ADL, accessibility, and deleted overloads; those are separate failure paths in Clang.

## `sources/llvm-project/clang/test/SemaCXX/for-range-examples.cpp`
Purpose: mixes positive examples of custom ranges/map adapters with negative and recovery-heavy range-for cases. Symbols/config: `value_range_detail`, `map_range`, `range(...)` helpers, `mem_fun`, `map`, plus namespaces `test2`-`test7`, `pr18587`, and `PR32933` covering privacy, bad syntax, undeclared identifiers, array-parameter decay, VLAs, and lambdas. Dependencies/integration: exercises semantic lowering for range-for over arrays, user-defined ranges, mapped iterators, and error recovery; also runs under the experimental constant interpreter. Risks/study: this is a good source for “what range-for desugaring expects” because it covers both member-based and ADL-based protocols plus diagnostic edge cases.

## `sources/llvm-project/clang/test/SemaCXX/for-range-no-std.cpp`
Purpose: ensures range-for does not require `std` support and instead uses member lookup/ADL directly. Symbols/config: simple `S`, empty `T`, free `begin/end` for `Range`, namespace `NS` with `ADL` and `NoADL`, plus a function-pointer array regression `PR11601`. Dependencies/integration: `-verify` in both C++11 and extension-enabled C++98 modes checks that member/ADL lookup alone enables range-for. Risks/study: this isolates core lookup behavior from library machinery, which is useful when debugging frontend-only range support.

## `sources/llvm-project/clang/test/SemaCXX/for-range-unused.cpp`
Purpose: regression for `-Wunused` behavior in dependent range-for loops, specifically avoiding bogus warnings on the hidden `__range` variable. Symbols/config: template `Vector<T>::doIt()` with a genuinely unused local `a` and unused loop variable `e`. Dependencies/integration: instantiated through `main` so only intended warnings fire. Risks/study: verifies warning suppression on compiler-generated range-for temporaries in templates.

## `sources/llvm-project/clang/test/SemaCXX/for-static-assert.cpp`
Purpose: confirms C++ rejects `static_assert` in the initializer slot of a `for` loop even though C permits it. Symbols/config: one function `f` containing `for(static_assert(true);;)`. Dependencies/integration: a minimal syntax/semantic regression test. Risks/study: valuable as a language-difference guard between C and C++ parsers.

## `sources/llvm-project/clang/test/SemaCXX/format-strings-0x-nopedantic.cpp`
Purpose: checks that in non-pedantic C++11 mode `%p` with `char *` in `printf` produces no diagnostics. Symbols/config: local `extern "C"` declarations for `scanf`/`printf` and a single `f(char *c)` call. Dependencies/integration: complements stricter format-string tests by pinning the permissive baseline. Risks/study: mainly a warning-policy check, not deep format analysis.

## `sources/llvm-project/clang/test/SemaCXX/format-strings-0x.cpp`
Purpose: exercises C++11 pedantic format checking, including `%a`/GNU scanf extensions, `%p` pointer-type matching, raw/UTF-8 string literal formats, null/nonliteral format warnings, and invalid variadic arguments. Symbols/config: calls to `scanf`/`printf` in `f(char **sp, float *fp)` plus raw string and initializer-list/`void` argument cases. Dependencies/integration: Sema format checker regression with both warnings and hard errors. Risks/study: watch the distinction between pedantic acceptance of extension syntax and type-checking of the corresponding arguments.

## `sources/llvm-project/clang/test/SemaCXX/format-strings-scanf.cpp`
Purpose: verifies `format(scanf)` checking on a variadic template wrapper and a wide set of argument pointee types. Symbols/config: template `scan`, union `bag` holding integer and floating variants, and many `scan("%...")` calls with expected mismatch diagnostics. Dependencies/integration: covers attribute handling on templates plus scanf-specific type rules for length modifiers and floating formats. Risks/study: the wrapper intentionally triggers GCC-compat warning because the annotated function template is not itself variadic in the C sense.

## `sources/llvm-project/clang/test/SemaCXX/format-strings.cpp`
Purpose: comprehensive format-checking suite for `printf`/`scanf`/`vprintf`, member functions with format attributes, templates, blocks, constexpr-derived format strings, scoped enums, and diagnostics suggesting missing attributes. Symbols/config: class `Foo`, namespace `Templates`, `implicit_this_tests`, `evaluated`, `ScopedEnumerations`, and many attribute uses (`format`, `format_arg`). Dependencies/integration: validates format propagation through wrappers, method indexing, constexpr string evaluation, and template instantiation notes across C++98/C++11 modes. Risks/study: one of the central tests for Clang’s format checker; the constexpr section is especially relevant for modern “string literal through constexpr function” support.

## `sources/llvm-project/clang/test/SemaCXX/friend-class-nodecl.cpp`
Purpose: checks AST printing behavior for friend class declarations, specifically that the friend tag does not become a member declaration of the enclosing class. Symbols/config: `class A { friend class B; };` with `ast-print` and `grep` RUN lines. Dependencies/integration: targets AST ownership/printing rather than ordinary diagnostics. Risks/study: important for decl-chain hygiene; friend declarations should grant access without injecting unrelated members into the class body.

## `sources/llvm-project/clang/test/SemaCXX/friend-default-parameters-modules.cpp`
Purpose: verifies that a friend declaration of a function template inside a class does not interfere with the default argument on the primary declaration when compiled through Clang modules. Symbols/config: split-file setup with `modules.map`, `foo.h`, and `main.cc`; function template `Create`, class template `ObjImpl`, and friend `void ::Create(const void*)`. Dependencies/integration: exercises module serialization/deserialization plus friend/default-argument semantics in C++20. Risks/study: the module path matters here; this is guarding against loss or duplication of default-argument state across PCM boundaries.

## `sources/llvm-project/clang/test/SemaCXX/friend-default-parameters.cpp`
Purpose: non-modules variant of the previous friend/default-parameter scenario. Symbols/config: same `Create` / `ObjImpl` pattern, compiled with `-emit-llvm-only`. Dependencies/integration: ensures the core Sema behavior is sound without module serialization involved. Risks/study: useful baseline when comparing failures between module and non-module builds.

## `sources/llvm-project/clang/test/SemaCXX/friend-out-of-line.cpp`
Purpose: confirms out-of-line class definitions can contain valid friend declarations for templates, functions, and classes in another namespace. Symbols/config: forward-declared `N::X`, then `class N::X` with friends `f`, `g`, and `Y`. Dependencies/integration: a simple acceptance test for qualified out-of-line class definitions plus friend syntax. Risks/study: no negative cases here; it exists to keep a previously problematic path accepted.

## `sources/llvm-project/clang/test/SemaCXX/friend-template-redecl.cpp`
Purpose: checks friend function template redeclaration/definition matching, `noexcept` retention, and invalid qualified friend declarations. Symbols/config: `HasFriend`, `foo`, `bar`, and `droid`; one friend template matches `::droid`, another mismatched non-type template friend is rejected. Dependencies/integration: semantic regression for friend injection and later call lookup through both direct call and template `bar`. Risks/study: note the `FIXME` about missing explanatory note on the bad `droid` candidate.

## `sources/llvm-project/clang/test/SemaCXX/friend.cpp`
Purpose: very broad suite for friend declaration legality, scope restrictions, default arguments, ADL visibility, friend definitions, destructor friendship, using-declaration targets, typo correction, and lookup visibility over time. Symbols/config: namespaces `test0`-`test11`, `pr21851`, `tag_redecl`, `default_arg`, `PR33222`, `qualified_friend_no_match`, and many friend function/class forms. Dependencies/integration: core Sema regression file for friendship rules and resulting lookup behavior, with many expected notes tied to visibility and matching decisions. Risks/study: this is a dense reference for friend semantics; especially useful are `test10`’s ADL-only visibility cases and `test8`’s prohibition on befriending the target of a using declaration.

## `sources/llvm-project/clang/test/SemaCXX/friend2.cpp`
Purpose: focuses on redefinition rules for friend functions defined inside classes and class templates, including when instantiation triggers the conflict. Symbols/config: grouped cases `func1`-`func_37`, `pr22307`, `pr17923`, `pr8035`, `pr14785`, `D30375`, `PR39742`. Dependencies/integration: exercises ODR-like behavior for injected friend definitions, delayed until template instantiation where appropriate. Risks/study: key distinction is declaration checking versus emitted definition conflicts; many templates are harmless until instantiated.

## `sources/llvm-project/clang/test/SemaCXX/friend3.cpp`
Purpose: checks code generation/mangling for friend function definitions introduced inside classes/templates. Symbols/config: `pr8852::foo` and template `provide<T>::f`, with `FileCheck` against emitted LLVM symbol names. Dependencies/integration: bridges Sema friendship with ABI-visible symbol emission. Risks/study: useful when debugging whether a friend definition lands in the enclosing namespace with the expected mangling.

## `sources/llvm-project/clang/test/SemaCXX/funcdname.cpp`
Purpose: validates MSVC-compatible `__FUNCDNAME__` contents and sizes in ordinary functions, templates, constructors, destructors, and `main`. Symbols/config: Windows triple, `-fms-compatibility`, `static_assert(sizeof(__FUNCDNAME__) == ...)`, and sample decorated-name comments. Dependencies/integration: this is an ABI/extension test for function-name string builtins. Risks/study: the assertions only check length, but the literal comments document the intended decorated names.

## `sources/llvm-project/clang/test/SemaCXX/function-extern-c.cpp`
Purpose: warns on `extern "C"` functions whose signatures use user-defined or incomplete return types incompatible with C, while allowing safe parameter/return cases. Symbols/config: types `A`, `S`, `U`, `S2`, `mypodstruct`, namespaces `test2`, `test3`, `rdar13364028`, and pragma-based warning suppression. Dependencies/integration: semantic warning coverage for C-linkage compatibility rules and redeclaration behavior. Risks/study: the file distinguishes return-type warnings from parameter acceptance; note the one-time warning behavior on first declaration of incomplete types.

## `sources/llvm-project/clang/test/SemaCXX/function-overload-typo-crash.cpp`
Purpose: ensures typo correction for unresolved function names works with overload sets and templates without crashing. Symbols/config: overloads `min`, template `max`, and heavily overloaded template `somefunc`; bad calls use misspelled `fin`, `fax`, `somefun`. Dependencies/integration: front-end recovery and suggestion quality test. Risks/study: note volume matters here; multiple overload candidates should still yield a single useful “did you mean” target.

## `sources/llvm-project/clang/test/SemaCXX/function-overloaded-redecl.cpp`
Purpose: checks that top-level cv-qualification on by-value parameter types does not create a distinct overload. Symbols/config: `typedef const int cInt;`, declarations and duplicate definitions of `f`. Dependencies/integration: simple redeclaration/redefinition rule test. Risks/study: useful as a canonical “parameter top-level const is ignored” case.

## `sources/llvm-project/clang/test/SemaCXX/function-pointer-arguments.cpp`
Purpose: validates conversion from functions to function pointers when return types, parameter types, qualifiers, and arity do or do not match. Symbols/config: `f1`-`f4`, `good()` assignments, `bad()` mismatch cases, and typedef `F` with `__restrict__`. Dependencies/integration: semantic checks for exact function type compatibility in pointer initialization. Risks/study: highlights that top-level const on value parameters is ignored, but reference qualifiers and parameter count are not.

## `sources/llvm-project/clang/test/SemaCXX/function-redecl-2.cpp`
Purpose: tests conflicting redeclarations inside templates and also pointer equality for function declarations reused across template instantiation. Symbols/config: `redecl_in_templ::func_1`, `constexpr` pointer `p`, template `X<bool>`, and `&g == p`. Dependencies/integration: combines return-type redeclaration errors with function identity in constant expressions. Risks/study: the second half is a subtle check that repeated `extern void g();` in templates still names the same function entity.

## `sources/llvm-project/clang/test/SemaCXX/function-redecl.cpp`
Purpose: broad coverage for function redeclaration mismatches, shadowing, out-of-line definition typo correction, cv/ref/signature mismatches, and friend typo correction in local classes. Symbols/config: namespace `N`, classes `A`, `B`, `Bar`, `Crash`, `TestConst`, namespace `redecl_typo`, struct `CVQualFun`, and many expected typo-correction notes. Dependencies/integration: core Sema regression for declaration matching and diagnostic wording. Risks/study: this is especially relevant for out-of-line definition matching; many tests ensure Clang chooses the right “did you mean” target, not just any near spelling.

## `sources/llvm-project/clang/test/SemaCXX/function-type-qual.cpp`
Purpose: rejects illegal cv-qualifiers on non-member function types, function pointers/references, static member functions, and allocation/deallocation operators. Symbols/config: typedef `cfn`, class `C`, namespace `GH79748`, plus a small array-decay template regression. Dependencies/integration: semantic enforcement of where function type qualifiers are permitted. Risks/study: the `new`/`delete` operator cases are important because they are implicitly static and can regress separately from ordinary methods.

## `sources/llvm-project/clang/test/SemaCXX/functional-cast.cpp`
Purpose: extensive coverage of functional-style cast semantics across value-initialization, constructor selection, `const_cast`/`static_cast`/`reinterpret_cast`-like behavior, base/derived conversions, enums, pointers, member pointers, and error recovery. Symbols/config: many helper typedefs and class hierarchies (`A`-`H`, `Co1`-`Co4`, `structure`, `fnptr`), grouped into themed test functions like `t_cc`, `t_529_5_8`, `integral_conversion`, `memptrs`. Dependencies/integration: this is a major semantic regression file for how parser and Sema classify functional casts. Risks/study: functional casts can append const-cast behavior after static/reinterpret-style conversions; many comments mark intentionally accepted or rejected edge cases.

## `sources/llvm-project/clang/test/SemaCXX/generalized-deprecated.cpp`
Purpose: verifies generalized `deprecated` attribute spellings in C++11, including standard, GNU, GNU-style, and `__declspec` forms. Symbols/config: `[[deprecated("1")]]`, `[[gnu::deprecated("3")]]`, `__attribute__((deprecated("2")))`, and `__declspec(deprecated("4"))`. Dependencies/integration: warning-policy test that standard `[[deprecated]]` is treated as a C++14 extension in C++11 mode. Risks/study: small but useful for attribute spelling parity.

## `sources/llvm-project/clang/test/SemaCXX/generic-selection.cpp`
Purpose: tests C11 `_Generic` in C++ mode, including template-dependent controlling expressions, duplicate compatible associations, unreachable qualified/array associations, and parser recovery around elaborated-type associations. Symbols/config: templates `A`, `B`, `Or`, `TypeMask`, `unreachable_associations`, and namespace `GH55562`. Dependencies/integration: semantic plus parser regression for Clang’s `_Generic` extension in C++. Risks/study: notable C++-specific difference is qualifier handling for class types; comments explicitly call out divergence from C behavior.

## `sources/llvm-project/clang/test/SemaCXX/gh102293.cpp`
Purpose: regression file for incomplete-type checks that formerly recursed infinitely, especially involving destructors/virtual bases and self-referential fields. Symbols/config: `HasD`, `HasVT`, `S`, namespace `GH104802` classes `foo`, `bar`, `baz`, `quux`, and namespace `GH141789` with template `S<Ty>`. Dependencies/integration: pure Sema crash-prevention test around incomplete-type diagnostics and template instantiation notes. Risks/study: the key invariant is termination of completeness checking, not complex language semantics.

## `sources/llvm-project/clang/test/SemaCXX/gh113323.cpp`
Purpose: ensures `__builtin_function_start` diagnoses non-function arguments cleanly after an earlier type mismatch in a function-pointer initialization. Symbols/config: `int a() {}`, `constexpr void (*d)() = a`, and `const void *f = __builtin_function_start(d)`. Dependencies/integration: run both with normal recovery and `-fno-recovery-ast` to pin both paths. Risks/study: this is an error-recovery interaction test more than a builtin semantics test.

## `sources/llvm-project/clang/test/SemaCXX/gh113468.cpp`
Purpose: checks that a `break` inside a GNU statement-expression used as an `if` condition is rejected in constexpr context. Symbols/config: `constexpr int expr()` with `if (({ ... break; }))`. Dependencies/integration: syntactic/semantic regression under C++20. Risks/study: the statement expression is only a vehicle; the real target is control-flow validation inside nested extension constructs.

## `sources/llvm-project/clang/test/SemaCXX/gh134265.cpp`
Purpose: regression around operator-delete lookup for virtual destructors and array-delete support, especially avoiding duplicate or spurious diagnostics. Symbols/config: `Foo`, `Bar`, `Baz`, `BarBaz`, base classes `BaseDelete1/2`, `BaseDestructor`, `Final*`, `DeclaredOnly*`, and a `destroying_delete_t` access-control case gated by `MS`. Dependencies/integration: platform-sensitive `-verify` expectations distinguish MSVC extension behavior from non-MS targets. Risks/study: pay attention to when Clang is checking implicit “delete this” for virtual destructors versus actual `delete[]` expressions.

## `sources/llvm-project/clang/test/SemaCXX/gh135694.cpp`
Purpose: verifies that passing a `void` expression to a variadic function is diagnosed even inside `decltype`, `requires`, and templated callable-parameter contexts. Symbols/config: three namespaces, each with variadic `a(...)` and template `b`, plus one non-type template parameter case `F`. Dependencies/integration: regression for semantic checking in unevaluated-ish contexts that still require argument-type validation. Risks/study: good reminder that `decltype(a(void()))` still validates the call expression shape.

## `sources/llvm-project/clang/test/SemaCXX/gh138775.cpp`
Purpose: checks C++20 parsing/compat warnings for `consteval`, `constinit`, and omitted `typename` before dependent type names. Symbols/config: one declaration `template<typename T> consteval T::type f();` and `constinit int x = 4;`, with separate verify prefixes by language mode. Dependencies/integration: mostly warning-group and dialect-mode coverage. Risks/study: exact diagnostic class changes by mode; this file locks those transitions.

## `sources/llvm-project/clang/test/SemaCXX/gh139818.cpp`
Purpose: tests constexpr evaluation of declaration-statements in `for` conditions, especially destructor side effects and throwing constexpr destructors. Symbols/config: `A` mutates a referenced bool in `~A`, `Y` has `constexpr ~Y() noexcept(false) { throw "oops"; }`, functions `f1`/`f2`, and `static_assert`s. Dependencies/integration: runs under both constant evaluators to keep semantics aligned. Risks/study: the important edge is destructor execution on loop-condition objects during constant evaluation.

## `sources/llvm-project/clang/test/SemaCXX/gh183505.cpp`
Purpose: ensures placeholder-type handling and parenthesis stripping in cast-like syntax do not crash unresolved lookup diagnostics. Symbols/config: `(int)(abc<>)` and doubly parenthesized variant. Dependencies/integration: tiny crash-regression for parsing + name lookup. Risks/study: no semantic depth beyond stable error recovery.

## `sources/llvm-project/clang/test/SemaCXX/gh183887.cpp`
Purpose: validates parser/semantic diagnostics for malformed enum syntax involving `explicit(E1())`. Symbols/config: `enum E1 explicit(E1());` inside namespace `GH183887`. Dependencies/integration: multiple expected errors pin how Clang decomposes the bad construct. Risks/study: this is mainly parser recovery; multiple overlapping diagnostics are intentional.

## `sources/llvm-project/clang/test/SemaCXX/gh185270.cpp`
Purpose: regression for rejecting invalid syntax where a function declaration is followed by an initializer-like immediate lambda call. Symbols/config: `void foo()([] consteval -> int { return 0; }());`. Dependencies/integration: parser/Sema recovery test in C++23 mode. Risks/study: useful when investigating declaration-vs-expression ambiguities around immediate lambdas.

## `sources/llvm-project/clang/test/SemaCXX/gh185341.cpp`
Purpose: checks that friend function definitions inside class templates cannot be qualified with `::`. Symbols/config: forward-declared template `D`, primary `foo(D<T>)`, then `friend void ::foo(D) {}` inside `D<T>`. Dependencies/integration: semantic matching and friend-definition legality test. Risks/study: even though the declaration refers to a global function, the in-class friend definition itself must be unqualified.

## `sources/llvm-project/clang/test/SemaCXX/gh187664.cpp`
Purpose: parser regression for repeated named type specifiers that should diagnose cleanly rather than corrupt parser state. Symbols/config: records `A`, `B::C`, `NS::D`, enum `E`, aliases `T`/`U`, template `test_template`, and many malformed declarations `test01`-`test18`. Dependencies/integration: all errors are about combining prior type-name specifiers with tag specifiers or mismatched tag kinds. Risks/study: comments explain that namespaced leading specifiers take a different parser path; those cases are included to guard both paths.

## `sources/llvm-project/clang/test/SemaCXX/gh192026.cpp`
Purpose: verifies copy constructor deletion for a class containing a volatile anonymous union array, and that returning `*this` diagnoses the deleted copy. Symbols/config: `ComplexChain` with `volatile union { ... } state_flags[5]` and `ControlSwitcher`. Dependencies/integration: semantic rule test for implicitly deleted special members based on member copyability. Risks/study: the expected note points at the union-array field as the reason, which matters for diagnostic quality.

## `sources/llvm-project/clang/test/SemaCXX/gh37257.cpp`
Purpose: ensures pack expansion into a constructor call with incomplete array type `int[]` produces a clean error. Symbols/config: `create<T>()`, `test<T, Args...>()`, and instantiation `test<int[]>()`. Dependencies/integration: template instantiation/regression for incomplete object types in local variable declarations. Risks/study: minimal file but useful for preventing crashes in constructor-style initialization of incomplete arrays.

## `sources/llvm-project/clang/test/SemaCXX/gh48974.cpp`
Purpose: checks interaction of `-Werror=unused-parameter` and `-Wfatal-errors` with a simple function definition and later use. Symbols/config: `void a(int &&s) {}` and erroneous `int sum = a(0);`. Dependencies/integration: primary target is that the unused-parameter warning is promoted to an error immediately. Risks/study: the later invalid initialization is effectively unreachable because of fatal warnings.

## `sources/llvm-project/clang/test/SemaCXX/gh53815.cpp`
Purpose: regression to ensure requires-expressions using `Fn().*&Fn::operator()` on generic lambdas do not crash due to placeholder handling. Symbols/config: `has_explicitly_named_overload` and `has_explicitly_named_overload_2`, both instantiated with `decltype([](auto){})`. Dependencies/integration: acceptance test for member-pointer formation inside `requires` and `constexpr` contexts. Risks/study: the expected result is `false`, but the real value of the test is “no crash, no bogus placeholder failure.”

## `sources/llvm-project/clang/test/SemaCXX/gh65522.cpp`
Purpose: checks class template argument deduction diagnostics when a constructor template has a C++20-only non-type template parameter of class type. Symbols/config: class `X`, template `B3`, constructor template `template<X x> B3(T);`, and failing deduction `B3 b3 = 0;`. Dependencies/integration: combines language-compat warnings with detailed deduction-guide notes. Risks/study: this is about implicit guide formation under invalid/incompatible constructor templates.

## `sources/llvm-project/clang/test/SemaCXX/gh84473.cpp`
Purpose: ensures a lambda with `[[gnu::regcall]]` attribute and capture-default compiles without diagnostics in C++23 on x86_64 Linux. Symbols/config: one local variable `b` and one lambda inside `GH84473_bug::f1`. Dependencies/integration: small acceptance/regression for lambda attribute parsing and capture analysis. Risks/study: primarily ABI-attribute plumbing on lambdas.

## `sources/llvm-project/clang/test/SemaCXX/gnu-asm-constexpr.cpp`
Purpose: extensive test of C++26 GNU asm operands supplied as constant-expression string-like objects with `data()`/`size()`, including constexpr heap management, leaks, dependent types, packs, and invalid constraints/register names. Symbols/config: `RAIIBase`, `RAII`, `RAIILeak`, `string_view`, invalid message types, `test_leaks`, `test_packs`, `test_dependent1/2`. Dependencies/integration: covers both constant-evaluation rules and asm-specific operand validation under the GNU target. Risks/study: the leak-based failures show that “string object” validation is tied to constant-evaluation lifetime rules, not just structural shape.

## `sources/llvm-project/clang/test/SemaCXX/gnu-case-ranges.cpp`
Purpose: acceptance test for GNU case ranges in C++ `switch`. Symbols/config: enum `E` and `case two ... two + 1:`. Dependencies/integration: simple extension coverage under `-Wno-covered-switch-default`. Risks/study: no negative coverage; it just locks support.

## `sources/llvm-project/clang/test/SemaCXX/gnu-flags.cpp`
Purpose: validates warning-group routing for several GNU C++ extensions under combinations of global `-Wgnu` and fine-grained subwarnings. Symbols/config: preprocessor switches `NONE`, `ALL`, `ANONYMOUSSTRUCT`, `REDECLAREDCLASSMEMBER`, `FLEXIBLEARRAYUNIONMEMBER`, `FOLDINGCONSTANT`, `EMPTYSTRUCT`; sample types `as`, `rcm::A`, `faum`, `fic`, `ofam`. Dependencies/integration: warning-plumbing test rather than semantic novelty. Risks/study: useful for checking that umbrella warning enable/disable behavior matches per-warning overrides.

## `sources/llvm-project/clang/test/SemaCXX/gnu_inline.cpp`
Purpose: checks C++ handling of `__gnu_inline__`, especially the warning when used without `extern`. Symbols/config: `gnu_inline1` declared `extern inline`, `gnu_inline2` plain `inline`. Dependencies/integration: extension warning regression with historical behavior note in the diagnostic text. Risks/study: ABI/availability semantics of GNU inline differ between C and C++; this file pins Clang’s warning choice.

## `sources/llvm-project/clang/test/SemaCXX/goto.cpp`
Purpose: exercises label lookup, shadowing by variables named `end`, block-local labels, goto across object lifetimes, and interactions with blocks/lambdas. Symbols/config: global `end`, namespace `N`, functions `h`, `h2`, `rdar9135994`, `PR9495`, `PR10620`, `test12`, plus `extern "C" void exit(int);`. Dependencies/integration: semantic control-flow diagnostics and name lookup for labels versus ordinary identifiers. Risks/study: important negative cases are jumping past initialization/destruction boundaries and ensuring object lifetime notes attach to the right declaration.

## `sources/llvm-project/clang/test/SemaCXX/goto2.cpp`
Purpose: acceptance/regression test for a previously problematic nested `goto end;` pattern and `asm goto` inside `try`, `catch`, and discarded `if constexpr(false)` blocks. Symbols/config: `fun`, `subfun`, `asm_goto_try_catch`. Dependencies/integration: no-diagnostics file covering control-flow analysis and GNU asm goto parsing in C++17 with exceptions enabled. Risks/study: the key value is that nested scopes and EH regions should not mis-handle local labels.

## `sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_bitint.cpp`
Purpose: validates `__has_unique_object_representations` for `_BitInt` types, structs containing them, bit-fields, and reference members. Symbols/config: multiple `static_assert`s over signed/unsigned `_BitInt(N)`, templates `check`, `do_check`, `in_struct`, `ref_member`, and structs `bit_fields_1`-`bit_fields_5`. Dependencies/integration: target-dependent trait test guarded by `__BITINT_MAXWIDTH__`. Risks/study: padding is the core issue; several assertions explicitly compare the trait to storage size in bits.

## `sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_member_ptr.cpp`
Purpose: checks `__has_unique_object_representations` for member-function-pointer types and structs containing them across Linux/Windows and 32/64-bit ABIs. Symbols/config: virtual inheritance hierarchy `Base`/`A`, member pointer `p = &A::n`, and structs `B`, `C`. Dependencies/integration: ABI-sensitive trait test with different expectations on Win32 due to padding. Risks/study: good example that the trait depends on representation details, not just source-level type shape.

## `sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_no_unique_addr.cpp`
Purpose: verifies the trait behavior when `[[no_unique_address]]` lets empty members overlap storage or reuse tail padding. Symbols/config: `Empty`, structs `A`, `B`, `C`, and namespace `TailPaddingReuse`. Dependencies/integration: C++20 trait regression focused on layout optimization effects. Risks/study: `C` shows that multiple overlapping empty subobjects can destroy uniqueness even when each member alone would be harmless.

## `sources/llvm-project/clang/test/SemaCXX/i-c-e-cxx.cpp`
Purpose: tests C++ integral constant expression rules and GNU folding extensions, especially where non-ICE expressions are nevertheless folded for array bounds or case labels. Symbols/config: `const int` globals, `pr6206::Foo::kBar`, `rdar9204520::A::B`, `PR8836test`, `arr`, `arr2`, and a bad reinterpret-cast initialization. Dependencies/integration: covers diagnostics that differ between pre-C++11 and later modes, with pedantic and GNU-extension warnings. Risks/study: the file is as much about “what still folds” as about strict ICE legality.

## `sources/llvm-project/clang/test/SemaCXX/identical-type-primary-partial-specialization.cpp`
Purpose: rejects a partial specialization that does not actually specialize anything and instead duplicates the primary template. Symbols/config: primary template `S<decltype(auto) a>` and invalid `struct S<a>`. Dependencies/integration: simple template-declaration correctness test across C++17/C++20. Risks/study: note both diagnostics matter: “does not specialize any template argument” and plain redefinition.

## `sources/llvm-project/clang/test/SemaCXX/ifunc-has-attribute.cpp`
Purpose: tests `__has_attribute(ifunc)` platform availability. Symbols/config: compile-time `#if __has_attribute(ifunc)` with `SUPPORTED` / `NOT_SUPPORTED` macros selected per RUN line. Dependencies/integration: build-configuration test, not a language semantic test. Risks/study: guards against silent platform support drift.

## `sources/llvm-project/clang/test/SemaCXX/ignored-reference-qualifiers-disabled.cpp`
Purpose: verifies split warning control between ignored scalar return qualifiers and ignored qualifiers applied to reference types. Symbols/config: scalar returns `scalar_c/v/cv`, typedef `IntRef`, and template `container<T>::get() const`. Dependencies/integration: warning-group plumbing for `-Wignored-qualifiers` versus `-Wignored-reference-qualifiers`. Risks/study: good example that the same syntax family is intentionally partitioned into separate warning knobs.

## `sources/llvm-project/clang/test/SemaCXX/illegal-member-initialization.cpp`
Purpose: checks diagnostics for constructors that fail to initialize reference/const members and ensures parser recovery after an unknown member type in an initializer list. Symbols/config: structs `A`, `B`, `X`, and `foo` with bad member `foo_t a`. Dependencies/integration: constructor-initialization semantic test with note locations on each required member. Risks/study: the `foo_t` case exists mainly to ensure Clang does not cascade a bogus extra error from the initializer syntax.

## `sources/llvm-project/clang/test/SemaCXX/imaginary-constants.cpp`
Purpose: acceptance test for GNU imaginary literals (`2i`, `2.0if`, etc.) and, in C++14 system-header mode, coexistence with user-defined literal operators for `std::complex`. Symbols/config: `_Complex` globals `val1`-`val6`, then conditional `std::complex` literal operators under `CXX14`. Dependencies/integration: extension support and tokenization/parsing around suffixes. Risks/study: the system-header pragma suppresses conflicts so both built-in imaginary literals and UDL-based meanings can be exercised.

## `sources/llvm-project/clang/test/SemaCXX/implicit-exception-spec.cpp`
Purpose: large regression suite for implicit exception-spec computation, especially cyclic dependence through default member initializers, nested classes, default arguments, destructors, and potentially-constructed subobjects. Symbols/config: `ExceptionIf`, namespaces `InClassInitializers`, `ExceptionSpecification`, `DefaultArgument`, `ImplicitDtorExceptionSpec`, `PotentiallyConstructed`, plus `nothrow` operator new. Dependencies/integration: core Sema test for delayed/noexcept computation and availability diagnostics. Risks/study: the cyclic cases are the hardest part; comments explain why the initializer cannot be fully analyzed without the very exception spec it determines.

## `sources/llvm-project/clang/test/SemaCXX/implicit-int.cpp`
Purpose: rejects C-style implicit-int declarations in C++. Symbols/config: bare `x;` and old-style `f(int y) { ... }`. Dependencies/integration: simple parser/Sema sanity test. Risks/study: none beyond confirming C and C++ divergence.

## `sources/llvm-project/clang/test/SemaCXX/implicit-member-functions.cpp`
Purpose: checks that explicitly defining implicitly declared special members is ill-formed, and that lazy declaration/lookup/instantiation of implicit special members does not recurse incorrectly. Symbols/config: structs `A`-`D`, namespaces `PR6570`, `PR7594`, and `Recursion` with templates `InvokeCopyConstructor`, `pair`, `Line`, `Point`, `Vector`. Dependencies/integration: semantic regression for special-member generation and overload resolution during lazy declaration. Risks/study: the recursive template scenarios are subtle and mainly guard against declaring a copy constructor too early or too late.

## `sources/llvm-project/clang/test/SemaCXX/implicit-virtual-member-functions.cpp`
Purpose: tests implicit virtual destructor generation when suitable `operator delete` is missing or ambiguous, with different behavior pre-C++11 and across Itanium/MS ABIs. Symbols/config: base `A`, derived `B`, `C`, `D`, and ABI-conditioned expectations. Dependencies/integration: ties semantic deletion of implicit destructors to ABI-sensitive virtual destructor rules. Risks/study: the same source is used to pin significantly different diagnostics across standards and ABIs.

## `sources/llvm-project/clang/test/SemaCXX/incomplete-array-extent.cpp`
Purpose: confirms bad builtin syntax in `__array_extent` is diagnosed cleanly. Symbols/config: `return __array_extent(int, );`. Dependencies/integration: parser recovery test for a Clang builtin. Risks/study: minimal.

## `sources/llvm-project/clang/test/SemaCXX/incomplete-call.cpp`
Purpose: ensures calling functions/operators returning incomplete types is rejected across all call syntaxes, including member calls, operator overloads, pointers-to-members, function pointers, and template instantiations. Symbols/config: incomplete `A`, function `f`, template `ft`, class `B` with many operators, incomplete `C`, and `pr18542::X::basic_istream`. Dependencies/integration: semantic coverage for incomplete return type checks plus one nested-class out-of-line-definition mismatch case. Risks/study: the file cleanly enumerates which syntactic forms eventually funnel into the same “calling … with incomplete return type” rule.

## `sources/llvm-project/clang/test/SemaCXX/increment-decrement.cpp`
Purpose: tests cv-qualified result types of pre/post increment and decrement on `volatile int`. Symbols/config: global `volatile int i`, bindings to `const int&`, and bad `++i` / `--i` reference bindings. Dependencies/integration: semantic type-checking regression for operator result categories and qualifiers. Risks/study: shows the difference between post-increment producing a prvalue copy and pre-increment yielding a volatile-qualified lvalue.

## `sources/llvm-project/clang/test/SemaCXX/indirect-goto.cpp`
Purpose: no-crash test for GNU indirect goto with a temporary object expression in the computed label. Symbols/config: `goto *(A(), &&L);`. Dependencies/integration: parser/control-flow support for GNU extension in C++. Risks/study: object lifetime is incidental; the important property is recovery and acceptance.

## `sources/llvm-project/clang/test/SemaCXX/inherit.cpp`
Purpose: checks base-specifier legality: duplicate `virtual`, incomplete or non-class bases, unions as bases or derived types, duplicate direct bases through typedefs, and flexible-array-containing base classes. Symbols/config: classes `A`-`K`, unions `U1`/`U2`, typedef chain `G_copy*`, and struct `J` with flexible array. Dependencies/integration: straightforward inheritance semantic validation. Risks/study: `K : J` is a useful reminder that layout-invalid bases are rejected even if syntactically class-like.

## `sources/llvm-project/clang/test/SemaCXX/init-expr-crash.cpp`
Purpose: regression for crashes while materializing exception specs/default initialization in templates with invalid member initializers. Symbols/config: templates `A`, `B`, and `X`, with undeclared `UNDEFINED`, invalid `sizeof(B<char>::tab)`, and nested initializer list `a[1][1] = {n}`. Dependencies/integration: error-recovery test during template parsing/instantiation. Risks/study: this is mostly about avoiding secondary crashes after primary initializer errors.

## `sources/llvm-project/clang/test/SemaCXX/init-priority-attr.cpp`
Purpose: validates `init_priority` attribute parsing, argument checking, applicability restrictions, reserved-priority diagnostics, and unknown-attribute fallback on unsupported targets. Symbols/config: class `Two`, variables `foo`, `loo`, `goo`, `coo`, `zoo`, `boo`, `koo`, `auto_var`, `struct_var`, macros `SYSTEM` and `NOERROR`. Dependencies/integration: attribute semantics plus warning/error policy across different triples and system-header suppression. Risks/study: this is as much about target support and warning severity as it is about attribute syntax.

## `sources/llvm-project/clang/test/SemaCXX/injected-class-name-crash.cpp`
Purpose: parser crash regression around malformed base-specifier syntax involving an injected-class-name template definition. Symbols/config: `template <class T> struct X : public Foo<Bar { ... };` and out-of-line `X<T>::X()`. Dependencies/integration: parser recovery and template/class-name handling. Risks/study: diagnostics are intentionally rough; stability is the real goal.

## `sources/llvm-project/clang/test/SemaCXX/inline.cpp`
Purpose: rejects illegal `inline` on data members/local variables and warns on inline variables before C++17. Symbols/config: `struct c { inline int a; };`, local `inline int a;`, and global `inline int a;` with dialect-specific wording. Dependencies/integration: syntax plus warning-group coverage for the C++17 inline-variable feature. Risks/study: separates “completely invalid placement” from “valid but extension/compat warning.”

## `sources/llvm-project/clang/test/SemaCXX/instantiate-blocks.cpp`
Purpose: tests template instantiation inside Clang blocks, including capture mutability and block return type deduction conflicts. Symbols/config: templates `foo` and `noret`, `__block` storage, block literals returning `t`/`r`, and namespace `rdar41200624::S`. Dependencies/integration: combines templates with the blocks extension, which has its own capture and return-deduction rules. Risks/study: the first function is mainly about needing `__block` for mutation inside a block, even when types are template parameters.

## `sources/llvm-project/clang/test/SemaCXX/instantiate-template-broken-nontype-default.cpp`
Purpose: no-crash test for CTAD and deduction-guide diagnostics when a non-type template parameter’s type is itself invalid. Symbols/config: undeclared `Missing`, template `Klass<T, Missing b = a>`, and `Klass foo{5};`. Dependencies/integration: parser/Sema recovery for malformed template parameter lists while still synthesizing deduction-guide notes. Risks/study: the recovered “`int b = <recovery-expr>()`” wording is part of the expected behavior.

## `sources/llvm-project/clang/test/SemaCXX/instantiate-template-fatal-error.cpp`
Purpose: ensures a fatal diagnostic inside a template instantiation (`-Wold-style-cast` promoted to fatal) does not cause secondary issues. Symbols/config: `foo0`, templates `S1`/`S2`, and `foo1` instantiating `S2<int>::m1`. Dependencies/integration: warning-to-error control during template instantiation is the main target. Risks/study: because warnings are fatal, later template work should stop cleanly.

## `sources/llvm-project/clang/test/SemaCXX/int-ptr-cast-SFINAE.cpp`
Purpose: checks that invalid pointer arithmetic assignment (`a -= b` on pointers) behaves correctly inside SFINAE detection machinery. Symbols/config: helper metaprogramming `select`, `true_type`/`false_type`, `test<T>`, and `has_minus_assign`. Dependencies/integration: semantic error in unevaluated/substitution context should drive trait selection and failing `static_assert`. Risks/study: demonstrates how non-SFINAE-friendly expressions can still be probed via `sizeof(expr,1)` tricks.

## `sources/llvm-project/clang/test/SemaCXX/integer-overflow.cpp`
Purpose: very broad warning test for compile-time signed integer overflow across declarations, control flow, casts, complex lvalues, array indices, function calls, VLAs, and constant-expression contexts. Symbols/config: typedefs `uint64_t`/`uint32_t`, many `overflow*` locals, functions `f0`-`f2`, namespaces `EvaluationCrashes`, `GH31643`, `GH63629`, `GH46755`. Dependencies/integration: warning-quality and folding behavior across both old and experimental constant evaluators. Risks/study: one of the main overflow-warning regression suites; it deliberately mixes expressions that later become unsigned/64-bit with the earlier overflowing `int` subexpression that must still warn.

## `sources/llvm-project/clang/test/SemaCXX/internal_linkage.cpp`
Purpose: validates `internal_linkage` attribute applicability, placement on first declaration, namespace misuse, and ignored local-variable cases. Symbols/config: function `f`, class `A`, members `y`, `f1`-`f4`, variable `zz`, namespace `Z`, function `g`, enum `E`, and C++11 attribute spelling `[[clang::internal_linkage]]`. Dependencies/integration: attribute semantics and redeclaration matching. Risks/study: class-level acceptance versus member-level rejection/ignoring is the central distinction.

## `sources/llvm-project/clang/test/SemaCXX/invalid-aligned-attr.cpp`
Purpose: crash-regression for an invalid `alignas` argument with follow-on `alignof(Foo)`. Symbols/config: `struct alignas(invalid()) Foo {};` and `constexpr int k = alignof(Foo);`. Dependencies/integration: both recovery-AST and normal modes are exercised. Risks/study: important because attribute parsing failure should not poison later layout queries.

## `sources/llvm-project/clang/test/SemaCXX/invalid-base-inheritance.cpp`
Purpose: no-crash validation for incomplete, non-class, and pointer base-specifiers. Symbols/config: namespace `GH147186`, forward-declared `X`, classes `A`, `Y`, `Z`. Dependencies/integration: parser/Sema recovery for invalid inheritance syntax in C++20 mode. Risks/study: the mixed case `class Z : X*, virtual int` ensures multiple base errors can coexist cleanly.

## `sources/llvm-project/clang/test/SemaCXX/invalid-constructor-init.cpp`
Purpose: crash-regression around invalid constructor/default-member initializers, constexpr evaluation, statement expressions, delegating constructors, and heap allocation in default initializers. Symbols/config: `X`, `X2`, `X3`, `CycleDelegate`, `X4`, and failed constant initializations `Z` and `s`. Dependencies/integration: recovery-AST mode is important because later constexpr evaluation touches the bad initializers. Risks/study: the delegation case explicitly guards against a bogus “delegation cycle” after an initializer error.

## `sources/llvm-project/clang/test/SemaCXX/invalid-decl-hiding.cpp`
Purpose: tests name-hiding behavior when invalid declarations share names with classes or imported symbols. Symbols/config: `Test1`-`Test5`, namespaces `Test3a`/`Test3b`, invalid base `NoSuchType`, and function/class name collisions. Dependencies/integration: semantic lookup rules under partially-invalid declarations. Risks/study: important distinction: some invalid declarations still hide, others do not if the declaration never successfully establishes the value/type binding.

## `sources/llvm-project/clang/test/SemaCXX/invalid-decl.cpp`
Purpose: checks that friend declarations with default arguments must be the only declaration, including both template and non-template friend definitions. Symbols/config: `test1::bar` and `test2::bar`. Dependencies/integration: straightforward friend/default-argument rule enforcement. Risks/study: tiny but complementary to the larger friend suites.

## `sources/llvm-project/clang/test/SemaCXX/invalid-deduction-guide-as-template-candidates.cpp`
Purpose: rejects `Foo();` as a malformed deduction-guide declaration and ensures ordinary variable deduction `Foo vs;` reports viable-constructor/guide notes. Symbols/config: primary template `Foo<T>` only. Dependencies/integration: parser distinction between CTAD variable declarations and deduction-guide syntax. Risks/study: useful for understanding how a parenthesized declaration with no trailing return type is classified.

## `sources/llvm-project/clang/test/SemaCXX/invalid-if-constexpr.cpp`
Purpose: regression for typo correction and placeholder parsing inside `if constexpr` conditions. Symbols/config: namespace `GH61885`, misspellings `similer<>`, `AAA<>`, and undeclared `__adl_swap<>`. Dependencies/integration: diagnostics should suggest nearby functions and also warn when a function name decays to a truthy address. Risks/study: this is primarily about error messaging order in templated-looking conditions.

## `sources/llvm-project/clang/test/SemaCXX/invalid-instantiated-field-decl.cpp`
Purpose: tests template instantiation diagnostics for an invalid dependent field type and incomplete element type affecting array size computation. Symbols/config: `SmallVectorImpl`, `SmallVector`, missing member type `U`, forward-declared `CallSite`, and `InlineFunctionInfo`. Dependencies/integration: semantic instantiation notes should point back through the dependent base/member chain. Risks/study: combines two failure causes in one template (`no type named 'U'` and `sizeof` incomplete type), which is useful for recovery stability.

## `sources/llvm-project/clang/test/SemaCXX/invalid-member-expr.cpp`
Purpose: parser/Sema recovery test for invalid member-access suffixes like `.int`, destructor on builtins, malformed `operator` names, and some secondary range/minmax-related crashes. Symbols/config: `X`, namespaces `test3` and `rdar11293995`, plus local `initializer_list`/`minmax` scaffolding. Dependencies/integration: covers token classification after `.`/`->` and a few unrelated crash regressions. Risks/study: this file is heterogenous; the first two functions are the core member-expression parser checks.

## `sources/llvm-project/clang/test/SemaCXX/invalid-requirement-requires-expr.cpp`
Purpose: ensures recursive template instantiation inside a `requires` nested requirement produces bounded diagnostics rather than crashing or infinitely recursing. Symbols/config: template `A<x>::far()`, friend access through `B`, and `requires A<x-1>::far();`. Dependencies/integration: explicit `-ftemplate-depth=5` and backtrace-limit settings are part of the test contract. Risks/study: good reference for how Clang truncates recursive template notes inside requires-expressions.

## `sources/llvm-project/clang/test/SemaCXX/invalid-std-initializer-list.cpp`
Purpose: tests failure mode when `std::initializer_list` itself is declared invalid, and range-for / braced-init deduction instantiate that broken declaration. Symbols/config: invalid `std::initializer_list` template with default argument `T::x`, namespace `gh132256`, `auto x = {1}`, and `for(int x : {1, 2});`. Dependencies/integration: regression for propagating template-default-argument instantiation notes from core language constructs. Risks/study: useful because brace-init handling often assumes a sane `std::initializer_list`.

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-base-specifier.cpp`
Purpose: no-crash test for dependent base-specifiers formed from invalid `decltype(Foo(T()))` expressions and aliases. Symbols/config: overloaded `Foo(int *)`, templates `Crash`, `Alias`, `Crash2`, `Base`, `Crash3`, and instantiating `test*()` functions. Dependencies/integration: combines overload resolution failure with template inheritance and alias instantiation notes. Risks/study: the three variants ensure recovery works whether the bad base comes directly, via alias, or wrapped in another template.

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-declaration.cpp`
Purpose: rejects a templated non-static data member declaration. Symbols/config: `struct S { template <typename> int i; };`. Dependencies/integration: simple rule-enforcement test. Risks/study: none beyond parser clarity.

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-params.cpp`
Purpose: parser recovery for malformed template parameter lists that accidentally introduce incomplete non-type parameters or broken nested declarations. Symbols/config: template class `Foo`, bogus `UBar`, class `C0`, malformed `S0`, and constructor/member uses of `S0<int>`. Dependencies/integration: ensures later uses still diagnose coherently after early template-parameter parse failures. Risks/study: the comments/notes are important here because the parser is forced into a recovery path that can easily cascade.

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-specifier.cpp`
Purpose: crash-regression around invalid `template` keyword usage in declarations and qualified calls. Symbols/config: `const template basic_istream<char>;` and `S::template y<char>(1)` inside template class `Y`. Dependencies/integration: parser/Sema recovery test. Risks/study: diagnostics are not the focus; stability is.

## `sources/llvm-project/clang/test/SemaCXX/invalid-this-in-lambda.cpp`
Purpose: rejects use of `this` in a lambda return type at namespace scope. Symbols/config: `decltype([]()->decltype(this) { }) a;`. Dependencies/integration: semantic context check for `this`. Risks/study: minimal but precise.

## `sources/llvm-project/clang/test/SemaCXX/issue547.cpp`
Purpose: acceptance test for partial specializations that classify function types by cv/ref qualifiers and variadicness. Symbols/config: primary `classify_function`, many specializations, typedefs `f0`-`f3`, and `check0`-`check3` arrays. Dependencies/integration: template pattern matching over function types only. Risks/study: handy reference for how function type qualifiers appear in template specialization patterns.

## `sources/llvm-project/clang/test/SemaCXX/labeled-break-continue-constexpr.cpp`
Purpose: validates named-loop `break`/`continue` in constant evaluation, including destructor execution when exiting nested loops and switches. Symbols/config: `Tracker`, constexpr functions `f1`-`f12`, array/range-for case `f10`, temporary-containing range object in `f11`. Dependencies/integration: requires `-fnamed-loops`; runs under both constant evaluators. Risks/study: the destructor-tracking cases are the most interesting because they show constant evaluation must preserve normal unwinding/lifetime behavior for labeled exits.

## `sources/llvm-project/clang/test/SemaCXX/labeled-break-continue.cpp`
Purpose: checks legality of named-loop `break`/`continue` targets and rejects use from loop initializers or nested lambdas where the label is not an enclosing loop/switch. Symbols/config: global array `a`, struct `S`, functions `f1`-`f3`. Dependencies/integration: syntax/semantic regression for the `-fnamed-loops` extension in C++20 mode. Risks/study: good contrast with the constexpr file; this one focuses on scope/target validation only.

## `sources/llvm-project/clang/test/SemaCXX/lambda-as-default-parameter.cpp`
Purpose: diagnoses use of an incomplete type as a default argument object initialized by a lambda body referencing that same parameter name. Symbols/config: forward-declared `struct a;`, declaration `void b(a c = [] { return c; });`. Dependencies/integration: parser/semantic interaction between default arguments, lambdas, and incomplete types. Risks/study: both the incomplete parameter object and lambda body reference are relevant to the failure.

## `sources/llvm-project/clang/test/SemaCXX/lambda-attributes.cpp`
Purpose: ensures attributes on lambda call operators are preserved through template instantiation, AST dumping, and PCH serialization. Symbols/config: macro `PRESERVE`, template `f<T>()` with many lambdas using `preserve_most`, `cdecl`, and `[[clang::annotate_type]]`, plus `FileCheck` on AST dumps. Dependencies/integration: this is more AST/type-sugar preservation than ordinary Sema. Risks/study: especially relevant for attribute-carrying `FunctionProtoType` sugar and nested generic lambdas.

## `sources/llvm-project/clang/test/SemaCXX/lambda-call.cpp`
Purpose: checks explicit-object-parameter lambda call resolution and notes when the recursive call passes the wrong argument type. Symbols/config: `auto l = [](this auto& self, int) -> void { self("j"); };`. Dependencies/integration: C++23 call-operator resolution test. Risks/study: the explicit object parameter is not the failing part; the inner call’s `const char[2]` to `int` mismatch is.

## `sources/llvm-project/clang/test/SemaCXX/lambda-capture-type-deduction.cpp`
Purpose: comprehensive suite for the type/value category of captured names in lambda bodies, `noexcept`, `requires`, attributes, nested lambdas, dependent contexts, init-captures, variadic captures, and parameter types derived from `decltype((capture))`. Symbols/config: `is_same`, `test_requires`, `gnu_attributes`, `dependent*`, `check_params`, namespaces `GH61267`, `GH65067`, `GH63675`, `GH115931`, `GH47400`, `GH84961`. Dependencies/integration: modern C++23 lambda semantics test with many dependent and concept-heavy scenarios. Risks/study: the central rule is that copy-captured names are lvalues referring to closure members, with `const` depending on `mutable`; most sections are variations on that invariant.

## `sources/llvm-project/clang/test/SemaCXX/lambda-conversion-op-cc.cpp`
Purpose: ABI-focused test for lambda conversion operators to function pointers under different calling conventions, default calling-convention options, and generic lambdas. Symbols/config: lambdas `normal`, `vectorcall`, optional `thiscall`, `cdecl`, generic versions, many pointer initializations under `BAD_CONVERSION` / `BAD_VEC_CONVERS`, and large `FileCheck` AST expectations. Dependencies/integration: spans Sema, AST types, and ABI lowering of synthesized `operator T(*)()` and `__invoke`. Risks/study: generic lambdas are the subtle part because conversion operator templates and instantiated specializations must carry the right calling convention separately from `operator()`.

## `sources/llvm-project/clang/test/SemaCXX/lambda-expressions-gh56071.cpp`
Purpose: regression for dependent return-type deduction and nested generic lambdas inside fold-like helper patterns. Symbols/config: `lambda_wrapper`, `bw`, `check_return_type`, and namespaces `test1`/`test2` with outer and inner generic lambdas. Dependencies/integration: acceptance/no-crash test for template instantiation through nested lambdas. Risks/study: the interesting part is that inner lambda return types depend on captured outer generic parameters.

## `sources/llvm-project/clang/test/SemaCXX/lambda-expressions.cpp`
Purpose: massive general regression suite for C++ lambda semantics across capture rules, return type deduction, special members, NSDMIs, templates, blocks interaction, typo correction, generic lambdas, attributes, friend restrictions, constexpr use, and many crash bugs. Symbols/config: numerous namespaces (`ExplicitCapture`, `ImplicitCapture`, `SpecialMembers`, `VariadicPackExpansion`, `CaptureIncomplete`, `PR*`, `GH*`, etc.), with both positive and negative cases and AST checks for one attribute example. Dependencies/integration: this is one of Clang’s central lambda Sema test files; it spans parsing, semantic analysis, diagnostics, template instantiation, extension gating, and some AST shape. Risks/study: best approached by namespace because behaviors vary widely; capture legality and closure special-member generation are recurring themes.

## `sources/llvm-project/clang/test/SemaCXX/lambda-implicit-this-capture.cpp`
Purpose: warns that implicit capture of `this` via `[=]` is deprecated in C++20 while remaining accepted. Symbols/config: `struct A::f()` with `[=] { return i; }`. Dependencies/integration: warning-mode regression with separate verify prefixes for warning-suppressed runs. Risks/study: this is specifically a standards-evolution warning, not a hard semantic rejection.

## `sources/llvm-project/clang/test/SemaCXX/lambda-invalid-capture.cpp`
Purpose: crash-regression for capturing objects of invalid type and for implicit capture failure inside a lambda with no default capture. Symbols/config: invalid `struct g { j; }`, capture of `child` and `child[100]`, and `pr43080` using `i` in `sizeof i < i`. Dependencies/integration: parser/Sema recovery around invalid captured entities. Risks/study: the captures are used to ensure closure formation still behaves predictably even when the captured declaration itself is broken.
