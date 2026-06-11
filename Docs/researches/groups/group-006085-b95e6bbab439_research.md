## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-libc-functions.cpp`
Lit regression for unsafe-buffer libc/format-call diagnostics in C++ and ObjC++, with `RUN` variants covering `-Wunsafe-buffer-usage`, narrower libc/format subflags, and `TEST_STD_NS` namespace qualification. Key scaffolding is a fake libc plus minimal `std::span`, `basic_string`, `basic_string_view`, and `addressof`; the test exercises builtin names, global/`std::` name matching, format-attribute propagation, `memset` special handling, pragma suppression, and “safe” counterexamples. Main study note: the file intentionally documents conservative behavior and known gaps via comments/FIXMEs, especially around `memset`, format precision, and size/pointer matching heuristics.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-fixits-test.cpp`
Parseable-fixit/FileCheck test for multi-declaration pointer groups that should or should not be rewritten to `std::span<int>`. Functions `foo1a`..`foo3b` model assignment graphs where bounds can propagate or where `.data()`-based rewrites are intentionally withheld. Risk/study point: several `FIXME` comments mark cases the analyzer can diagnose but not safely autofix.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-ptr-init-fixits.cpp`
Focused fixit test for pointer-initialization chains and grouped propagation from `new[]` allocations through copied pointers. Important details are placeholder extent insertions (`<# placeholder #>`) when the source bound is no longer explicit and crash coverage in `test_crash`. Integration role is fixit synthesis, not warning selection.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-ptr-init.cpp`
Warning/`-verify` counterpart of the previous file: it checks which declarations get unsafe-pointer warnings and which note text describes required `std::span` propagation. The scenarios are the same pointer-init chains, RHS/LHS propagation, grouping, and a crash regression. Study note: `rhs_span3` explicitly records a missing fixit case.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc-fixits.cpp`
Parseable-fixit coverage for “unsafe use container” style control-flow cases where assignments happen inside `if` bodies, `if` conditions, or call arguments. `bar(int*)` is only a sink; the actual target is whether grouped declarations are rewritten when later buffer access makes them unsafe. Risk: condition-only assignments with no unsafe use intentionally stay silent.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-uuc.cpp`
Warning-only version of the UUC control-flow tests. It validates that assignments inside branches/conditions can still attach later unsafe accesses to the right variable and produce propagation notes. Integration role is CFG-sensitive warning reachability.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-multi-decl-warnings.cpp`
Broad warning matrix for multi-decl propagation across local assignments, chains, cycles, pointer arithmetic, `typeid`, negative indexing, and fixable vs unfixable RHS/LHS cases. The stub `std::type_info` is present only for `typeid` paths. Main risk/study value is in the many `FIXME` cases showing where assignment edges are understood for diagnostics but not safe for automatic rewrites.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-fixits.cpp`
Ensures `-fsafe-buffer-usage-suggestions` produces no parseable fixits in unsupported language modes and standards: C, older C++, and ObjC++. The body still uses ordinary unsafe pointer patterns and typedef aliases, but the only checked output is `CHECK-NOT: fix-it:`. Integration role is option/language gating for the fixer.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-no-libc-functions-in-c.c`
Tiny language-boundary regression: in C/ObjC mode, `__asan_memcpy` should not be treated as a libc unsafe-call diagnostic source, but raw `p[5]` still warns. It prevents C++-specific libc-name logic from leaking into C.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-fixit.cpp`
Checks that `#pragma clang unsafe_buffer_usage begin/end` suppresses fixits for accesses inside the opt-out region, even when ordinary diagnostics are otherwise enabled or combined with `#pragma clang diagnostic`. It also tests variable-group suppression propagation: if the only unsafe use in a dependency group is suppressed, the whole group should stay unfixed. Risk is subtle interaction between region suppression and group solving.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-misuse.cpp`
Negative parser/semantic tests for pragma misuse: nested `begin`, unmatched `end`, invalid option names, and an unclosed region at end of file. It includes `warn-unsafe-buffer-usage-pragma.h` to verify include-boundary behavior. Integration role is robust diagnostic handling for pragma state.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-pch.cpp`
Regression for unsafe-buffer pragma handling when code is preincluded directly or via PCH. The self-header pattern defines `a(int*)` once and then reuses it from a consumer TU, checking warning location stability and that opt-out regions survive serialization. This is diagnostic-state/PCH integration coverage.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.cpp`
Warning-mode version of the pragma tests. It confirms opt-out regions suppress unsafe-buffer warnings while unrelated diagnostics like `-Wunused-value` still fire, and that notes attach only to unsuppressed uses. The included helper header is used to prove pragma state crosses textual inclusion correctly.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.h`
Small macro-driven include fragment that increments `p1` in suppressed contexts or `p2` where warnings are expected. It has no standalone semantics; its integration role is to let parent tests verify pragma state across `#include`.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-source-ranges.cpp`
Diagnostic UX test for `-fdiagnostics-print-source-range-info`: every pointer arithmetic or subscript expression checks the exact range reported for the unsafe operand. Important symbols are only `ptr` and `i`. Study note: it validates operand selection, not the existence of the warning itself.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-crashes.cpp`
Single crash regression ensuring suggestion generation does not fail on parenthesized decay/reference patterns like `&(unsafe_pointer)[1]`. The global `unsafe_pointer` still gets the normal unsafe-pointer warning, and the call site gets only the access note.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-flag.cpp`
Compiler-option plumbing test for safe-buffer suggestions through `-cc1`, driver flags, `-fno-safe-buffer-usage-suggestions`, and `-Xclang`, with “last flag wins” precedence checks. `foo` is just a stable unsafe function body used under `verify=ON/OFF`. Integration role is flag semantics, not analysis behavior.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-test-unreachable.cpp`
Minimal regression proving `__builtin_bzero` still produces an unsafe-call warning even when wrapped through a `bzero` macro and helper function. It protects a previously unreachable/suppressed path in builtin handling.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-unique-ptr.cpp`
Tests the dedicated diagnostic for `std::unique_ptr<T[]>` direct indexing. A fake `unique_ptr` only exposes `operator[]`; the rule intentionally allows `p1[0]` but warns on variable, nonzero constant, and computed indices because bounds are unavailable. Integration role is container-specific warning policy.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-data-invocation.cpp`
System-header-suppressed test for warning on unsafe `.data()` invocation when the result is cast to a larger/incompatible type or used in dynamic downcasts. It defines minimal `std::span`, `vector`, `array`, and a duplicate `data()`-bearing class to separate targeted patterns from unrelated ones. Risks/study notes are explicit TODOs for false negatives and currently conservative cast-size logic.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-warning-unevaluated-context.cpp`
Verifies unsafe-buffer notes are suppressed in unevaluated contexts such as `sizeof`, `decltype`, `__typeof`, `noexcept`, and `typeid`, but can still appear in selected `_Generic` branches that are evaluated semantically. Integration role is expression-context filtering in the unsafe-buffer visitor.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage.cpp`
Primary end-to-end unsafe-buffer warning suite covering pointer arithmetic, array subscripts, raw arrays, members, lambdas/blocks, globals, typedefs, templates, pointer-to-member, multi-line declarations, and system-header suppression via self-include. `foo(...)` is the sink used to keep expressions alive, and `-fsafe-buffer-usage-suggestions` enables note text about `std::span`/`std::array` hardening. Main study value is breadth; explicit FIXME comments mark remaining gaps such as missing instantiation notes and file-scope access handling.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-coro.cpp`
No-diagnostics coroutine regression for `-Wunsequenced`. The file builds minimal `Task` and `generator` coroutine types on top of `std-coroutine.h` and checks patterns like `co_await go(++x)` and `co_yield start++` do not spuriously warn. Integration role is sequencing analysis around coroutine lowering.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced-paren-list-init.cpp`
Small C++20 sequencing test for parenthesized aggregate and array initialization. `agg1/arr1` show well-ordered cases; `agg2/arr2` prove modification-plus-access in initializer elements still triggers `-Wunsequenced`.

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced.cpp`
Main `-Wunsequenced` semantic test matrix, split by `cxx11` and `cxx17` expectations. It covers builtins, overloaded operators, short-circuiting, comma/conditional expressions, template instantiation, member/bitfield/union/reference edge cases, structured bindings, and value categories. Risks/study notes are embedded as TODO/FIXME markers for known false negatives around aliases, unions, and some member identity tracking.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-attribute.cpp`
Validates `__attribute__((warn_unused))` on class types participates in normal unused-variable diagnostics and rejects application to non-class entities. `Test` vs `TestNormal` make the contrast explicit.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-but-set-parameters-cpp.cpp`
C++-specific `-Wunused-but-set-parameter` coverage for ordinary functions and blocks, with exemptions for struct-value parameters and references to match GCC behavior. The `unused` attribute on `z` confirms explicit suppression still works.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-but-set-variables-cpp.cpp`
Variable analogue of the previous test. It exercises plain locals, blocks, struct exemptions, `warn_unused`-annotated types, constexpr/const-size uses, overloaded operators, template-dependent operators, and declaration-in-condition statements. Integration role is C++-aware “set but not used” logic.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-comparison.cpp`
Exercises `-Wunused-comparison` on builtin and overloaded `==`, `!=`, and relational operators across statements, control-flow bodies, macros, statement expressions, and self-comparison. Important integration details are the note text suggesting `=` or `|=` and the distinction between overloaded operators returning references vs booleans.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped-fmv.cpp`
File-scope unused warning test for function multiversioning on Apple arm64. Only the `target_version("default")` implementation of an entirely unused FMV set should warn; a set referenced through `definite_user()` should not. This is linkage/codegen-oriented warning behavior.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped.cpp`
Large file-scope unused-entity suite: static functions, anonymous namespaces, member functions, templates/specializations, variable templates, header inclusion, constexprs, friend behavior, linkage-sensitive “not needed and will not be emitted” cases, and local anonymous types. Main risks/study points are the explicit FIXMEs where warnings are still missing or intentionally suppressed due to linkage uncertainty.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-label-error.cpp`
Regression for unused-label warnings interacting with misplaced attributes and pragmas. It shows that correct label warnings still appear (`A`, `B`) but secondary unused-label noise is suppressed when parse errors intervene (`C`, `D` cases).

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-lambda-capture.cpp`
Comprehensive `-Wunused-lambda-capture` coverage: explicit/implicit captures, init-captures, trivial vs nontrivial objects, `this` and `*this`, generic lambdas, nested lambdas, templates, and VLA captures. The diagnostic intentionally distinguishes “capture is not used” from “not required to be captured” in unevaluated or constant-expression-only uses. Integration role is capture-necessity analysis.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-serialize.cpp`
PCH serialization regression for `-Wunused-local-typedef`. The typedef inside `myfun()` should warn when the PCH is consumed, not while the header PCH is built, and the warning should repeat on each use.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-x86asm.cpp`
Architecture-specific no-diagnostics test showing typedefs and aliases referenced only from MS-style inline asm still count as used. It depends on x86 registration and `-fasm-blocks`.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef.cpp`
Main local typedef/type-alias warning suite. It covers scopes, nested classes, templates, `using`, dependent usage, anonymous structs needing tag-name notes, “sneaky” local types escaping through return type/member pointers, constructor-init names, placement new/delete, and linkage-sensitive heuristics. Study note: several cases exist purely to prove a local typedef can be used after scope exit, so suppressing warnings requires escape analysis.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters-coroutine.cpp`
Coroutine-specific check that normal unused-parameter analysis still fires on coroutine-returning functions and coroutine lambdas. It depends on `Inputs/std-coroutine.h` but the interesting behavior is only diagnostic preservation through coroutine transformation.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-parameters.cpp`
Template/member-function unused-parameter coverage with a pack-expansion case showing parameter packs are not misdiagnosed when only one pack is referenced through a nested lambda. Also verifies `[[gnu::naked]]`/`__attribute__((naked))` functions are exempt.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-private-field-delayed-template.cpp`
Regression for `-Wunused-private-field` under delayed template parsing. The template method writes `x`, so no warning should appear even when the parse is deferred; this is Windows/MSVC-compat plumbing.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-private-field.cpp`
Extensive private-field warning suite spanning C++20 defaulted comparisons, friends, constructors/initializers, template friends, anonymous unions, `maybe_unused`, `warn_unused`, side-effecting initializers, and multiple regression namespaces. Integration role is deciding what counts as a field “use” when the use is implicit, friend-mediated, synthesized, or version-dependent. The file is also valuable as a map of known blind spots around unions and aliasing.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-result.cpp`
Core unused-result coverage for GNU/Clang attributes and `[[nodiscard]]` on functions, methods, types, constructors, typedefs, templates, inheritance, and custom messages. Important behavior: function-level attributes override type-level ones, explicit `(void)` suppresses warnings, and type attributes on derived classes are not inherited. Risks/study notes are the deliberate differences between GNU `warn_unused`, GNU/Clang `warn_unused_result`, and standard `nodiscard`.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-value-cxx11.cpp`
C++11-focused `-Wunused-value` regression for unevaluated contexts. It checks that side-effecting scalar expressions inside `noexcept`/`decltype` warn, while user-defined operator cases like `s++` or `s = 5` follow object semantics rather than scalar rules. The volatile-array namespace keeps array-to-pointer decay behavior covered.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-value.cpp`
Broader unused-value test matrix across volatile fields, overloaded comparison macros, temporary class objects with `warn_unused`, `typeid` and `sizeof` edge cases, and comma-operator warnings in constant-eval contexts. It is both semantic and UX coverage: some cases ensure warnings are suppressed as idiomatic, others ensure explicit notes about side effects in unevaluated contexts.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-variables-error.cpp`
Negative test that primary semantic errors (undeclared identifier, undefined template instantiation) are still emitted correctly in the presence of `-Wunused-variable`. It guards against warning passes obscuring or reordering hard errors.

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-variables.cpp`
Main unused-variable suite: locals/statics, dependent instantiation timing, copy-elision/constructor heuristics, arrays of records, constexpr/literal types, lifetime extension, RAII wrappers, and C++17 changes around side-effecting construction. Integration role is deciding when a variable’s initialization/use is semantically meaningful enough to suppress the warning. Many expected notes document standard-version-dependent behavior.

