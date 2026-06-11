## `sources/llvm-project/clang/test/Sema/string-concat.c`
- Purpose: regression test for `-Wstring-concatenation`, mainly to catch missing commas between adjacent string literals in array initializers.
- Important symbols/configuration: `missing_comma*` cases cover plain, `wchar_t`, and C++11 `u8` literals; `macro_test*` and `SUPPRESS` cover macro suppression; `extra_parens_to_suppress_warning` documents the explicit escape hatch.
- Dependencies/integration: runs in both C and C++ via `%clang_cc1 ... -verify`; exercises Sema’s warning heuristic over aggregate initialization, literal adjacency, macro expansion, and deliberate concatenation.
- Risks/study notes: diagnostics are intentionally heuristic and formatting-sensitive; this file records current non-warning cases for macros, full-initializer concatenation, struct members, and parenthesized literals.

## `sources/llvm-project/clang/test/Sema/string-init.c`
- Purpose: verifies which string literal kinds may initialize arrays of `char`, `wchar_t`, `char16_t`, `char32_t`, `int`, and `long`.
- Important symbols/configuration: target-fixed typedefs for `wchar_t`, `char16_t`, `char32_t`; functions `f` and `g` enumerate accepted vs rejected initializations and expected diagnostic wording.
- Dependencies/integration: pinned to `-std=c11` and `-triple x86_64-pc-linux` so element widths match comments; exercises array initialization type checking.
- Risks/study notes: this is diagnostic-text sensitive and target-width dependent; the `int e5[] = L"a";` acceptance captures the target-specific “same underlying type as `wchar_t`” behavior.

## `sources/llvm-project/clang/test/Sema/string-plus-char.c`
- Purpose: checks the warning for expressions like `ptr + 'c'`, which users may mistakenly think append a character to a string.
- Important symbols/configuration: `foo` and `f` cover member access, local pointers, arrays, and reversed operand order (`'c' + str`); plain variable-char addition is kept as a no-warning control.
- Dependencies/integration: `%clang_cc1 -verify`; exercises pointer arithmetic diagnostics and the associated note suggesting array indexing.
- Risks/study notes: the warning is pattern-based, so this test preserves which syntactic forms are diagnosed and which ordinary pointer arithmetic cases are not.

## `sources/llvm-project/clang/test/Sema/struct-cast.c`
- Purpose: minimal regression ensuring assignment from a function-returned struct cast does not diagnose.
- Important symbols/configuration: `foo()` returns `struct S const`; `tmp = (struct S)foo();` is the key expression.
- Dependencies/integration: run twice, including `-fexperimental-new-constant-interpreter`; verifies both semantic paths stay silent.
- Risks/study notes: tiny file, but useful as an assertion/regression guard against earlier crashes or bogus incompatibility diagnostics.

## `sources/llvm-project/clang/test/Sema/struct-compat.c`
- Purpose: tests C struct compatibility rules across scopes and anonymous struct redeclarations.
- Important symbols/configuration: repeated `extern struct {int a;} x` should fail; inner `struct x {int a;}` inside `a()` is incompatible with outer forward declaration; local `struct x {char x;}` in `b()` is incompatible with global `struct x {int a;}`.
- Dependencies/integration: `%clang_cc1 -pedantic -verify`; exercises redeclaration logic and C99 scope-based tag compatibility.
- Risks/study notes: relies on distinct-scope tag semantics that are easy to mis-handle in AST/type comparison code.

## `sources/llvm-project/clang/test/Sema/struct-decl.c`
- Purpose: broad regression file for struct declarations, duplicate members, nested tags, flexible array member placement, and invalid declaration specifiers on tag definitions.
- Important symbols/configuration: `struct foo` uses null-pointer member-address folding in array bounds; `struct datatag` / `FollowedBy*` / `InAnonymous*` cover flexible-array-containing members not at end; `hiding_*` checks value vs tag namespace interactions.
- Dependencies/integration: `%clang_cc1 -verify`; exercises constant folding, GNU extension warnings, duplicate member detection, and ignored specifier diagnostics.
- Risks/study notes: highly diagnostic-text dependent; many cases are ABI/layout-adjacent because flexible array placement and anonymous aggregates affect record layout rules.

## `sources/llvm-project/clang/test/Sema/struct-packed-align.c`
- Purpose: validates record/union size and alignment computation for `packed`, `aligned`, flexible arrays, bit-fields, and platform-specific ABI exceptions.
- Important symbols/configuration: `extern int x[cond ? 1 : -1]` assertions encode expected `sizeof` / `__alignof`; `packed_chars` captures old GCC/Clang packed-char-bitfield compatibility behavior; `_WIN32`, `__SCE__`, `_AIX`, `__s390x__`, ARM-state branches document target splits.
- Dependencies/integration: multiple target triples, including Windows and PS4/PS5; this is layout/ABI coverage rather than just diagnostics.
- Risks/study notes: fragile to ABI changes; if target layout rules or compatibility shims move, many assertions shift at once.

## `sources/llvm-project/clang/test/Sema/sugar-common-types.c`
- Purpose: checks “common type” computation in conditional expressions preserves/diagnoses through typedef sugar.
- Important symbols/configuration: `B1..B6` base typedef families cover scalar, `void`, struct, pointer, `__bf16`, and SVE builtin vector types; errors intentionally mention the desugared base type (`B*`).
- Dependencies/integration: `-triple aarch64 -target-feature +bf16 +sve`; exercises type-sugar retention in diagnostics for conditional operator merging.
- Risks/study notes: target-feature gated builtins make this file architecture-specific; its value is mostly in diagnostic quality, not acceptance behavior.

## `sources/llvm-project/clang/test/Sema/suppress-deprecated.c`
- Purpose: proves `-Wno-deprecated-declarations` fully suppresses use-site diagnostics for deprecated entities.
- Important symbols/configuration: only `OldFunction()` with `__attribute__((deprecated))` and one call site.
- Dependencies/integration: `%clang_cc1 -Wno-deprecated-declarations -verify`; pure warning-suppression check.
- Risks/study notes: small but important for option plumbing; any leaked diagnostic here means warning-group filtering regressed.

