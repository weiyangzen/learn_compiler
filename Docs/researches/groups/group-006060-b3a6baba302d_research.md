## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety.cpp`
Exercises `-Wlifetime-safety` in function-local mode and TU-analysis mode (`-flifetime-safety-inference`, `-fexperimental-lifetime-safety-tu-analysis`), plus an exceptions-enabled run. The core model is `[[gsl::Owner]] MyObj` / `MyTrivialObj`, `[[gsl::Pointer]] View`, and extensive `[[clang::lifetimebound]]` propagation through functions, ctors, conversion ops, iterators, pointer layers, lambdas, `new` / `delete`, placement new, range-for, callable wrappers, and field-origin tracking. Integration-wise this is a broad regression suite for Clang’s origin/loan analysis; risks are explicitly documented via many `FIXME` false positives / false negatives, especially around double pointers, `make_unique`, structured bindings, user-defined copy behavior, placement-new overwrites, and lambda/callable inner-origin tracking.

## `sources/llvm-project/clang/test/Sema/warn-literal-range.c`
Verifies range diagnostics for floating literals under C99 on `x86_64-unknown-linux-gnu`. It covers decimal and hexadecimal constants for `float`, `double`, and `long double`, checking exact underflow / overflow messages against target-specific min/max values. This is a pure semantic-warning regression test; portability risk is target ABI dependence for `long double` bounds.

## `sources/llvm-project/clang/test/Sema/warn-logical-not-compare.c`
Tests `-Wlogical-not-parentheses` and parseable fix-its for suspicious `!lhs == rhs` / `!lhs < rhs` patterns. Important coverage includes all comparison operators, function calls, enums, macro-wrapped expressions, and `CHECK` assertions for both “wrap comparison” and “wrap lhs” fix-its. Its integration role is validating diagnostic wording and fix-it ranges; a study note is that macro-expanded cases intentionally suppress incomplete fix-its.

## `sources/llvm-project/clang/test/Sema/warn-main-return-type.c`
Checks that non-`int` definitions of `main` produce warnings plus fix-its, while also triggering redefinition/conflicting-type errors because a canonical `int main(void)` is declared first. It covers plain scalar returns, qualified returns, typedef’d function-pointer returns, and function-returning-function-pointer syntax. Integration role is diagnostic/fix-it quality around special-cased `main`; note the TODO about missing qualifier source locations for better replacement spans.

## `sources/llvm-project/clang/test/Sema/warn-main-returns-bool-literal.cpp`
C++11 test for `-Wmain` warning on returning a bool literal from `main`. It distinguishes literal `true` from `bool` variables and from unrelated invalid redefinitions. The file is narrowly about `return true;` diagnostics, not general `main` return typing.

## `sources/llvm-project/clang/test/Sema/warn-main.c`
Exercises special rules for `main`: not `static`, not `inline`, not `_Noreturn`, and not variadic. `CHECK` lines validate removal fix-its for forbidden specifiers, and one case also demonstrates the normal “noreturn should not return” warning. This is a policy/regression test for semantic restrictions on the program entry point.

## `sources/llvm-project/clang/test/Sema/warn-memset-bad-sizeof.c`
Minimal no-diagnostic regression for `memset(dstptr, 0, sizeof(s))` where `dstptr` is an `__auto_type` alias to `&s`. Purpose is to ensure the “bad sizeof” heuristic does not misfire through `__auto_type`. Integration-wise it protects analyzer precision for destination-size matching.

## `sources/llvm-project/clang/test/Sema/warn-missing-braces.c`
Single-case test for `-Wmissing-braces` on a 2D array initializer written as a flat list. Expected behavior is two brace-suggestion warnings, matching nested aggregate structure. This is a focused syntax-warning regression.

## `sources/llvm-project/clang/test/Sema/warn-missing-prototypes.c`
Tests `-Wmissing-prototypes` plus some `-Wdocumentation` interactions and parseable fix-its. It distinguishes proper prototypes from K&R-style/non-prototype declarations, local declarations that should not count, `extern` definitions, and insertion of `static` when a global definition lacks a prior prototype. Study notes: fix-it placement is stressed by qualifiers, comments, spacing, macros (`MY_CONST`), and zero-parameter functions that should become `void`.

## `sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations-register.c`
No-diagnostic regression for `-Wmissing-variable-declarations` on a register variable bound to `asm("rsp")`. Purpose is to ensure special low-level declarations are exempt. Integration role is guarding against false positives in target-/ABI-specific code.