## `sources/llvm-project/clang/test/SemaCXX/warn-using-namespace-in-header.cpp`
`-Wheader-hygiene` test for `using namespace` directives in header global context, including macro expansion, linkage blocks, line markers, and the self-include header/source split. The key risk it covers is confusing header context with namespace/function-local or source-file context.

## `sources/llvm-project/clang/test/SemaCXX/warn-variable-not-needed.cpp`
Tests the stronger “variable is not needed and will not be emitted” warning for internal-linkage globals/templates, plus a static data member that is only incremented in a method and therefore becomes “set but not used”. Integration role is dead-emission analysis rather than plain unused-variable checking.

## `sources/llvm-project/clang/test/SemaCXX/warn-vla.cpp`
Straightforward `-Wvla` C++ coverage for local VLAs, function parameters using VLA syntax, forward declarations, and templates. Important diagnostic structure is the pair of notes pointing to both the parameter supplying the bound and the declarator location.

## `sources/llvm-project/clang/test/SemaCXX/warn-weak-vtables.cpp`
ABI-facing warning test for weak vtable emission. It checks Itanium behavior, suppression on MS ABI, deprecated flag parsing for `-Wweak-template-vtables`, explicit template specializations, and named-module-unit suppression. Study note: the warning is about missing out-of-line virtual definitions, not about virtual dispatch correctness.