## `sources/llvm-project/clang/test/Sema/suspicious-pragma-pack.c`
- Purpose: validates `-Wpragma-pack` and `-Wpragma-pack-suspicious-include` around include-time pack-state changes.
- Important symbols/configuration: compile-time macro matrix (`SAFE`, `PUSH_HERE`, `PUSH_SET_HERE`, `RESET_HERE`, `WARN_MODIFIED_HEADER`, etc.) drives expected notes/warnings; includes `pragma-pack1.h`.
- Dependencies/integration: repeated `%clang_cc1` invocations on Darwin i686; covers pragma stack state tracking across includes.
- Risks/study notes: integration-heavy and include-order sensitive; useful for understanding how Clang records pack state transitions and reports header-caused divergence.

## `sources/llvm-project/clang/test/Sema/swift-call-conv.c`
- Purpose: verifies target gating for `__swiftcall__` and `__swiftasynccall__`.
- Important symbols/configuration: `__has_extension(swiftcc)` / `swiftasynccc` branches switch between no-diagnostics and unsupported-target warnings for `f` and `g`.
- Dependencies/integration: multiple Windows targets plus unsupported `riscv32`; exercises attribute support queries and calling-convention validation.
- Risks/study notes: this is mostly feature-matrix coverage; if a target gains or loses support, expected branches must be updated.

## `sources/llvm-project/clang/test/Sema/switch-1.c`
- Purpose: checks constant-expression overflow handling in `case` labels across C and pre/post-C++11 modes.
- Important symbols/configuration: `f` contains overflowing `case` expressions with mode-specific expected warning vs error/note pairs; globals `l`, `l2`, `l3` cover integer constant folding outside `switch`.
- Dependencies/integration: same source compiled as C and C++98/C++11; exercises language-mode differences in constant-expression rules and overflow diagnostics.
- Risks/study notes: wording depends on the constant evaluator and pretty-printer; useful for seeing where Clang moved from overflow warnings to hard non-constant-expression errors.

## `sources/llvm-project/clang/test/Sema/switch-availability.c`
- Purpose: tests how enum availability/deprecation attributes interact with `-Wswitch` and case coverage.
- Important symbols/configuration: `SwitchOne..Four` cover unavailable, deprecated, future-introduced, and C++ `[[deprecated]]` enumerators; `NO_DEPRECATED_CASE` controls whether mentioning a deprecated case should itself warn.
- Dependencies/integration: macOS 10.12 triple with `-Wswitch -Wreturn-type`; exercises platform availability metadata in switch exhaustiveness.
- Risks/study notes: combines two warning systems; this file documents that unavailable enum values may be ignored for coverage while deprecated ones still affect missing-case analysis.

## `sources/llvm-project/clang/test/Sema/switch-default.cpp`
- Purpose: checks `-Wswitch-default` in ordinary switches, enum switches, and template instantiations.
- Important symbols/configuration: `f1`, `f2`, `check_enum`, templates `t1`/`t2`, and `main` for instantiation note coverage.
- Dependencies/integration: C++11 mode only; exercises warning emission both pre- and post-template instantiation.
- Risks/study notes: records GCC-compatible behavior that enums fully covered by explicit cases still warn if no `default` exists.

## `sources/llvm-project/clang/test/Sema/switch.c`
- Purpose: large coverage file for switch semantics: stray labels, duplicate cases, ranges, enum coverage, overflow, boolean conditions, and covered-default warnings.
- Important symbols/configuration: `foo`, `test3..test19`, `switch_on_ExtendedEnum1`, `PR11778`; many anonymous enums and range cases encode corner cases.
- Dependencies/integration: compiled with `-Wswitch-enum -Wcovered-switch-default`, and again with the experimental constant interpreter; exercises Sema plus constant-expression evaluation.
- Risks/study notes: very broad and brittle by design; good study file for Clang’s switch diagnostics policy, especially enum-case intent suppression via `static const enum` values.

## `sources/llvm-project/clang/test/Sema/sync-implicit-seq_cst.c`
- Purpose: verifies `-Watomic-implicit-seq-cst` warns on legacy `__sync_*` builtins that imply sequential consistency.
- Important symbols/configuration: each wrapper function isolates one builtin: fetch/add-family, CAS, fence, and lock primitives.
- Dependencies/integration: freestanding C11 on i686 Linux; exercises builtin classification rather than library headers.
- Risks/study notes: diagnostics are policy-driven, not semantic errors; this file encodes the exact set of builtins Clang treats as implicit seq_cst.

## `sources/llvm-project/clang/test/Sema/tautological-constant-compare.c`
- Purpose: exhaustive warning coverage for constant-range tautologies on integers, enums, bitfields, value-range-tracked expressions, and templates/C++ instantiations.
- Important symbols/configuration: `TEST` macro switches between silent and warning modes; `TFunc`, `main`, bitfield struct `A`, and many labeled comments (`#bitfield1`, `#subrange1`, etc.) anchor expected diagnostics.
- Dependencies/integration: multiple runs under different warning groups (`-Wtautological-constant-in-range-compare`, `-Wtype-limits`, `-Wextra`, `-Wall`) and in C/C++; exercises range analysis beyond simple type limits.
- Risks/study notes: intentionally documents current false negatives (`FIXME`) and range approximations; valuable for understanding how Sema’s value-range engine reasons about arithmetic expressions.

## `sources/llvm-project/clang/test/Sema/tautological-constant-enum-compare.c`
- Purpose: validates tautological comparison diagnostics for C enums under targets with signed vs unsigned default enum representation.
- Important symbols/configuration: `UNSIGNED`, `SIGNED`, `SILENCE` drive expected warning sets; `main` and `PR35009` distinguish truly tautological comparisons from ordinary enum/value comparisons that should not warn in C.
- Dependencies/integration: Linux vs Win32 triples select enum signedness behavior; warning-group combinations check both active diagnostics and suppression.
- Risks/study notes: target ABI affects core semantics here; the file is a good reference for how C enum promotion differs from C++ and from explicit fixed underlying types.

## `sources/llvm-project/clang/test/Sema/tautological-pointer-comparison.c`
- Purpose: checks warnings for obviously tautological pointer comparisons after adding a nonnegative unsigned index.
- Important symbols/configuration: positive cases compare `ptr + index` with `ptr` using `<, >, >=, <=`; negative controls use wrong predicates, signed indices, unrelated pointers, or non-pointers.
- Dependencies/integration: second run with `-fwrapv-pointer` ensures the diagnostic is suppressed there (`fwrapv-no-diagnostics`).
- Risks/study notes: this is a pointer-overflow-model-sensitive warning; the `-fwrapv-pointer` split is the important integration constraint.