## `sources/llvm-project/clang/test/Sema/warn-missing-variable-declarations.c`
Checks `-Wmissing-variable-declarations` on file-scope non-`static` variables lacking prior `extern` declarations. It covers plain vars, initialized redeclarations, anonymous-struct objects, and a valid `extern`-before-definition path. The warning model mirrors missing-prototype behavior but for globals, with notes suggesting `static`.

## `sources/llvm-project/clang/test/Sema/warn-mixed-decls.c`
Validates C89/C99/C11 behavior for declarations after statements under `-pedantic` or `-Wdeclaration-after-statement`. The same source is run under multiple language modes to ensure the warning text switches between “C99 extension” and “incompatible with standards before C99”. Integration role is standards-sensitive warning gating.

## `sources/llvm-project/clang/test/Sema/warn-nontrivial-struct-memaccess-ptrauth.c`
Targets AArch64/arm64 pointer-authentication configurations and checks that authenticated-pointer fields make structs non-trivial for raw memory ops. Key symbols are `AQ` / `IQ` `__ptrauth(...)` qualifiers and nested structs whose copy-triviality differs between C and C++ diagnostics. Integration role is ABI/tooling-sensitive warning coverage for `memset`/`bzero`/`memcpy`/`memmove`; risk is target dependence and language-mode differences.

## `sources/llvm-project/clang/test/Sema/warn-null.c`
Regression for warning when non-pointer expressions that constant-fold to zero are used as null pointer constants. Cases include `'\0'`, arithmetic like `1 - 1`, and a macro expanding to integer zero. Purpose is to catch suspicious integer-to-pointer null usage beyond literal `0`.

## `sources/llvm-project/clang/test/Sema/warn-nullchar-nullptr.c`
Checks warnings for comparing pointers to null character constants under `-Wall` in C11. It covers character literals of multiple widths, casts, typedefs, `==` and `!=`, and changes suggestion text depending on whether `NULL` is defined. Comparison operators like `>` are intentionally not warned on here.

## `sources/llvm-project/clang/test/Sema/warn-outof-range-assign-enum.c`
Exercises `-Wassign-enum` for integer constants outside the set of declared enumerators. It covers globals, locals, returns, pointer assignments, arithmetic updates, negative values, and out-of-order enumerator ranges. Explicit casts are the important suppression mechanism under test.

## `sources/llvm-project/clang/test/Sema/warn-overlap.c`
Tests `-Wtautological-overlap-compare` across integer, enum, char, float, and double comparisons. It distinguishes always-true overlap (`x > 2 || x < 3`) from always-false non-overlap (`x > 2 && x < 1`), and verifies suppression for mismatched compared entities or types. Integration role is expression-range reasoning; edge notes include unsigned cases delegated to other tautological warnings and `+0.0` / `-0.0` exceptions.

## `sources/llvm-project/clang/test/Sema/warn-printf-insufficient-data-args.c`
Very small toggle test for format-argument-count diagnostics. One run expects `%i %i` with one integer argument to warn; another disables that warning class and expects silence. This primarily validates warning-option plumbing.

## `sources/llvm-project/clang/test/Sema/warn-shadow-intrinsics.c`
Ensures macros from `<emmintrin.h>` do not spuriously trigger `-Wshadow` in freestanding SSE code. The only function uses `_mm_setzero_si128`, `_mm_srli_si128`, `_mm_add_epi64`, and `_mm_slli_si128`. Integration role is preventing noise from intrinsic macro internals.

## `sources/llvm-project/clang/test/Sema/warn-shadow.c`
Broad `-Wshadow` coverage for globals, locals, block scopes, block parameters, enum constants, externs, and static locals. It also checks non-warning cases like function declarations and builtin-like names, and includes hard errors for conflicting static/non-static redeclarations. This is the main semantic-shadowing regression suite rather than a fix-it test.

## `sources/llvm-project/clang/test/Sema/warn-shift-negative.c`
Single-case regression for `-Wshift-count-negative`: shifting by a constant `-1`. Purpose is simple constant-evaluation warning coverage. No broader control-flow or fix-it behavior is involved.

## `sources/llvm-project/clang/test/Sema/warn-sizeof-array-decay.c`
Tests warnings when `sizeof` is applied to pointer arithmetic on arrays and would yield pointer size instead of array size. It covers `+`, `-`, variable offsets, comma expressions, and a non-warning ptrdiff-style subtraction between arrays. This guards the array-to-pointer decay heuristic in `sizeof` diagnostics.