## `sources/llvm-project/clang/test/SemaCXX/warn-xor-as-pow.cpp`
Heuristic diagnostic/fixit test for likely exponentiation mistakes written as `^`, especially `2 ^ n` and `10 ^ n`. It covers macros, alternate spellings (`xor`), binary/octal/hex literals, UDLs, C vs C++ parsing differences, and fixit selection (`1 << n`, `1eN`, or no fixit for very large exponents). Risk: this is intentionally heuristic, so the file also documents the sanctioned ways to silence it.

## `sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr-cxx20.cpp`
C++20 regression ensuring `-Wzero-as-null-pointer-constant` still fires inside rewritten comparison expressions involving `<=>`-style machinery and `strong_ordering`. The custom `_CmpUnspecifiedParam` emulates library implementation patterns without needing the real standard library.

## `sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr.cpp`
Primary zero-as-null-pointer suite across raw pointers, function pointers, member pointers, macros, `NULL`, templates, default arguments, system-header macro suppression, and `decltype(nullptr)` casts. Integration role is diagnostic placement and system-header hygiene. The embedded FIXMEs show some template default-argument warnings are intentionally known to be over-eager.

## `sources/llvm-project/clang/test/SemaCXX/wasm-funcref-crash.cpp`
Crash regression for invalid `__funcref` usage on non-function-pointer types in C++. It expects real semantic errors instead of an ICE for globals, typedefs, locals, and malformed parameters. Integration role is robust attribute validation on the wasm reference-types path.