## `sources/llvm-project/clang/test/Sema/tautological-unsigned-char-zero-compare.cc`
- Purpose: narrows zero-comparison tautology coverage specifically for `char`, `unsigned char`, and `signed char` in C++.
- Important symbols/configuration: `f` and `ref` compare by value and by reference; dual `verify=unsigned` / `verify=signed` runs capture target-`char` signedness effects.
- Dependencies/integration: warning groups `-Wtautological-unsigned-zero-compare` and `-Wtautological-unsigned-char-zero-compare`.
- Risks/study notes: distinguishes raw `char` from promoted expressions like `c - 4`, which must not warn.

## `sources/llvm-project/clang/test/Sema/tautological-unsigned-enum-zero-compare.c`
- Purpose: tests zero-comparison warnings for C enums whose effective representation may be unsigned.
- Important symbols/configuration: `enum A {0}` and `enum B {-1}` show contrast between clearly unsigned-looking and negative-valued enums; compare against `0` and `0U`.
- Dependencies/integration: Linux vs Win32 targets choose expected warning sets; `silence-no-diagnostics` run confirms suppression.
- Risks/study notes: subtle because C enum signedness is implementation-defined; this file documents when Clang warns based on promotion behavior, not enumerator spelling alone.

## `sources/llvm-project/clang/test/Sema/tautological-unsigned-enum-zero-compare.cpp`
- Purpose: C++ counterpart for unsigned-enum zero-compare warnings, including explicit underlying types.
- Important symbols/configuration: `enum A`, `enum B : unsigned`, `enum C : signed`, plus `crash_enum_zero_width::A`; comments note Windows fixed-underlying-type behavior.
- Dependencies/integration: C++11 mode, Linux/Win32 triples, multiple verify prefixes.
- Risks/study notes: diagnostics intentionally look odd in some promotion cases; the zero-width-enum regression guard prevents crashes in APSInt max-value handling.

## `sources/llvm-project/clang/test/Sema/tautological-unsigned-zero-compare.c`
- Purpose: checks warnings for comparisons against zero after unsigned promotions, including mixed signed/unsigned and floating cases.
- Important symbols/configuration: `TFunc` template coverage in C++; `main` covers `short`, `unsigned`, `signed int`, `float`, and `double`.
- Dependencies/integration: C and C++ runs, plus silent control runs without the warning group.
- Risks/study notes: distinguishes truly unsigned comparisons from floating-point or signed-only comparisons that must remain silent.

## `sources/llvm-project/clang/test/Sema/tentative-array-decl.c`
- Purpose: verifies the warning for a tentative array definition with incomplete bound.
- Important symbols/configuration: single declaration `int foo[];`.
- Dependencies/integration: one normal run and one with `-Wno-tentative-definition-array` to prove suppression.
- Risks/study notes: tiny option-plumbing test; important because tentative definition behavior is C-specific and warning-controlled.

## `sources/llvm-project/clang/test/Sema/tentative-decls.c`
- Purpose: broad coverage for tentative definitions, incomplete types, linkage mismatches, redefinitions, and private extern diagnostics.
- Important symbols/configuration: `struct a/b` cases, `i1..i6`, `pExtern`, `redef`, `a0/b0`, and local `extern`/`static` conflicts.
- Dependencies/integration: `%clang_cc1 -Wprivate-extern -pedantic -verify`; exercises symbol table merging and incomplete-type completion rules.
- Risks/study notes: important for file-scope declaration merging; several cases differentiate “tentative but later completed” from hard errors.

## `sources/llvm-project/clang/test/Sema/test-wunaligned-access.c`
- Purpose: exhaustive warning matrix for `-Wunaligned-access` in C when packed or pragmatically packed outer records contain less-aligned inner records.
- Important symbols/configuration: many `T*`, `U*`, `A*` structs across six sets; uses `__attribute__((packed))`, `aligned`, and `#pragma pack(push, N)` combinations.
- Dependencies/integration: ARMv7 target with `-emit-llvm` to force layout; warning depends on target alignment rules and actual record layout.
- Risks/study notes: ABI/layout sensitive and intentionally exhaustive; use it to study exactly when Clang blames the outer field vs the nested record type.

## `sources/llvm-project/clang/test/Sema/test-wunaligned-access.cpp`
- Purpose: C++ variant of unaligned-access warning coverage, with a smaller matrix focused on class-name syntax and nested aggregate cases.
- Important symbols/configuration: `T1..T3`, `U1..U24`, `A1..A9`; distinguishes packed-packed, packed-unpacked, pragma-packed, and nested-aggregate scenarios.
- Dependencies/integration: same ARMv7 + `-emit-llvm` setup as the C test.
- Risks/study notes: useful to compare with the C version to see which cases depend on language syntax vs shared record-layout logic.

## `sources/llvm-project/clang/test/Sema/text-diag.c`
- Purpose: simple parser/diagnostic smoke test for multiline escaped string literals.
- Important symbols/configuration: `foo` initialized from a backslash-newline continued string literal.
- Dependencies/integration: plain `%clang_cc1 -fsyntax-only`; no expected diagnostics.
- Risks/study notes: mostly protects lexer/source-location handling for continued literals.

## `sources/llvm-project/clang/test/Sema/thread-specifier.c`
- Purpose: comprehensive validation of `__thread`, `_Thread_local`, and `thread_local` spelling/placement rules across C, C11, GNU, and C++ modes.
- Important symbols/configuration: globals `t1..t18`, local cases in `f`, constant-expression/initializer checks for `thread_int`, `non_const_init`, and C++ object lifetime tests with `S` / `HasCtor`.
- Dependencies/integration: many `%clang_cc1` runs with macros redefining `__thread` to `_Thread_local` or `thread_local`; exercises storage duration, linkage consistency, and initialization rules.
- Risks/study notes: highly mode-specific; good study file for the semantic split between GNU TLS spelling and standard thread-local storage.