## `sources/llvm-project/clang/test/Sema/warn-sizeof-arrayarg.c`
Checks `sizeof` on array function parameters, including typedef’d array parameters and heavily parenthesized forms. Notes point back to the original parameter declaration site. Local real arrays and `sizeof(type)` are the control cases that should not warn.

## `sources/llvm-project/clang/test/Sema/warn-strict-prototypes.c`
Large C-mode regression for `-Wstrict-prototypes`, including declarations, definitions, typedef’d function types, function pointers, casts, K&R definitions, attributes, and C23-specific wording. `CHECK` lines validate fix-its that insert `void` into empty parameter lists. Study note: this suite is as much about standards-evolution diagnostics as about classic prototype hygiene.

## `sources/llvm-project/clang/test/Sema/warn-strict-prototypes.cpp`
Confirms the C-only strict-prototype warning does not fire in C++. It includes both declarations and definitions with empty and explicit `void` parameter lists. This is purely a language-mode gating check.

## `sources/llvm-project/clang/test/Sema/warn-string-conversion.c`
Tests `-Wstring-conversion` for string literals used as truthy conditions. It exempts common assert-style `0 && "msg"` patterns while still warning on `0 || "foo"` or bare `"foo"` in control flow and ternaries. Integration role is balancing bug-finding with idiomatic assertion suppression.

## `sources/llvm-project/clang/test/Sema/warn-stringcompare.c`
Checks warnings for direct comparison against string literals in C and C++, including macro-expanded literals. C++ adds array-comparison warnings, and C++26 upgrades them to errors; the Clang string-comparison warning remains layered on top. This is both a portability and language-standard transition test.

## `sources/llvm-project/clang/test/Sema/warn-strlcpycat-size.c`
Exercises `-Wstrlcpy-strlcat-size` heuristics for mistakenly passing source size instead of destination size. It covers globals, struct fields, pointer indirections, pointer-offset destinations, flexible arrays, size-1 arrays, and VLAs. Important integration detail is fix-it generation only when the destination size is knowable and sensible.

## `sources/llvm-project/clang/test/Sema/warn-strncat-size.c`
Companion test for `-Wstrncat-size`, focusing on wrong-size and overflow-prone `n` arguments. It validates both builtins and library declarations, distinguishes “size of source” warnings from “too large for destination” warnings, and checks flexible-array / VLA handling. Study note: recommended fix-it text consistently points to “free space minus terminating null byte”.

## `sources/llvm-project/clang/test/Sema/warn-tautological-compare.c`
Tests always-true / always-false diagnostics for array and address expressions compared to null or used in boolean contexts. It covers arrays, member arrays, string literals, `&pointer`, macros, and conditional operators. Integration role is nullness reasoning for lvalue-to-pointer decay and address-of expressions.

## `sources/llvm-project/clang/test/Sema/warn-tentative-defn-compat.c`
Checks C tentative definitions that are valid in C but incompatible with C++ redefinition rules. Multiple runs distinguish warning behavior under `-Wtentative-definition-compat` / `-Wc++-compat` from hard C++ errors. This is a language-compatibility regression around duplicate declarations and definitions.

## `sources/llvm-project/clang/test/Sema/warn-thread-safety-analysis.c`
Major regression suite for Clang’s thread-safety attributes in C, including guarded variables, pointer guarding, lock ordering, scoped cleanup unlocks, reentrant capabilities, late-parsed attributes, and function-pointer members with lock annotations. Key symbols are the attribute macros (`GUARDED_BY`, `EXCLUSIVE_LOCK_FUNCTION`, `LOCKS_EXCLUDED`, etc.), `Mutex` / `Foo` / `FPOps`, and many expected warnings around missing locks, wrong unlock modes, and order inversion. Risks/study notes: this file exercises deep attribute parsing and alias modeling, including cleanup-based unlocks and dependent expressions that are easy places for analyzer regressions.

## `sources/llvm-project/clang/test/Sema/warn-type-safety-mpi-hdf5.c`
Mocks MPI and HDF5 APIs to test `pointer_with_type_tag` / `type_tag_for_datatype` across predefined datatypes, user-defined datatypes, layout-compatible structs/unions, null-only tags, and signedness-sensitive `char` handling. It supports both OpenMPI-style pointer datatypes and MPICH-style integer datatypes via preprocessor branches. Integration role is end-to-end type-tag semantic checking against real-ish ABI conventions; risk is that these diagnostics depend on detailed attribute propagation and target `char` signedness.