## `sources/llvm-project/clang/test/SemaCXX/wasm-funcref.cpp`
Positive wasm reference-types test showing `__funcref` survives template aliasing and repeated qualification. `IntIntFuncref` and `DoubleQual` are the only important symbols; the file is about type formation, not runtime behavior.

## `sources/llvm-project/clang/test/SemaCXX/wasm-refs-and-tables.cpp`
Semantic restrictions test for WebAssembly reference and table types in C++. Globals are allowed, but exception specifications, throwing/catching, and returning tables/ref types are rejected. This is ABI/toolchain-relevant because wasm references are sizeless and have nonstandard restrictions.

## `sources/llvm-project/clang/test/SemaCXX/wchar_t.cpp`
Basic builtin-type regression for `wchar_t`: cannot be signed/unsigned, works in template/operator contexts, wide string literal concatenation is fine, and assigning `wchar_t*` to `char*` diagnoses without crashing. `SKIP_ERROR_TESTS` gates only the pointer-conversion regression.

## `sources/llvm-project/clang/test/SemaCXX/weak-init.cpp`
Constant-evaluation regression proving weak `const` variables are not compile-time constants for `static_assert`, `constexpr`, or file-scope array bounds because their runtime definition may differ. The notes on `W1`/`W3` are the key expected behavior.