## `sources/llvm-project/clang/test/Sema/thread_local.c`
- Purpose: verifies C23 treats `thread_local` and `_Thread_local` as synonyms and still requires block-scope instances to be `static` or `extern`.
- Important symbols/configuration: `func` covers invalid local TLS, valid `static`/`extern` locals, and redeclaration compatibility for global `a`.
- Dependencies/integration: `-std=c23`; unsupported on z/OS.
- Risks/study notes: small but forward-looking standard conformance test, especially around declaration specifier synonym handling.

## `sources/llvm-project/clang/test/Sema/tls.c`
- Purpose: target-support matrix test for plain `__thread`.
- Important symbols/configuration: only `__thread int x;`; behavior is entirely in the RUN lines.
- Dependencies/integration: Linux, Darwin pre/post-10.7, Windows, OpenBSD, and Haiku triples.
- Risks/study notes: pure target-capability coverage; if TLS availability tables change, this is where failures show first.

## `sources/llvm-project/clang/test/Sema/tls_alignment.cpp`
- Purpose: checks PS4-specific restriction that TLS variables may not exceed 32-byte alignment, including dependent/template cases.
- Important symbols/configuration: aligned/non-aligned structs, typedef-based alignment, `templated_struct`, `templated_tls`, and template `S<N>` with dependent `alignas` / `aligned` uses.
- Dependencies/integration: PS4 triple, C++17; diagnostics trigger during template instantiation as well as direct declaration.
- Risks/study notes: ABI/toolchain-policy specific; also serves as a regression test for not crashing on undeduced CTAD in TLS declarations.

## `sources/llvm-project/clang/test/Sema/transparent-union-pointer.c`
- Purpose: confirms a transparent union parameter can accept one of its member pointer types without diagnostics.
- Important symbols/configuration: `__WAIT_STATUS` transparent union over `union wait*` and `int*`; `wait(&status)` is the acceptance case.
- Dependencies/integration: `%clang_cc1 -verify` with `expected-no-diagnostics`.
- Risks/study notes: minimal positive-path check for transparent-union call conversion.

## `sources/llvm-project/clang/test/Sema/transparent-union.c`
- Purpose: broad validation of transparent-union semantics, redeclarations, alignment/size restrictions, incomplete members, vector members, and call conversions.
- Important symbols/configuration: `TU`, `TU1..TU6`, `f*` redeclaration tests, `caller`, `pr15134*`, `pr30520*`; diagnostics cover both transparent-union usage and attribute invalidation.
- Dependencies/integration: `%clang_cc1 -Wgnu-flexible-array-union-member -verify`; exercises ABI-relevant first-field layout constraints.
- Risks/study notes: one of the denser attribute tests; study the “first field controls ABI compatibility” rule and when the attribute is ignored rather than hard-erroring.

## `sources/llvm-project/clang/test/Sema/transpose-memset.c`
- Purpose: tests `-Wmemset-transposed-args` for likely swapped fill-byte and size arguments in `memset`/`bzero`.
- Important symbols/configuration: macro-wrapped `memset`, `bzero`, `real_bzero`; `main` and `macros()` cover literal zero, `sizeof` expressions, macro-expanded zeros, and builtin spellings.
- Dependencies/integration: C and C++ runs; warning/note logic depends on recognizing literal `0`, `'\0'`, and suspicious `sizeof` in the value position.
- Risks/study notes: this is heuristic and macro-sensitive; the file explicitly documents when macro indirection suppresses diagnostics.

## `sources/llvm-project/clang/test/Sema/type-dependent-attrs.c`
- Purpose: ensures attribute type checking that depends on `typeof(...)` resolves correctly in C23.
- Important symbols/configuration: `open`, `close(typeof(open()) *)`, and `cleanup_attr()` with `[[gnu::cleanup(close)]]` on `int`, `auto`, and invalid `float`.
- Dependencies/integration: `-std=c23`; exercises delayed attribute validation after deducing `auto`/`typeof`.
- Risks/study notes: useful for tracking that attribute parameter type checks occur after type deduction, not on raw syntax.

## `sources/llvm-project/clang/test/Sema/type-dependent-attrs.cpp`
- Purpose: C++ counterpart for type-dependent attribute checking, here using `[[gnu::init_priority]]` with `auto` and template instantiations.
- Important symbols/configuration: namespaces `InitPriorityAttribute`, `S1/S2`, template `ST<T>`, and invalid cross-type initializations.
- Dependencies/integration: `%clang_cc1 -verify`; mostly validates that init-priority parsing coexists with normal type deduction and conversion diagnostics.
- Risks/study notes: attribute itself is not the failure source in invalid cases; this file ensures attribute presence does not mask ordinary conversion errors.

## `sources/llvm-project/clang/test/Sema/type-spec-struct-union.c`
- Purpose: tests implicit introduction/scope of `struct`/`union` tags from type specifiers, per C99 6.7.2.3.
- Important symbols/configuration: `S1` with nested anonymous union introducing `struct S2`/`S3`; `test_struct_scope_*` probe scope and incompatibility; `struct S6` and K&R-style `wizbiz_quxPoof` add related lookup coverage.
- Dependencies/integration: `%clang_cc1 -pedantic`; exercises tag scope creation and compatibility.
- Risks/study notes: comments explicitly note a known imperfect implementation for parameter-list tag scope (`struct S4`).

## `sources/llvm-project/clang/test/Sema/typecheck-binop.c`
- Purpose: validates binary-operator type checking for pointer subtraction/arithmetic and invalid logical operands.
- Important symbols/configuration: `sub1..sub5` cover incompatible pointers, incomplete types, and GNU `void*` arithmetic extensions; `logicaland1` checks rejecting `void` in `&&`.
- Dependencies/integration: `%clang_cc1 -pedantic -verify`.
- Risks/study notes: small but foundational; distinguishes GNU-extension warnings from hard errors.

## `sources/llvm-project/clang/test/Sema/typedef-prototype.c`
- Purpose: positive test that a typedef naming a function type can declare and define a function.
- Important symbols/configuration: `typedef int unary_int_func(int arg);` and `unary_int_func add_one;`.
- Dependencies/integration: no diagnostics expected.
- Risks/study notes: tiny grammar/decl merging check for typedef-based prototypes.