## `sources/llvm-project/clang/test/Sema/warn-type-safety.c`
Validates front-end parsing and semantic constraints for the type-safety attributes themselves. It checks wrong arity, out-of-bounds parameter indices, non-constant arguments, non-pointer targets, wrong declaration kinds, tag-kind mismatches, null-pointer exemptions, typedef’d `char` compatibility, `argument_with_type_tag`, and 64-bit magic tag values. This is the attribute contract test beneath the MPI/HDF5-style integration tests.

## `sources/llvm-project/clang/test/Sema/warn-type-safety.cpp`
C++11 counterpart for type-tag safety, mainly around member functions with implicit `this`, template-dependent attribute arguments, `nullptr`, and user-defined pointer conversions. It also checks that `type_tag_for_datatype` initializers must be integral constant expressions. Integration role is ensuring the C attribute machinery survives C++ method indexing and overload contexts.

## `sources/llvm-project/clang/test/Sema/warn-uninitialized-statement-expression.c`
Tests `-Wuninitialized` inside GNU statement expressions and comma expressions used during self-initialization. It covers scalars, structs, nested statement expressions, and pointer self-use. Study note: the file also records a known missed warning for member access from an uninitialized aggregate.

## `sources/llvm-project/clang/test/Sema/warn-unreachable-fallthrough.c`
Small C2x test ensuring `[[fallthrough]]` in unreachable code is diagnosed both as unreachable and specifically as an invalid fallthrough annotation placement. Multiple runs verify interaction between `-Wunreachable-code` and `-Wunreachable-code-fallthrough`. This is a targeted attribute/control-flow regression.

## `sources/llvm-project/clang/test/Sema/warn-unreachable-file-scope.c`
Checks compile-time evaluation warnings arising in dead or live branches of file-scope and local initializers. Cases include narrowing through constant-condition ternaries, invalid shifts in chosen branches, and comma-operator side effects. Integration role is constant-folding plus reachability in initializers, not statement-level CFG unreachable analysis.

## `sources/llvm-project/clang/test/Sema/warn-unreachable-ms.c`
Windows/MS-extension CFG test for unreachable code inside `__try` / `__except` with `__leave`. It covers nested handlers, empty handlers, and ensuring filter expressions themselves are not marked unreachable. This is target/extension-specific control-flow coverage.

## `sources/llvm-project/clang/test/Sema/warn-unreachable.c`
Primary unreachable-code regression suite under `-Wunreachable-code-aggressive`. It spans gotos, switches, `noreturn` calls, macros, dead branches from constants/configuration, loop idioms, covered switches, diagnostic subgroup suppression, fix-it insertion for explicitly-dead parentheses, and builtin terminators like `__builtin_unreachable` / `__builtin_assume(0)`. Risks/study notes: this file is sensitive to CFG precision and warning de-duplication, and its `CHECK` lines validate exact silencing fix-it placement.

## `sources/llvm-project/clang/test/Sema/warn-unreachable_crash.cpp`
Regression against crashes in unreachable-code analysis on `__fp16` and `_Float16` comparisons. The expected output is mainly “no crash” plus one unreachable branch warning in each function. Integration role is robustness of constant-range reasoning over half-precision types.

## `sources/llvm-project/clang/test/Sema/warn-unsequenced.c`
Comprehensive C11 test for unsequenced modification/access warnings. It covers arithmetic, assignment, function arguments, logical operators, conditionals, comma operators, aggregates, builtins, `_Generic`, `sizeof`, `_Alignof`, and a deliberate unreachable `if (0)` suppression case. This is the core sequencing UB regression suite; note a documented FIXME false positive with duplicated side effects under `&&` / `!`.

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-parameters.c`
Checks `-Wunused-but-set-parameter` on ordinary functions, blocks, structs passed by value, and increment/decrement forms. `__attribute__((unused))` suppresses the warning as expected. Integration role is parameter write-only-use tracking.

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.c`
Exercises file-scope `static` / internal-linkage globals that are assigned but never meaningfully used, with an option to disable global warnings. It covers header-defined statics, cross-function reads/writes, volatile behavior, structs, pointers, function pointers, null checks, and address-taken exemptions. This is the C-side dataflow test for “set but not used” on globals.

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.cpp`
C++17 version of the previous test, adding `thread_local`, named and anonymous namespaces, internal-linkage static data members, and attribute suppression via `[[maybe_unused]]` / `__attribute__((unused))`. It distinguishes internal-linkage members that should warn from external-linkage class statics that should not. Integration role is linkage-sensitive unused-write analysis in C++.

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-variables.c`
Tests local-variable “set but not used” warnings, including structs, loops, volatile objects, cleanup-attributed variables, block captures, and increment/decrement-only writes. It also preserves GCC-like behavior for assignments used as subexpressions and for `sizeof(x)` counting as use. This is the local-scope counterpart to the static-global suites.