## `sources/llvm-project/clang/test/SemaCXX/windows-Wpadded-bitfield.cpp`
`-Wpadded` layout-diagnostic test for `ms_struct` bitfields across Windows and Linux triples. It checks anonymous zero-width bit-field alignment, same-vs-different unit sizes, large padding before larger bitfields, and tail padding. Integration role is ABI-sensitive layout diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/windows-Wpadded.cpp`
Companion `-Wpadded` test for non-bitfield `ms_struct` layout: aligned members, inheritance, unions with `int:0`, empty structs, and overall alignment padding. Important symbols are `Foo`, `AlignedStruct`, `StructWithUnion`, and the aligned empty/nonempty structs.

## `sources/llvm-project/clang/test/SemaCXX/windows-arm-valist.cpp`
ABI sanity test for Windows ARM: `va_list` should be `char *`. The whole file is a compile-time `static_assert` built from a tiny `is_same` template.

## `sources/llvm-project/clang/test/SemaCXX/wmissing-noreturn-suggestion.cpp`
Suggestion test for `-Wmissing-noreturn` on functions/lambdas/methods that always throw. It intentionally differs by standard level for lambda attributes (C++23 vs extension), and it checks that callers like `ensureZero` are not then misdiagnosed for missing returns. Final/override contexts in `GH167247` are part of the integration boundary.

## `sources/llvm-project/clang/test/SemaCXX/wreturn-always-throws.cpp`
False-positive prevention for return analysis when control flow ends in an always-throwing helper, including template helpers and member specializations. There are no expected diagnostics; the purpose is to keep `-Wreturn-type` and `-Winvalid-noreturn` quiet in these cases.

## `sources/llvm-project/clang/test/SemaCXX/writable-strings-deprecated.cpp`
Mode-sensitive test for converting string literals to `char *`, with warnings vs errors depending on standard and flags like `-fwritable-strings` or `-Werror=deprecated`. It also keeps the deprecated `++bool` warning alive for pre-C++17 modes. Integration role is standards/flag severity control.

## `sources/llvm-project/clang/test/SemaCXX/zero-length-arrays.cpp`
Regression for zero-length arrays as class members and their interaction with special members. `Bar` contains multiple zero-length `Foo` arrays, so copy construction becomes implicitly deleted in newer modes because `Foo`’s copy ctor is inaccessible. The C++20 namespace adds a separate overload-resolution regression.

## `sources/llvm-project/clang/test/SemaHLSL/lit.local.cfg`
Local Lit config that restricts the SemaHLSL test directory to `.hlsl` files. Its only integration role is test discovery/filtering.

## `sources/llvm-project/clang/test/SemaHipStdPar/device-can-call-host.cpp`
HIPStdPar semantic test showing device-side code may call implicitly host/unannotated functions under `--hipstdpar`. It covers destructors, member functions, operators, conversions, templates, explicit destructor calls, and specialized member templates. This is toolchain-policy coverage for host/device annotation interpretation, not algorithm correctness.

## `sources/llvm-project/clang/test/SemaObjC/Inputs/arc-system-header.h`
ObjC ARC system-header helper containing casts, fields, structs, and properties that would otherwise provoke ownership diagnostics. Its purpose is to supply “system header” context for ARC tests so warning suppression/compat paths can be verified. Risk: many constructs are intentionally unsafe-looking.

## `sources/llvm-project/clang/test/SemaObjC/Inputs/empty.h`
Minimal placeholder header defining `struct S { int x; };`. It exists only as a harmless include dependency for other tests.

## `sources/llvm-project/clang/test/SemaObjC/Inputs/non-trivial-c-union.h`
System-header input for ObjC ownership-qualified C unions. `U0_SystemHeader` demonstrates backwards-compatible handling of implicit ownership in system headers; `U1_SystemHeader` intentionally carries expected notes for non-trivial copy/destruct members. Integration role is ownership semantics in imported/system C unions.

## `sources/llvm-project/clang/test/SemaObjC/format-strings-system.h`
System-header macro scaffolding for ObjC format-string tests. `NSLocalizedString` and `NSAssert` let callers verify that system macros and format wrappers do not produce unwanted user-facing diagnostics.

## `sources/llvm-project/clang/test/SemaObjC/nonnull.h`
Tiny macro header: `NONNULL_ATTR` expands to `__attribute__((nonnull))`. It is only a convenience dependency for nullability/nonnull tests.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/arc-system-header.h`
ObjC++ ARC system-header helper with an Objective-C ivar union mixing an object pointer and `void *`. Integration role is ARC/system-header interaction in C++ mode, especially around ownership in nested anonymous aggregates.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-completeness-cferror.h`
ObjC++ nullability-completeness input using `#pragma clang assume_nonnull` with a bridged `CFErrorRef` typedef and an out-parameter `func1(CFErrorRef *error)`. It targets how bridge attributes and assumed nonnull affect pointer completeness diagnostics.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-1.h`
Top-level nullability consistency input for raw pointers, member pointers, inline definitions, and templated typedef layering, plus inclusion of the next companion header. The key study point is declarator-level completeness: use sites like `int *other = ptr;` should not retrigger warnings.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-2.h`
Companion nullability file covering block pointers, split-line `id *` declarations, explicit property/method nullability, and class-extension properties. It broadens the declarator syntax surface without adding new runtime semantics.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-3.h`
Single nested-pointer case where `int *_Nonnull *` leaves the outer pointer unqualified. Its job is precise warning placement for double declarators.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-4.h`
Mirror of the prior file: `int * * _Nonnull` leaves the inner pointer unqualified instead. Together with file 3 it pins down declarator binding rules.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-5.h`
Tests macro-based suppression of `-Wnullability-completeness` via `_Pragma` around a type token. `SUPPRESS_NULLABILITY_WARNING(Type)` is the important symbol; the file proves suppression is local and normal warnings resume afterward.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-6.h`
Assume-nonnull-region input with file-scope pointers, `void **`, and weak properties with and without explicit `null_unspecified`. It checks that both pointer layers can still require annotation even inside an assumed-nonnull region.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-7.h`
Framework-style header using `NS_ASSUME_NONNULL_BEGIN/END`, unavailable methods/properties, and subclass initializers. Main study note: some declarations like `instancetype` returns and pointer parameters still require explicit nullability even under assumed nonnull, so this file stresses completeness rules in realistic headers.

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-8.h`
Tests nullability carried through typedefs (`mynonnull`) and how CF ownership attributes interact with pointer declarators and typedef’d pointer types. The interesting risk is outer-pointer completeness: typedef nullability does not automatically satisfy every enclosing pointer level.