## `sources/llvm-project/clang/test/Sema/typedef-redef.c`
- Purpose: tests hard errors for typedef redefinition with a different type and for variable redefinition with different types.
- Important symbols/configuration: `typedef const int x;` followed by `typedef int x;`, plus `y` as `int`, `float`, `double`.
- Dependencies/integration: straight `%clang_cc1 -verify`.
- Risks/study notes: basic symbol table/type identity coverage.

## `sources/llvm-project/clang/test/Sema/typedef-retain.c`
- Purpose: checks typedef-preserved type semantics for vectors and arrays, especially const qualification through typedef layers.
- Important symbols/configuration: vector aliases `float4`, `int4`, `int4p`; array typedef `a` and `const a` alias `b`; `test1..test4` probe assignment and const-array mutation.
- Dependencies/integration: `-flax-vector-conversions=none` tightens vector compatibility.
- Risks/study notes: useful for studying where typedef sugar should not erase qualifiers or vector element types.

## `sources/llvm-project/clang/test/Sema/typedef-variable-type.c`
- Purpose: ensures variably-modified-looking typedef syntax with folded constant expressions is accepted, including identical redefinitions.
- Important symbols/configuration: `typedef int (*a)[!.0];` twice; `!.0` folds to a constant bound.
- Dependencies/integration: C99 with `-Wno-typedef-redefinition`.
- Risks/study notes: regression coverage for typedef parsing plus constant folding in array declarators.

## `sources/llvm-project/clang/test/Sema/typeof-use-deprecated.c`
- Purpose: verifies `typeof(...)` use triggers deprecation diagnostics inherited from deprecated types/entities.
- Important symbols/configuration: deprecated struct/union/enum instances `x`, `u`, `e`; deprecated typedefs `bar`, `T`; `typeof` applied at file and function scope.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: diagnostic source matters here: some warnings come from the underlying tag, some from the typedef alias.

## `sources/llvm-project/clang/test/Sema/typerep-typespec.c`
- Purpose: regression test for `_Atomic __typeof__(...)` as a type-specifier expression representation path.
- Important symbols/configuration: `_dispatch_queue_get_head` and `g` both form unused `_Atomic __typeof__` pointer expressions.
- Dependencies/integration: `REQUIRES: asserts`; the actual expected behavior is just “expression result unused”.
- Risks/study notes: likely guards an assertion or AST representation bug more than user-facing semantics.

## `sources/llvm-project/clang/test/Sema/types.c`
- Purpose: broad type-system regression file covering `restrict`, `__int128`, decimal types, vectors, weird attributes on types, and malformed null-type constructs.
- Important symbols/configuration: `T`/`S` for `restrict`, `a/b/c` for 128-bit keywords, array redeclarations `i/j`, vector-size/ext-vector tests `v1..e4`, `uchar32`, and invalid `_Atomic` / block-pointer declarations at end.
- Dependencies/integration: multiple triples, `-fblocks`, `-pedantic`; some behavior is target-width dependent.
- Risks/study notes: very mixed file; treat it as a grab bag of parser + Sema regression cases rather than a single feature narrative.

## `sources/llvm-project/clang/test/Sema/typo-correction-ambiguity.c`
- Purpose: ensures ambiguous typo situations in C do not produce misleading typo suggestions or crashes.
- Important symbols/configuration: undeclared `v_195`, `v_231`, and `g_910` uses near multiple plausible similarly named identifiers.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: this is about restraint: Clang should emit plain undeclared-identifier errors when correction candidates are ambiguous.

## `sources/llvm-project/clang/test/Sema/typo-correction-ambiguity.cpp`
- Purpose: C++ namespace version of ambiguous typo-correction tests.
- Important symbols/configuration: `AmbiguousCorrection::method_Ace()` and `MultipleCorrectionsButNotAmbiguous::PrefixType_Enum(0)` probe ambiguous vs merely absent names.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: ensures namespace/member lookup iteration does not over-suggest when several candidates are similarly plausible.

## `sources/llvm-project/clang/test/Sema/typo-correction-no-hang.c`
- Purpose: regression against hangs in typo correction on chained member expressions in C.
- Important symbols/configuration: two functions using undeclared `g_910` with valid/invalid member names.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: crash/hang prevention is the main role; diagnostics themselves are simple undeclared-identifier errors.

## `sources/llvm-project/clang/test/Sema/typo-correction-no-hang.cpp`
- Purpose: C++ counterpart for typo-correction non-hang regressions with chained member access.
- Important symbols/configuration: `rdar38642201_caller`, `Foo`, `Bar`; undeclared objects and wrong member names appear in the same chain.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: checks that multiple related lookup failures in one expression produce stable diagnostics without recursion/path explosion.

## `sources/llvm-project/clang/test/Sema/typo-correction-recursive.cpp`
- Purpose: tests recursive typo-correction behavior across member-call chains, including when some typos are fixable and others are ambiguous.
- Important symbols/configuration: `DeepClass`, `Y`, `Z`, `Scope`, `Ambiguous*`, `DeepAmbiguityHelper`, and `Dog` scenarios.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: good study file for typo-correction stopping rules: Clang should not fabricate deep corrections when earlier lookup steps are unresolved or ambiguous.

## `sources/llvm-project/clang/test/Sema/typo-correction.c`
- Purpose: broad C-only typo-correction regression file for undeclared identifiers in casts, conditionals, `_Generic`, switch cases, overloadable calls, member access chains, and nested expressions.
- Important symbols/configuration: `foobar/goobar`, `SOME_ENUM_`, `bandana`, `foo((__v2di)__x)`, `THIS_IS_AN_ERROR`, `PR40286_*`, and various `g(x, 5 ? z : 0)` patterns.
- Dependencies/integration: `%clang_cc1 -verify`; includes both typo-suggestion and “do not suggest” scenarios.
- Risks/study notes: mixed parser + typo-correction surface; many cases exist specifically because prior typo recovery crashed or produced confusing cascades.

## `sources/llvm-project/clang/test/Sema/ucn-cstring.c`
- Purpose: validates universal-character-name handling inside string literals, including encoded size and malformed escape diagnostics.
- Important symbols/configuration: `sizeof("hello \u2192 \u2603 \u2190 world")`, supplementary-plane `\U...`, and malformed `\U`, short/incomplete UCNs, and control-character UCN.
- Dependencies/integration: `%clang_cc1 -pedantic -verify`.
- Risks/study notes: lexer/encoding-sensitive; the size assertion documents UTF-8 byte-count expectations for these code points.