## `sources/llvm-project/clang/test/Sema/warn-unused-function.c`
Covers `-Wunused-function`, `-Wunneeded-internal-declaration`, and used/unused attributes. Important cases include static functions only referenced in unevaluated contexts, forward declarations later defined with differing linkage forms, constructor/destructor attributes, function-pointer passing, recursive unused functions, and cleanup callbacks. Integration role is emission-eligibility and reachability of internal declarations.

## `sources/llvm-project/clang/test/Sema/warn-unused-label.c`
Simple label-usage regression. It distinguishes a genuinely unused label, an explicitly `unused`-annotated label, and misuse of `noreturn` on a label. This test is mostly about attribute acceptance and basic control-flow reference tracking.

## `sources/llvm-project/clang/test/Sema/warn-unused-parameters.c`
Checks plain `-Wunused-parameter` behavior and ensures only the unsuppressed `y` parameters warn in a function and a block. Additional runs under `-Wunused`, `-Weverything`, and `-Wno-unused` verify diagnostic counts. Integration role is warning-group composition rather than semantic corner cases.

## `sources/llvm-project/clang/test/Sema/warn-unused-value.c`
Broad suite for unused-expression diagnostics: comma operator left operands, bare lvalues, casts, dereferences, labels, conditional expressions used only for effects, and unevaluated contexts with side effects (`sizeof`, `_Generic`, `_Alignof`). It intentionally preserves cases where assignments within `&&` / `||` are meaningful and should not warn. Study note: this file also checks VLA side-effect exceptions and macro-driven generic selection behavior.

## `sources/llvm-project/clang/test/Sema/warn-unused-variables-werror.c`
Minimal escalation test showing `-Wunused-variable` becomes errors under `-Werror`. Two unused locals in one function must both error. Pure warning-policy coverage.

## `sources/llvm-project/clang/test/Sema/warn-unused-variables.c`
Basic local unused-variable regression with attributes, `sizeof` use, cleanup attributes, and block expressions. It also protects against bogus unused warnings when parsing already-failing expressions (`Y` undeclared). This is a smaller foundational test beneath the larger unused-value and unused-but-set suites.

## `sources/llvm-project/clang/test/Sema/warn-variable-not-needed.c`
No-diagnostic regression ensuring an internal variable referenced through an `extern` declaration is considered needed. The same `static int a;` is declared before and after `bar()`, which reads it. This guards against over-eager internal-declaration pruning.

## `sources/llvm-project/clang/test/Sema/warn-vla.c`
Small standards warning test for `-Wvla` across a local VLA, a VLA parameter, and a VLA in a prototype. Runs in both C99 and C89 confirm the warning is tied to VLA usage, not just non-C99 mode. No fix-it behavior is involved.

## `sources/llvm-project/clang/test/Sema/warn-write-strings.c`
Checks `-fconst-strings` warning when initializing `char *` from a string literal, while keeping a `wchar_t *` write example as a non-warning. Purpose is qualifier-discard diagnostics for string literals. Integration role is narrow and front-end-only.

## `sources/llvm-project/clang/test/Sema/wasm-funcref-crash.c`
WebAssembly reference-types regression ensuring misuse of `__funcref` on non-function-pointer types emits semantic errors instead of crashing. It covers parameters, typedefs, globals, locals, and pointers-to-non-function types. Integration role is parser/Sema robustness for wasm-specific type attributes.

## `sources/llvm-project/clang/test/Sema/wasm-funcref-table.c`
Tests WebAssembly table declaration restrictions for `__funcref` arrays. Only zero-length static tables are accepted; non-zero length, non-static storage, and subscripting are rejected. This is ABI/toolchain-facing validation of current wasm table modeling.

## `sources/llvm-project/clang/test/Sema/wasm-refs-and-table-ped.c`
Pedantic-mode smoke test that a zero-length static `__externref_t` table is accepted on wasm reference-types targets. Its role is to ensure pedantic mode does not reject the supported wasm extension. Very small compatibility regression.