## `sources/llvm-project/clang/test/Sema/ucn-identifiers.c`
- Purpose: tests UCN and UTF-8 identifiers in declarations and calls, including extension spellings `\u{...}` and `\N{...}`.
- Important symbols/configuration: function `über` declared via `\u00FCber` / `\U000000FCber`; `goodCalls` and `badCalls` exercise equivalent spellings and argument diagnostics.
- Dependencies/integration: compiled as both C and C++; the bad-call diagnostics differ by language mode.
- Risks/study notes: source file intentionally contains UTF-8; useful for studying identifier normalization and alternate spelling support.

## `sources/llvm-project/clang/test/Sema/unaligned-qualifier.c`
- Purpose: checks MS extension qualifier `__unaligned` participates in type identity.
- Important symbols/configuration: redeclaring `p1` first as `int __unaligned *` then as plain `int *`.
- Dependencies/integration: `%clang_cc1 -fms-extensions -verify`.
- Risks/study notes: tiny but ABI-relevant on platforms where pointer qualifiers affect calling/data layout rules.

## `sources/llvm-project/clang/test/Sema/unary-minus-integer-impcast.c`
- Purpose: validates `-Wconversion` diagnostics around applying unary minus to unsigned integers and then implicitly converting the result.
- Important symbols/configuration: `a`, `b`, `c`, `b2`, `c2`, and mask case `-(m & 0xff)`.
- Dependencies/integration: both x86_64 and i386 Linux; some warnings are width-dependent (`long` differs by target).
- Risks/study notes: demonstrates that the warning is about the post-promotion converted value, not just the unary operator itself.

## `sources/llvm-project/clang/test/Sema/unbounded-array-bounds.c`
- Purpose: checks warnings for indexing or pointer arithmetic beyond the maximum representable element count of unbounded arrays under different address-space widths.
- Important symbols/configuration: incomplete arrays `s[]`, `ll[]`, `bq[]`, flexible-array-like `fam/fam0/fam1`, and functions `f1..f6`, `fam_ily`.
- Dependencies/integration: same source under 16-, 32-, and 64-bit targets with different `verify` prefixes.
- Risks/study notes: highly target-width dependent; these warnings are about theoretical maximum addressable elements, not actual object size.

## `sources/llvm-project/clang/test/Sema/undefined-internal-basic.c`
- Purpose: verifies when use of undefined internal-linkage functions becomes diagnosable in C.
- Important symbols/configuration: `a/b/c/d/no_err`; uses via bare expression, `_Alignof`, `_Generic`, `sizeof`, and `__typeof__`.
- Dependencies/integration: C11 with pedantic errors; comments note one current standards mismatch for `_Generic` non-selected associations.
- Risks/study notes: good study case for “ODR-like” internal linkage rules in C and for which unevaluated contexts still count as use.

## `sources/llvm-project/clang/test/Sema/undefined-internal-typeof-c23.c`
- Purpose: confirms `typeof(&f)` in C23 does not count as a problematic use of an undefined internal function.
- Important symbols/configuration: only `static int f(void);` and `typeof(&f) x;`.
- Dependencies/integration: `-std=c23 -pedantic-errors`, expected no diagnostics.
- Risks/study notes: complements the previous file with a narrow positive case.

## `sources/llvm-project/clang/test/Sema/uninit-det-order.c`
- Purpose: checks deterministic ordering of `-Wuninitialized` warnings and notes.
- Important symbols/configuration: `pr14901` uses uninitialized `b` then `c`; `FileCheck` asserts output order and source locations.
- Dependencies/integration: pipes diagnostics to `FileCheck` instead of `-verify`.
- Risks/study notes: not about whether warnings exist, but about stable emission order.

## `sources/llvm-project/clang/test/Sema/uninit-variables-riscv-vector.c`
- Purpose: ensures uninitialized-use analysis works for RISC-V vector intrinsic values.
- Important symbols/configuration: `__rvv_int32m1_t x,y,z,w,X` and `__riscv_vxor_vv_i32m1`.
- Dependencies/integration: `-target-feature +v` plus `#pragma clang riscv intrinsic vector`.
- Risks/study notes: regression coverage for non-scalar local variables and target-specific builtin types.

## `sources/llvm-project/clang/test/Sema/uninit-variables-vectors.c`
- Purpose: x86 vector/SSE analogue of uninitialized-value diagnostics.
- Important symbols/configuration: `__m128 x,y,z,w,X`, `_mm_xor_ps`, `_mm_loadu_ps`.
- Dependencies/integration: Darwin x86_64 triple, `-Wuninitialized`.
- Risks/study notes: proves vector types follow normal dataflow warnings, not special-cased away.

## `sources/llvm-project/clang/test/Sema/uninit-variables.c`
- Purpose: major coverage file for `-Wuninitialized` and `-Wconditional-uninitialized`, including blocks, loops, switches, macros, `setjmp`, compound assignment, `require_explicit_initialization`, and many regressions.
- Important symbols/configuration: dozens of `test*` functions plus structs `with_explicit_*`; comments label intentional false positives/limitations and macro cases.
- Dependencies/integration: two runs, one with `-ftrivial-auto-var-init=pattern`; exercises CFG/dataflow-based diagnostics extensively.
- Risks/study notes: this is the main study file for Clang’s uninitialized analysis heuristics, path sensitivity limits, and fix-it policy.

## `sources/llvm-project/clang/test/Sema/unknown-attributes.c`
- Purpose: verifies typo suggestions for unknown standard/GNU-style attributes in C and C++.
- Important symbols/configuration: misspellings like `gmu::deprected`, `gnu::deprected`, bare `[[deprected]]`, and `[[using gnu : deprected]]`.
- Dependencies/integration: separate C/C++ expectations because `using` attribute-namespace syntax parses differently.
- Risks/study notes: diagnostic-quality test; suggestions should be specific without misparsing attribute namespaces.

## `sources/llvm-project/clang/test/Sema/unnamed-bitfield-init.c`
- Purpose: positive test that unnamed bit-fields do not block aggregate initialization.
- Important symbols/configuration: `typedef struct { int a; int : 24; char b; } S;` and `S a = { 1, 2 };`.
- Dependencies/integration: expected no diagnostics.
- Risks/study notes: small initialization-layout rule check.

## `sources/llvm-project/clang/test/Sema/unqualified-lookup-local-class.cpp`
- Purpose: regression for local-class nested type definitions not leaking into unqualified lookup.
- Important symbols/configuration: `pass1`, `fail_class`, `fail_struct`, `fail_union`, `fail2`; namespace-scope `OuterNS::Inner` is the allowed contrast.
- Dependencies/integration: C++20 mode.
- Risks/study notes: important name-lookup boundary test; qualified lookup must work while unqualified names from out-of-line local nested type definitions stay invisible.

## `sources/llvm-project/clang/test/Sema/unroll-template-value-crash.cpp`
- Purpose: regression coverage for `#pragma unroll` / `#pragma GCC unroll` / `#pragma clang loop unroll_count` with template-dependent expressions.
- Important symbols/configuration: `foo<Unroll>`, generic lambda in `use`, `val`, `pr49502`, and `pr49502_partial`.
- Dependencies/integration: C++ mode with `-verify`; checks delayed pragma expression instantiation and associated diagnostics.
- Risks/study notes: primarily crash-proofing and correct late evaluation of pragma arguments.

## `sources/llvm-project/clang/test/Sema/unsupported-arm-streaming.cpp`
- Purpose: verifies `__arm_streaming` is rejected on unsupported non-ARM targets.
- Important symbols/configuration: single declaration `void arm_streaming(void) __arm_streaming {}`.
- Dependencies/integration: despite `.cpp`, run as `-x c` on x86_64 Linux.
- Risks/study notes: tiny target-gating test for Arm SME-related attributes.

## `sources/llvm-project/clang/test/Sema/unused-expr-system-header.c`
- Purpose: checks how unused-expression diagnostics behave when expressions originate from macros in a system header.
- Important symbols/configuration: includes `<unused-expr-system-header.h>` and invokes `POSSIBLY_BAD_MACRO`, `STATEMENT_EXPR_MACRO`, and `COMMA_MACRO_*`.
- Dependencies/integration: `%clang_cc1 -isystem %S/Inputs`; warnings should attach only where the macro argument, not the system-header body, is the meaningful source.
- Risks/study notes: useful for understanding system-header suppression boundaries.

## `sources/llvm-project/clang/test/Sema/unused-expr.c`
- Purpose: broad warning coverage for unused expression results, ignored `warn_unused_result`/`pure`/`const` results, macro interactions, and related edge cases.
- Important symbols/configuration: `bar`, `t3..t11`, macros `M1..M7`, `UNREFERENCED_PARAMETER`, and various builtin/function-attribute cases.
- Dependencies/integration: `%clang_cc1 -Wno-unreachable-code -Wno-strict-prototypes`; exercises both generic unused-value warnings and attribute-driven result-use warnings.
- Risks/study notes: good reference for how macros suppress or preserve warnings, and for distinguishing volatile/side-effecting expressions from truly unused ones.

## `sources/llvm-project/clang/test/Sema/usual-float.c`
- Purpose: simple smoke test for usual arithmetic conversions involving typedef’d float types.
- Important symbols/configuration: `typedef float CGFloat;`, expression computing `ang`, and `func((CGFloat)cgf/65535.0f);`.
- Dependencies/integration: plain syntax-only compile with no expected diagnostics.
- Risks/study notes: tiny regression likely guarding type-conversion handling around typedef’d float aliases.

## `sources/llvm-project/clang/test/Sema/va_arg_x86_32.c`
- Purpose: validates bad `__builtin_va_arg` first-argument forms on 32-bit x86.
- Important symbols/configuration: use with `(char*)0` and compound literal `(void*){0}`.
- Dependencies/integration: i686 Linux triple.
- Risks/study notes: distinguishes assignability failure from wrong-first-argument-type failure.

## `sources/llvm-project/clang/test/Sema/va_arg_x86_64.c`
- Purpose: positive regression cases for `__builtin_va_arg` usage on x86_64.
- Important symbols/configuration: `foo` returns `char*` via `va_arg`; `f` passes `__builtin_va_arg(v, int)` as a function argument.
- Dependencies/integration: FreeBSD x86_64 triple, expected no diagnostics.
- Risks/study notes: complements the many negative varargs tests with a narrow success-path check.

## `sources/llvm-project/clang/test/Sema/var-redecl.c`
- Purpose: tests variable/function redeclaration conflicts across scopes, including shadowing and array bound redeclarations.
- Important symbols/configuration: `outer1..outer13`, `outer_test`, `outer_shadowing_test`, `g18/g19`, `a`, `b`, and local `extern` collisions.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: good file for studying C’s separate namespaces plus scope-sensitive redeclaration lookup.

## `sources/llvm-project/clang/test/Sema/varargs-aarch64.c`
- Purpose: verifies ABI-specific mismatch diagnostics for `va_start` builtins on AArch64.
- Important symbols/configuration: System V function `f1` misuses `__builtin_ms_va_start`; `ms_abi` function `f2` misuses `__builtin_va_start`.
- Dependencies/integration: AArch64 Linux triple.
- Risks/study notes: about ABI-flavored builtin selection, not varargs semantics in general.

## `sources/llvm-project/clang/test/Sema/varargs-win64.c`
- Purpose: Win64-side counterpart checking SysV ABI functions reject normal `va_start`.
- Important symbols/configuration: `foo` marked `sysv_abi` then calling `__builtin_va_start`.
- Dependencies/integration: Win32 and UEFI x86_64 triples.
- Risks/study notes: small ABI gatekeeping test.

## `sources/llvm-project/clang/test/Sema/varargs-x86-32.c`
- Purpose: validates that MS-specific varargs builtin is unavailable on x86-32.
- Important symbols/configuration: `foo` calling `__builtin_ms_va_start((void *)0, a);`.
- Dependencies/integration: i386 Darwin triple.
- Risks/study notes: pure target-support diagnostic.

## `sources/llvm-project/clang/test/Sema/varargs-x86-64.c`
- Purpose: extensive Win64-vs-System V varargs builtin diagnostics on x86_64.
- Important symbols/configuration: `f1`, `f2`, `g1..g10`, enum `E`, and various `ms_abi` functions cover fixed-arg misuse, wrong last parameter, promotable-type warnings, and invalid `va_arg` forms.
- Dependencies/integration: Darwin x86_64 triple; uses both `__builtin_va_list` and `__builtin_ms_va_list`.
- Risks/study notes: this is the main x86_64 ABI-specific varargs negative test suite.

## `sources/llvm-project/clang/test/Sema/varargs.c`
- Purpose: generic varargs builtin validation across targets/modes: `va_start`, `va_arg`, promotions, array types, `register` params, packed enums, and missing `<stdarg.h>`.
- Important symbols/configuration: `f1..f14`, `foo`, enum `E`/`E1`, and explicit `va_start()` undeclared call.
- Dependencies/integration: runs on i386, Darwin x86_64, and Win64 MS-compatibility mode.
- Risks/study notes: combines language rules with ABI-independent builtin semantics; very useful as a baseline before the target-specific varargs files.

## `sources/llvm-project/clang/test/Sema/varargs_unreachable.c`
- Purpose: ensures no bogus warning is emitted for undefined-behavior-like `va_arg` type patterns when hidden in unreachable macro branches.
- Important symbols/configuration: macro `VA_ARG_RDAR12322000` selects one of two `__builtin_va_arg` spellings by `sizeof(TYPE)`.
- Dependencies/integration: Darwin x86_64, expected no diagnostics.
- Risks/study notes: tests semantic suppression in dead/unselected code paths inside macros.

## `sources/llvm-project/clang/test/Sema/variadic-block.c`
- Purpose: positive end-to-end check that Objective-C/C blocks can be variadic and use standard `va_list` APIs correctly.
- Important symbols/configuration: block `addthem` parses a format string and accumulates `int`, `double`, and promoted `char` arguments.
- Dependencies/integration: `-fblocks`, includes `<stdarg.h>`.
- Risks/study notes: functional sample rather than pure negative test; good reference for variadic block syntax.

## `sources/llvm-project/clang/test/Sema/variadic-incomplete-arg-type.c`
- Purpose: rejects passing incomplete or `void` values as variadic arguments.
- Important symbols/configuration: `CFErrorRef` to incomplete `struct __CFError`; `junk(1, *error, (void)0);`.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: simple but important completeness check at call-site argument formation.

## `sources/llvm-project/clang/test/Sema/vecshift.c`
- Purpose: validates vector shift semantics, especially element-size compatibility and assignment results.
- Important symbols/configuration: vector typedef families under `EXT` vs regular `vector_size`; `foo()` covers scalar-vector, vector-scalar, vector-vector, compound assignment, and bad scalar lvalue targets.
- Dependencies/integration: runs with/without `ERR` and with/without `EXT`; `ERR` toggles warning vs error severity for size mismatch.
- Risks/study notes: useful for understanding Clang’s vector shift compatibility rules and extension-vs-error policy.

## `sources/llvm-project/clang/test/Sema/vector-assign.c`
- Purpose: checks assignment compatibility and warning/error split among same-size/different-element vector types.
- Important symbols/configuration: `v2u`, `v2s`, `v1s`, `v2f`, `v4ss`; `test1` enumerates pairwise assignments, `test2` checks vector subscripting return type, `test3` pointer compatibility.
- Dependencies/integration: `-Wvector-conversion`.
- Risks/study notes: captures the distinction between size mismatch hard errors and same-size incompatible-type warnings.

## `sources/llvm-project/clang/test/Sema/vector-ast.cpp`
- Purpose: AST dump regression for `ext_vector_type` on variables and function return types.
- Important symbols/configuration: `x`, `ExtVecType`, and `foo()`; `FileCheck` matches `ExtVectorType` and return statement AST nodes.
- Dependencies/integration: `-ast-dump | FileCheck`.
- Risks/study notes: not semantic coverage so much as AST shape/stability coverage.

## `sources/llvm-project/clang/test/Sema/vector-bool-assign.c`
- Purpose: verifies assignment/conversion rules for boolean ext-vectors in C.
- Important symbols/configuration: `v8i`, `v8b`, `v4f`, `v4b`; `integral()` uses `__builtin_convertvector` and implicit pass/return from integral vectors; `non_integral` and `size_mismatch` are rejected.
- Dependencies/integration: x86_64 triple.
- Risks/study notes: documents that bool vectors accept integral-vector conversions but not non-integral or size-mismatched ones.

## `sources/llvm-project/clang/test/Sema/vector-bool-assign.cpp`
- Purpose: C++ version of bool-vector assignment/conversion rules with C++-style attributes.
- Important symbols/configuration: `using` aliases with `[[clang::ext_vector_type]]`; same `integral`, `non_integral`, `size_mismatch` structure as the C file.
- Dependencies/integration: x86_64 triple.
- Risks/study notes: mainly checks language-front-end parity while preserving C++ diagnostic wording.

## `sources/llvm-project/clang/test/Sema/vector-cast.c`
- Purpose: covers explicit and implicit vector casts, scalar-vector size rules, pointer prohibition, and mixed scalar/vector arithmetic conversions.
- Important symbols/configuration: `t1/t2/t3/s2`, enum `E`, `f..f6`, and NEON-like typedefs `float64x1_t`, `float64x2_t`, `vSInt32`, `vUInt32`.
- Dependencies/integration: `-Wvector-conversion`; mixes hard errors and warnings.
- Risks/study notes: one of the better references for Clang’s “same size + single element vector” scalar/vector cast allowances and their limits.

## `sources/llvm-project/clang/test/Sema/vector-gcc-compat.c`
- Purpose: large compatibility suite for GCC-style vector extensions in C, including attribute spellings, arithmetic, logic, comparisons, and scalar/vector implicit conversions.
- Important symbols/configuration: many vector typedefs, `[[gnu::vector_size]]` spelling tests, and functions `arithmeticTest`, `comparisonTest`, `logicTest`, `floatTest*`, `intTest*`, `uintTest*`.
- Dependencies/integration: `-Weverything` with selected suppressions on Darwin x86_64.
- Risks/study notes: this is both semantics and diagnostic-quality coverage; especially useful for studying where Clang intentionally rejects or warns on operations GCC-style code may attempt.
