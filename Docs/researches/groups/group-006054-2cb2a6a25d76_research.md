## `sources/llvm-project/clang/test/Sema/format-strings-nonnull.c`
Purpose: exercises `-Wnonnull` on C23 `printf`/`scanf` families and Clang builtins when null format or destination arguments are passed. Important symbols/config: local libc-style declarations, `NULL`, `nullptr`, `va_list`, and two `RUN` lines including `-fexperimental-new-constant-interpreter`; integration role is Sema coverage for nonnull attributes inferred on format APIs; risk/study note: this file is sensitive to C23 null pointer spellings and to which parameters Clang marks non-null.

## `sources/llvm-project/clang/test/Sema/format-strings-nonnull.cpp`
Purpose: C++ counterpart for non-null format checking, especially `__null` and C linkage declarations. Important symbols/config: `EXTERN_C`, small `printf`/`scanf` subset, `vfprintf(__null, ...)`, and a single `-Wnonnull` `RUN`; integration role is confirming C++ null literal handling matches Sema expectations; risk/study note: this intentionally tests both format-string and `FILE *` nullability.

## `sources/llvm-project/clang/test/Sema/format-strings-pedantic.c`
Purpose: checks `-Wformat-pedantic` behavior for `%p` argument typing across C, Objective-C, C++, and C23 modes. Important symbols/config: `__attribute__((format(printf, 1, 2)))`, Objective-C block and `id` cases, and `nullptr` gated by `__is_identifier`; integration role is pedantic-format coverage rather than general format validation; risk/study note: `%p` is treated narrowly as `void *`, so this catches portability rules that looser compilers may accept.

## `sources/llvm-project/clang/test/Sema/format-strings-scanf.c`
Purpose: broad scanf-format diagnostic matrix for specifiers, widths, length modifiers, promotions, scanlists, GNU extensions, conditional literals, and variadic wrappers. Important symbols/config: custom `scanf`-annotated declarations, `ssize_t`/`ptrdiff_t` helper typedef machinery, many `expected-warning` anchors, and `-Wformat-nonliteral`; integration role is a large regression suite for scanf parsing and argument type checking in Sema; risk/study note: this file encodes many edge-policy decisions, so small parser changes can cascade into many diagnostic shifts.

## `sources/llvm-project/clang/test/Sema/format-strings-signedness-fixit.c`
Purpose: verifies `-Wformat-signedness` fix-it rewriting for `printf` specifiers. Important symbols/config: two-stage run copies to `%t`, applies `-fixit`, then re-parses with `-Werror`, and `FileCheck` validates rewritten formats; integration role is diagnostic-to-edit pipeline coverage, not just warning emission; risk/study note: enum underlying-type handling is part of the fix target and is platform-sensitive.

## `sources/llvm-project/clang/test/Sema/format-strings-signedness.c`
Purpose: validates signedness mismatch diagnostics for both `printf` and `scanf`, including enums and platform gating. Important symbols/config: multiple `RUN` lines test Linux and Win32 triples, `-Wformat-signedness` alone, suppression with `-Wno-format`, and `_WIN32` exclusions for enum underlying types; integration role is warning-group semantics plus type-check coverage; risk/study note: this file distinguishes signedness warnings from ordinary format warnings for GCC-compat behavior.

## `sources/llvm-project/clang/test/Sema/format-strings-signedness.cpp`
Purpose: targeted C++ regression for signedness checking on a variadic template function carrying a `format(printf)` attribute. Important symbols/config: `GH161075::format`, ignored `-Wgcc-compat`, and `bool` passed through `%hhu`; integration role is ensuring attribute-driven checking survives template instantiation in C++; risk/study note: it specifically tests that `bool` is not silently accepted where signedness matters.

## `sources/llvm-project/clang/test/Sema/format-strings-size_t.c`
Purpose: checks `%z`, `%j`, `%t`, and `%n` handling for `size_t`, `intmax_t`, and `ptrdiff_t` under Darwin type layouts. Important symbols/config: `#include <stddef.h>`, target `x86_64-apple-darwin10`, and writeback tests for `%jn/%zn/%tn`; integration role is ABI-sensitive format-type coverage; risk/study note: one comment marks `%zn` with non-`ssize_t` as a current FIXME, so semantics are intentionally incomplete.

## `sources/llvm-project/clang/test/Sema/format-strings.c`
Purpose: the main `printf`-family Sema regression file covering nonliteral formats, empty strings, invalid specifiers, width/precision arguments, `%n`, positional arguments, qualifiers, promotions, and cross-format attribute interactions. Important symbols/config: many libc and builtin declarations, `global_fmt`, `format` attributes, target-dependent `%n` behavior for Android/Fuchsia, and system-header include `format-unused-system-args.h`; integration role is the broadest end-to-end format diagnostic suite in this subset; risk/study note: it mixes language extensions, target conditionals, and attribute propagation, so it is a common place for diagnostic wording churn.

## `sources/llvm-project/clang/test/Sema/format-type-confusion.c`
Purpose: isolates `-Wformat-type-confusion` from general format checking by warning on suspicious but promotion-compatible small integer and `_Bool` uses. Important symbols/config: `FMT` macro with `%hd/%hu/%d/%u/%hhd/%hhu/%c`, and `-Wno-format -Wformat-type-confusion`; integration role is a policy test for “likely misuse” diagnostics beyond strict type compatibility; risk/study note: this warning intentionally fires even where ABI promotions make the call technically passable.

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-1.c`
Purpose: verifies that using `float_t`/`double_t` inside `#pragma clang fp eval_method(source)` scopes is rejected unless `NOERROR` mode is active. Important symbols/config: many `RUN` permutations across C/C++, default eval methods, and the new constant interpreter; functions `foo1`..`foo10` exercise typedefs, `_Generic`, casts, `extern`, lambdas, and aliases; integration role is semantic enforcement around eval-method-dependent typedef names; risk/study note: diagnostics are line-offset sensitive because expected column counts differ between C and C++.

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-2.c`
Purpose: same semantic matrix as file `-1`, but for `#pragma clang fp eval_method(double)`. Important symbols/config: identical probe functions with pragma value changed to `double`; integration role is ensuring the restriction is attached to any pragma-altered eval method, not just `source`; risk/study note: this guards against accidentally treating `float_t`/`double_t` as ordinary typedefs inside changed FP-eval scopes.

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma-with-float-double_t-3.c`
Purpose: same restriction test again, now for `#pragma clang fp eval_method(extended)`. Important symbols/config: mirrored `foo1`..`foo10` patterns and full run matrix; integration role is completeness across all accepted pragma arguments; risk/study note: redundancy here is intentional because each pragma value is user-visible syntax and can regress independently.

## `sources/llvm-project/clang/test/Sema/fp-eval-pragma.cpp`
Purpose: C++ test for `#pragma clang fp eval_method` semantics around `__FLT_EVAL_METHOD__` expansion and invalid pragma arguments. Important symbols/config: `-fexperimental-strict-floating-point`, `-emit-llvm`, pragma scopes in blocks and conditionals, and expected errors when expanding `__FLT_EVAL_METHOD__` inside changed scopes; integration role is frontend semantic validation before codegen; risk/study note: the preprocessor `#if __FLT_EVAL_METHOD__` case shows this is not only an expression-semantic rule.

## `sources/llvm-project/clang/test/Sema/fp16-sema.c`
Purpose: verifies that plain `__fp16` cannot appear as a function parameter or return type, but pointers to `__fp16` can. Important symbols/config: direct declarations, function pointers, typedefs, and K&R-style definitions; integration role is enforcing target/language restrictions on half-precision scalar ABI usage; risk/study note: the repeated “did you forget * ?” diagnostic is the key user-facing recovery path.

## `sources/llvm-project/clang/test/Sema/fp16vec-sema.c`
Purpose: checks arithmetic, comparisons, conversions, and unary/operator support on `__fp16` vector and ext-vector types. Important symbols/config: `half4`, `float4`, `short4`, `int4`, `exthalf4`, and runs with the new constant interpreter; integration role is vector-type semantic coverage, especially disallowing implicit half/float vector conversions and certain logical operators in C; risk/study note: comments document known GCC-compat gaps like unary `!` and increment on vectors.

## `sources/llvm-project/clang/test/Sema/fpack-struct.c`
Purpose: validates `-fpack-struct` layout effects through compile-time `sizeof` checks. Important symbols/config: two runs define `EXPECTED_STRUCT_SIZE` for packing 1 and 2, and `t0` uses a negative array bound on failure; integration role is ABI/layout option coverage in Sema/constant evaluation; risk/study note: tiny file, but directly tied to record layout correctness.

## `sources/llvm-project/clang/test/Sema/freemain.c`
Purpose: confirms `-ffreestanding` removes hosted-language special treatment for `main`. Important symbols/config: OpenBSD triple, `-Werror=return-type`, and a nonstandard `main(void*, long)` signature; integration role is policy coverage for freestanding mode; risk/study note: the only remaining error is normal control-flow analysis, not `main`-specific checks.

## `sources/llvm-project/clang/test/Sema/function-ptr.c`
Purpose: warns on conversions between `void *` and function pointers under pedantic mode. Important symbols/config: typedef `unary_int_func`, global `func`, and assignments/return through `void *`; integration role is pointer-kind diagnostic coverage; risk/study note: this is C-only permissive behavior with warnings, not C++ hard rejection.

## `sources/llvm-project/clang/test/Sema/function-redecl.c`
Purpose: stress-tests redeclaration and scope rules for functions across prototypes, K&R definitions, linkage changes, shadowing, and symbol-kind conflicts. Important symbols/config: `g0`/`g1`/`g2`, nested `f1`, `extern` vs `static`, out-of-scope declarations, and `__typeof` on attributed functions; integration role is core Sema declaration-merging coverage; risk/study note: this file mixes old-style C compatibility with modern diagnostics, so prototype merging behavior is central.

## `sources/llvm-project/clang/test/Sema/function.c`
Purpose: broad function-declaration validity suite covering parameter forms, conflicting redeclarations, implicit int remnants, illegal storage classes, incomplete return types, nested function definitions, array decay, and qualified `void` return. Important symbols/config: `-pedantic`, `-Wno-strict-prototypes`, C23 extension note for omitted parameter names, and many historical PR regressions; integration role is baseline C function Sema coverage; risk/study note: several cases intentionally rely on old GNU/C89-era syntax to keep compatibility diagnostics stable.

## `sources/llvm-project/clang/test/Sema/gcc_ms_struct.c`
Purpose: validates incompatibility between `gcc_struct` and `ms_struct` attributes and their interaction with `#pragma ms_struct`. Important symbols/config: Windows GNU triple, anonymous structs with conflicting attributes, pragma on/off, and override case `t3`; integration role is record-layout attribute conflict checking; risk/study note: attribute-vs-pragma precedence is explicitly tested.

## `sources/llvm-project/clang/test/Sema/generic-selection-type-extension.c`
Purpose: tests Clang’s extension allowing a type, not an expression, as the `_Generic` controlling operand, in both C2x and C++17. Important symbols/config: `static_assert`-heavy coverage for qualifiers, arrays, function types, incomplete types, duplicates, typedef canonicalization, and C++ templates/packs; integration role is semantic coverage for a Clang-specific generic-selection extension; risk/study note: it carefully contrasts type-form behavior with expression-form lvalue conversions and object-type restrictions.

## `sources/llvm-project/clang/test/Sema/generic-selection.c`
Purpose: standard `_Generic` regression suite for invalid association types, duplicate compatibility, default selection, lvalue-conversion warnings, and side-effect/non-evaluation behavior. Important symbols/config: C11 and C99+pedantic runs, overloadable `test`, result-dependent nested generics, and `_Static_assert` unreachable-association warnings; integration role is core C generic-selection semantic coverage; risk/study note: several diagnostics are about unreachable qualified or array associations, not just hard errors.

## `sources/llvm-project/clang/test/Sema/gh106576.c`
Purpose: regression test for atomic stmt-expression handling that previously crashed. Important symbols/config: `_Atomic char`, GNU statement expressions, and `typeof(({counter;}))`; integration role is AST/type propagation stability coverage around atomic lvalues; risk/study note: the first function exists only to ensure “no crash” in an expression context.

## `sources/llvm-project/clang/test/Sema/gh152826.c`
Purpose: verifies `_Countof` works with pointer-to-VLA and nested VLA parameter types under C2y. Important symbols/config: only declarations, `expected-no-diagnostics`, and use of `_Countof(*a)` / `_Countof(*x)` in parameter arrays; integration role is parser/Sema acceptance coverage for new C2y constructs; risk/study note: because there is no executable code, this file is purely about declarator semantics.

## `sources/llvm-project/clang/test/Sema/gh182737.c`
Purpose: regression test for documentation-comment diagnostics attached to typedefs, especially `@param` misuse. Important symbols/config: `-Wdocumentation -ast-dump`, a typedef alias and a callback typedef, and warnings for unattached comments plus empty paragraphs; integration role is comment parsing and attachment behavior in Sema; risk/study note: it checks both semantic attachment and Doxygen command structure.

## `sources/llvm-project/clang/test/Sema/gh183974.c`
Purpose: ensures `__block` is rejected on nonlocal variables. Important symbols/config: `-fblocks` and duplicate global `x` declarations, one marked `__block`; integration role is Blocks-language storage semantics coverage; risk/study note: minimal regression for a single parser/Sema rule.

## `sources/llvm-project/clang/test/Sema/gh87867.c`
Purpose: regression suite for constant-initializer rules involving `typeof`, compound literals, and a `bitcast` macro using unions. Important symbols/config: C23 mode, issue references, file-scope vs function-scope contrast, and nested `typeof(foo(&(struct {...}){...}.t, 0))`; integration role is constant-expression checking around modern C features; risk/study note: same construct is accepted in function scope but rejected at file scope, which is the core semantic distinction here.

## `sources/llvm-project/clang/test/Sema/gnu-asm-pmf.cpp`
Purpose: rejects passing pointer-to-member values through register-constrained GNU inline asm operands, while allowing ordinary aggregates and static-member functions. Important symbols/config: Windows MSVC and Itanium triples, member pointers to operators, virtual member pointers, data members, lambda call operator, and struct `X`; integration role is C++-specific inline-asm operand validation; risk/study note: PMF representation is ABI-dependent, so forbidding register constraints avoids backend misuse.

## `sources/llvm-project/clang/test/Sema/gnu-attributes.c`
Purpose: confirms no diagnostics for ambiguous attribute placement between declaration and type positions in a few GNU-attribute cases. Important symbols/config: empty `struct s`, `used`, and `address_space(1)`; integration role is current parser/Sema tolerance coverage, with comments marking possible future warning improvements; risk/study note: this file documents accepted-but-questionable placement semantics.

## `sources/llvm-project/clang/test/Sema/gnu-builtins.c`
Purpose: checks that GNU-mode library builtins like `index` reserve names differently from standard C modes. Important symbols/config: paired GNU and standard runs, no diagnostics in standard modes, and a single conflicting global `int index;`; integration role is builtin-name injection policy coverage; risk/study note: comments note the diagnostics are not ideal, so this also locks in current behavior.

## `sources/llvm-project/clang/test/Sema/gnu-flags.c`
Purpose: exercises the `-Wgnu` umbrella and fine-grained GNU-extension warning flags. Important symbols/config: many `RUN` combinations toggling `NONE`, `ALL`, and individual warnings, plus examples for `_Alignof(expr)`, complex integers, omitted `?:` operands, label addresses, statement expressions, flexible array initializers, enum redeclaration, union cast, empty structs, and more; integration role is warning-group plumbing coverage; risk/study note: this file is more about option routing than semantic correctness.

## `sources/llvm-project/clang/test/Sema/gnu89.c`
Purpose: tiny GNU89-specific behavior check that `restrict` in a prototype parses and `main` returning `void` is warned on under pedantic mode. Important symbols/config: `-std=gnu89 -pedantic`; integration role is legacy dialect compatibility coverage; risk/study note: only the `main` diagnostic is expected.

## `sources/llvm-project/clang/test/Sema/heinous-extensions-off.c`
Purpose: verifies invalid casts used as inline-asm lvalues are hard errors when the GNU compatibility relaxation is not enabled. Important symbols/config: two asm operands with casted expressions in memory/output positions; integration role is asm operand lvalue validation; risk/study note: this pairs with the next file to pin warning-vs-error mode differences.

## `sources/llvm-project/clang/test/Sema/heinous-extensions-on.c`
Purpose: same invalid GNU asm cast cases as above, but downgraded to warnings with `-Wno-error=invalid-gnu-asm-cast`. Important symbols/config: identical asm examples, different flag; integration role is diagnostic severity policy coverage; risk/study note: semantic rejection becomes recoverable for compatibility.

## `sources/llvm-project/clang/test/Sema/hlsl_matrix_layout_non_hlsl.cpp`
Purpose: confirms HLSL keywords `row_major` and `column_major` remain ordinary identifiers in non-HLSL C++ mode. Important symbols/config: Linux triple, C++17, globals and locals using those names, and `expected-no-diagnostics`; integration role is lexer/parser mode isolation; risk/study note: guards against accidental keyword leakage from HLSL support.

## `sources/llvm-project/clang/test/Sema/i-c-e.c`
Purpose: large regression file for integer constant expression folding, GNU statement expressions in ICE contexts, `__builtin_constant_p`, constant folding extensions, and invalid file-scope VLAs. Important symbols/config: freestanding C99, `-fpascal-strings`, many array bounds/bitfields/case labels, `__builtin_choose_expr`, `__builtin_expect`, and null-pointer ternaries; integration role is core constant-evaluation behavior and extension diagnostics; risk/study note: many tests intentionally depend on GCC-compatible extensions rather than strict ISO ICE rules.

## `sources/llvm-project/clang/test/Sema/i386-linux-android.c`
Purpose: ABI sanity check for `long double` size and alignment on `i386-linux-android`. Important symbols/config: two `extern int` array-size assertions and `expected-no-diagnostics`; integration role is target data layout coverage exposed through Sema constant expressions; risk/study note: any Android ABI drift would surface here immediately.

## `sources/llvm-project/clang/test/Sema/illegal-types.c`
Purpose: rejects arrays of functions and arrays of references in C++98. Important symbols/config: declarations `a`..`d` using illegal type constructions; integration role is declarator validity coverage; risk/study note: basic parser/Sema correctness, no runtime meaning.

## `sources/llvm-project/clang/test/Sema/implicit-builtin-decl.c`
Purpose: checks implicit builtin library declarations, header hints, redeclaration compatibility, and freestanding-vs-hosted assumptions in hosted mode. Important symbols/config: undeclared `malloc`/`fprintf`, conflicting redeclarations of `calloc`, `realloc`, `snprintf`, builtin `__builtin_object_size`, and notes suggesting headers; integration role is builtin declaration synthesis and user guidance; risk/study note: diagnostics mix warning, error, and helpful-note behavior that downstream users see often.

## `sources/llvm-project/clang/test/Sema/implicit-builtin-freestanding.c`
Purpose: confirms no builtin-library diagnostics under `-ffreestanding`, `-fno-builtin`, or per-function builtin disable. Important symbols/config: plain user-defined `malloc(int)` and `expected-no-diagnostics`; integration role is negative coverage for builtin injection; risk/study note: tiny but important policy guardrail.

## `sources/llvm-project/clang/test/Sema/implicit-builtin-redecl.c`
Purpose: regression cases for redeclaring builtin names and shadowing GNU builtins like `index`. Important symbols/config: static `malloc`, incompatible `calloc`, local/global `index`, and typedef `rindex`; integration role is declaration-merging behavior around builtin-known identifiers; risk/study note: this sits between normal redeclaration logic and builtin-special-casing.

## `sources/llvm-project/clang/test/Sema/implicit-cast-complex-to-vector.c`
Purpose: rejects implicit conversion from `_Complex double` to an unrelated vector type in C and C++. Important symbols/config: `V` as 64-byte `char` vector, `x + y` initializer, and separate C/C++ expected diagnostics; integration role is implicit-cast classification coverage; risk/study note: C and C++ wording differs, which this file locks in.

## `sources/llvm-project/clang/test/Sema/implicit-cast.c`
Purpose: simple implicit-cast regression checks for ternary pointer null/string cases and float-to-int conversion in a comma expression. Important symbols/config: `test1`, `test2`, and `baz`; integration role is low-level conversion diagnostic coverage; risk/study note: only `baz` warns, showing common null-pointer ternaries remain accepted.

## `sources/llvm-project/clang/test/Sema/implicit-decl-c90.c`
Purpose: exercises old C90 implicit function declaration rules, scope effects, and later conflicts with explicit declarations. Important symbols/config: undeclared `g`/`h`, use in different scopes including statement expressions and `sizeof`, and final conflicting `float g(void);`; integration role is legacy dialect support and out-of-scope implicit-decl recovery; risk/study note: many errors are delayed until the name is reused outside the permissive context.

## `sources/llvm-project/clang/test/Sema/implicit-decl.c`
Purpose: hosted C99/C11/C2x regression for implicit function declarations, typo correction, warning severity pragmas, and statement-expression corner cases. Important symbols/config: `_CFCalendarDecomposeAbsoluteTimeV`, `printg` vs `printf`, `formatd` vs `sformatf`, pragma-controlled `-Wimplicit-function-declaration`, and C2x mode switching to undeclared-identifier errors; integration role is transition coverage from legacy C to modern C rules; risk/study note: this file carefully distinguishes C2x parser behavior from older implicit-decl diagnostics.

## `sources/llvm-project/clang/test/Sema/implicit-def.c`
Purpose: minimal dialect split showing implicit function definition acceptance in C89 and pedantic failure in C99. Important symbols/config: `A()` returning `X()` and two run lines only; integration role is historical language-mode behavior coverage; risk/study note: tiny sentinel test.

## `sources/llvm-project/clang/test/Sema/implicit-int-conversion-on-int.c`
Purpose: isolates `-Wimplicit-int-conversion` diagnostics specifically for negation and bitwise patterns on narrow integer result types. Important symbols/config: paired runs with and without `-Wno-implicit-int-conversion-on-negation`, many integer-width variants, `_BitInt(16)`, and shifts; integration role is warning-policy granularity coverage; risk/study note: only types narrower than `int` warn on `-x` negation here.

## `sources/llvm-project/clang/test/Sema/implicit-int-conversion.c`
Purpose: option-routing test showing `-Wconversion` vs `-Wimplicit-int-conversion` / `-Wimplicit-float-conversion` behavior through macro-substituted `SMALL` and `BIG` types. Important symbols/config: four runs toggle warning groups and `NO_DIAG`; integration role is diagnostic group plumbing rather than deep semantics; risk/study note: one assignment is reused to test both integer and float conversion families.

## `sources/llvm-project/clang/test/Sema/implicit-int-enum-conversion.c`
Purpose: checks C warning and C++ hard-error behavior for implicit int-to-enum and enum-to-different-enum conversions. Important symbols/config: `E1`, `E2`, struct member init, assignment, return, comma expressions, and separate `good`/`cxx` verification modes; integration role is C/C++ compatibility diagnostics for enum conversions; risk/study note: it distinguishes int-to-enum warnings from the separate enum-to-enum warning group.

## `sources/llvm-project/clang/test/Sema/implicit-int-float-conversion.c`
Purpose: tests constant and nonconstant int-to-float precision-loss diagnostics in C expressions, assignments, and brace init. Important symbols/config: `NONCONST`-gated run, `-Wno-constant-conversion`, large integer literals, arithmetic with `float`/`double`, and comments clarifying C is not using C++ narrowing rules; integration role is warning specificity between exact constant changes and possible precision loss; risk/study note: literal value text in diagnostics matters here.

## `sources/llvm-project/clang/test/Sema/implicit-int-float-narrowing.cpp`
Purpose: ensures `-Wimplicit-int-float-conversion` does not duplicate C++11 narrowing diagnostics when narrowing warnings are disabled. Important symbols/config: C++ mode, brace-init examples, and `expected-no-diagnostics`; integration role is cross-warning deduplication coverage; risk/study note: small but important for user-facing noise control.

## `sources/llvm-project/clang/test/Sema/implicit-int.c`
Purpose: legacy implicit-`int` regression across C89, C99, and C2x, including declarations, parameter lists, macros, and bit-fields. Important symbols/config: `foo`, global `y`, `void f((x));`, macro `PAD`, K&R-style `h19_insline`, and struct bit-field `x : 4`; integration role is language-version policy coverage for implicit typing; risk/study note: C2x upgrades many old warnings/extensions into hard errors.

## `sources/llvm-project/clang/test/Sema/implicit-intel-builtin-decl.c`
Purpose: checks that Intel intrinsic-like library functions are diagnosed as needing the right headers before explicit redeclaration. Important symbols/config: SSE2 target feature, `_mm_getcsr`, `_mm_setcsr`, `_mm_sfence`, `_mm_clflush`, `_mm_lfence`, `_mm_mfence`, `_mm_pause`, and separate C vs C++ diagnostics; integration role is builtin declaration hinting for target intrinsics; risk/study note: after proper redeclarations, calls must become silent.

## `sources/llvm-project/clang/test/Sema/implicit-ms-builtin-decl.c`
Purpose: analogous to the Intel file, but for MS builtins/intrinsics under `-fms-extensions`. Important symbols/config: `_byteswap_*`, `__mulh`, `__umulh`, x86_64 vs i386 splits, and a deliberate incompatible redeclaration for `_byteswap_ulong`; integration role is target/platform-specific builtin declaration coverage; risk/study note: 32-bit mode intentionally falls back to ordinary undeclared-function errors for some names.

## `sources/llvm-project/clang/test/Sema/implicit-special-member-deprecated.cpp`
Purpose: regression for deprecation diagnostics on implicit special members, ensuring implicit/defaulted constructor/copy operations do not warn merely because a member is deprecated. Important symbols/config: `A` with deprecated field `x`, `B` with explicitly defaulted ctor, and calls to default/copy/assign; integration role is C++ special-member diagnostic policy coverage; risk/study note: only direct field use should warn.

## `sources/llvm-project/clang/test/Sema/implicit-void-ptr-cast.c`
Purpose: warns in C and errors in C++ for implicit `void *` to typed-pointer conversions, including address-space-qualified pointers and macro-expanded nulls. Important symbols/config: C23/C++ runs, `malloc`, function parameter/return cases, address-space(0) pointers, macro `NULL`, and atomic/reference typedef examples in `gh154157`; integration role is C++-compat warning coverage in C mode; risk/study note: macro-expanded null pointer constants are intentionally exempted to reduce noise.

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-extinfo.c`
Purpose: tests function pointer incompatibility when only extended function type info differs, such as `noreturn`, `noescape`, and `cfi_unchecked_callee`. Important symbols/config: cases `fp1*`..`fp3*`, prototype vs no-prototype assignments, and C23-specific `proto` verification label; integration role is precise function-type comparison coverage beyond plain parameter/return types; risk/study note: it encodes which C prototype differences are still tolerated separately from ext-info differences.

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types-strict.c`
Purpose: validates the stricter warning group `-Wincompatible-function-pointer-types-strict` and its promotion to error. Important symbols/config: `fn_a_t`, `fn_b_t`, functions `a` and `b`, and `soft`/`hard` verification modes; integration role is warning-group separation from normal pointer compatibility; risk/study note: `noreturn`-to-non-`noreturn` assignment is accepted here, while return-type mismatch is not.

## `sources/llvm-project/clang/test/Sema/incompatible-function-pointer-types.c`
Purpose: proves function-pointer mismatches can be controlled separately from generic incompatible-pointer diagnostics. Important symbols/config: `MyFnTyA`, `bar(char*, int*)`, `foo(MyFnTyA)`, and runs toggling `-Wno-error=incompatible-pointer-types` vs `-Wno-error=incompatible-function-pointer-types`; integration role is subgroup severity plumbing; risk/study note: same source drives both warning families.

## `sources/llvm-project/clang/test/Sema/incompatible-function-to-ptr-decay.c`
Purpose: regression for decaying a function to a pointer in contexts where the destination pointer carries incompatible address space or overflow-behavior qualifiers. Important symbols/config: experimental overflow behavior types, `opencl_global`, `__ob_wrap`, `__ob_trap`, and `foo()` passed where `int *`-like pointers are expected; integration role is qualifier-rich pointer conversion checking; risk/study note: this reaches beyond ordinary C pointer rules into target/extension qualifiers.

## `sources/llvm-project/clang/test/Sema/incompatible-sign.c`
Purpose: warns in C on pointer conversions between integer types of different sign, including the special plain-`char` case. Important symbols/config: parameter note anchors, conversions between `int *` and `unsigned *`, plus `char`/`signed char`/`unsigned char` examples in init, assignment, call, and return positions; integration role is sign-based pointer compatibility diagnostics; risk/study note: plain `char` is treated as a unique type, not just signed or unsigned.

## `sources/llvm-project/clang/test/Sema/incompatible-sign.cpp`
Purpose: C++ version of the same sign/pointer incompatibility checks, but as errors. Important symbols/config: minimal `plainToSigned` and `unsignedToPlain`; integration role is language-mode severity difference coverage; risk/study note: tiny sentinel file.

## `sources/llvm-project/clang/test/Sema/incomplete-call.c`
Purpose: rejects calling or passing incomplete struct types by value. Important symbols/config: forward `struct foo`, function `a` returning it, `b` taking it, unprototyped `c`, and casts from `void *`; integration role is incomplete-type usage checking in calls; risk/study note: both return-type and argument-type completeness are exercised.

## `sources/llvm-project/clang/test/Sema/incomplete-decl.c`
Purpose: broad incomplete-type declaration suite for C and C++, including `void` objects, tentative definitions, incomplete arrays, forward-declared structs, and completion order. Important symbols/config: dual verification labels `c` and `cxx`, globals and locals, pointer arithmetic on incomplete arrays, and late definition of `struct x`; integration role is baseline completeness checking across languages; risk/study note: C tentative-definition behavior differs sharply from C++ variable-definition rules.

## `sources/llvm-project/clang/test/Sema/incomplete-struct-decl.cpp`
Purpose: parser/Sema crash/regression test around malformed anonymous local struct syntax and alias-template typo recovery. Important symbols/config: alias template `__impl_of`, misspelled `__impl_`, and expected cascade ending with unmatched braces; integration role is error recovery stability; risk/study note: comments and notes show typo correction is part of the expected path.

## `sources/llvm-project/clang/test/Sema/incorrect_pure.cpp`
Purpose: warns on inappropriate GNU `pure`/`const` attributes on constructors, destructors, `void` functions, and redundant `pure` when `const` is present. Important symbols/config: `[[gnu::pure]]`, `[[gnu::const]]`, and method `A::m`; integration role is attribute applicability checking in C++; risk/study note: constructors/destructors conceptually return `void`, so they fall under the same rule.

## `sources/llvm-project/clang/test/Sema/indirect-goto.c`
Purpose: validates operand typing for GNU indirect `goto *expr`. Important symbols/config: legal label-address pointer `&&l1`, illegal `goto *x` where `x` is a struct, and integer-to-pointer case `goto *y`; integration role is GNU extension semantic checking; risk/study note: compact but directly tied to CFG-lowering assumptions.

## `sources/llvm-project/clang/test/Sema/init-invalid-struct-array.c`
Purpose: regression that invalid element types inside a struct should not crash designated array initialization diagnostics. Important symbols/config: `Unknown u` forces an earlier error, then `struct S s[] = {[0].i = 0, [1].i = 1, {}};`; integration role is initializer error-recovery robustness; risk/study note: “Should not crash” is the real goal.

## `sources/llvm-project/clang/test/Sema/init-randomized-struct.c`
Purpose: enforces designated-initializer requirements for `randomize_layout` structs, with allowed exceptions like `{}` and `{0}`. Important symbols/config: fixed randomization seed, several randomized and non-randomized structs, nested arrays/composite members, and autodetection via all-function-pointer layouts; integration role is semantic protection against source-order initialization on layout-randomized records; risk/study note: comments describe a prior misleading “excess initializers” bug, so diagnostic choice is part of the contract.

## `sources/llvm-project/clang/test/Sema/init-ref-c.c`
Purpose: no-crash regression around binding an invalid argument to `__builtin_va_end` in C mode. Important symbols/config: ARM triple, empty struct, and expected reference-binding-style error wording; integration role is builtin argument checking and error recovery; risk/study note: notable because the diagnostic text mentions C++-style reference semantics from builtin lowering.

## `sources/llvm-project/clang/test/Sema/init-struct-qualified.c`
Purpose: ensures aggregate initialization into a `const` struct with nested aggregates and function-returned members is accepted. Important symbols/config: `NSPoint`, `NSSize`, `NSRect`, `NSZeroPoint`, `canvasSize()`, and `expected-no-diagnostics`; integration role is qualified aggregate init coverage; risk/study note: tiny acceptance test.

## `sources/llvm-project/clang/test/Sema/init-vector.c`
Purpose: validates designated union initialization of a vector member. Important symbols/config: `v4f_t`, union `vector_t` with both struct and vector views, and `.v = p`; integration role is initializer support for vector-containing unions; risk/study note: straightforward positive case.

## `sources/llvm-project/clang/test/Sema/init.c`
Purpose: large initializer regression suite spanning constant-expression legality, incomplete types, designated initializers, vector initializers, pointer-to-int casts, weak-function address constants, and aggregate copy-at-file-scope rules. Important symbols/config: many historical PR cases, `__builtin_choose_expr`, `vector_size`, weak functions `PR4386_*`, const array/index tests from `PR4517`, and runs with the new constant interpreter; integration role is central Sema constant-initializer coverage; risk/study note: file-scope constant rules are intentionally looser in some GCC-compatible cases and stricter in others, so this suite captures policy boundaries.

## `sources/llvm-project/clang/test/Sema/initialize-noreturn.c`
Purpose: checks compatibility of function pointers when `noreturn` is part of the function type, both with and without prototypes. Important symbols/config: typedefs `Fn_noret`, `Fn_ret`, `Fn_noret_noproto`, `Fn_ret_noproto`, and assignments from `foo` / `foo_noret`; integration role is function ext-info compatibility in initialization; risk/study note: `noreturn` on the pointee type matters for assignment validity here.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-aarch64.c`
Purpose: validates AArch64 asm constraints and fix-it hints for width/modifier mismatches. Important symbols/config: `VERIFY` branch for invalid `s`/`S` usage, non-`VERIFY` branch with `FileCheck` on `%w0` fix-its, symbolic operands, and macro-expanded percent cases; integration role is target-specific inline-asm frontend validation plus diagnostic fix-it generation; risk/study note: macro-based asm text intentionally suppresses fix-it insertion.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-m68k.c`
Purpose: checks frontend validation of m68k immediate/register/memory asm constraints, especially constant ranges. Important symbols/config: `INVALID` branch with constraints `I/J/L/N/O/P/C0`, positive branch with accepted letters like `K/M/Ci/Cj/a/d/m/Q/U`, and target requirement comment; integration role is target hook exposure through Sema; risk/study note: comments note some constraints cannot be fully frontend-validated, so only availability is tested there.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-mips.c`
Purpose: verifies MIPS `f` asm constraint availability depends on soft-float mode. Important symbols/config: `mips64` triple, alternate `softfloat` verification label, and a single `float` operand case; integration role is target-feature-gated constraint validation; risk/study note: minimal but ABI-relevant.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-riscv.c`
Purpose: tests RISC-V immediate constraint ranges, invalid `s`/`S` uses, and clobber conflicts with named registers. Important symbols/config: constraints `I/J/K`, register variable `x10 asm("x10")`, alias `a0`, and void-expression operand errors; integration role is frontend enforcement of RISC-V asm semantics; risk/study note: clobber conflict detection is as important here as constant-range checking.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-tmpl.cpp`
Purpose: C++ template regression for x86 asm constraint checking, including both instantiated and immediately-detectable errors, plus `asm goto`. Important symbols/config: `test<300>` violating `"I"` range, unused `testb` with still-detectable literal error, `testc` valid template, and `testd` for `asm goto`; integration role is template-time vs parse-time diagnostic coverage for inline asm; risk/study note: distinguishes dependent from nondependent operands cleanly.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate-x86.c`
Purpose: comprehensive x86/x86_64 immediate constraint validation plus special operand cases like null-offsetof expressions and invalid `W*` constraints. Important symbols/config: constraints `I/J/K/L/M/N/O`, `pr40890` using `&((struct s*)0)->field` with `"n"`, AMD64-only arbitrary pointer constant, and `Ws/Wd` tests; integration role is target-specific asm operand and constant-expression handling; risk/study note: file couples frontend range logic with constant-expression acceptance for offset-from-null patterns.

## `sources/llvm-project/clang/test/Sema/inline-asm-validate.c`
Purpose: generic Apple AArch64 inline-asm width warning test. Important symbols/config: `"stxr %w[_t], %[_r], [%[_p]]"` with `_r` bound to full-width `"r"` and parseable warning/note expectations; integration role is a focused width/modifier mismatch regression; risk/study note: single-case file pinning exact user guidance.

## `sources/llvm-project/clang/test/Sema/inline-redef.c`
Purpose: checks GNU/C99 inline redefinition rules, including legal redefinition of `extern inline` functions and illegal second normal definitions. Important symbols/config: `GNU_INLINE` macro, functions `f`, `g`, `h`, and mixed-type redefinition cases; integration role is inline/linkage semantic coverage across dialects; risk/study note: behavior differs from ordinary function redefinition, which is the whole point here.

## `sources/llvm-project/clang/test/Sema/inline.c`
Purpose: tests inline functions’ interaction with internal-linkage statics and `-Wstatic-in-inline`, using self-inclusion to simulate header vs source-file contexts. Important symbols/config: `INCLUDE` section acting like a header, `staticVar/staticFunction/staticStruct`, line-marker section `"XXX.h"`, and constant vs nonconstant local statics; integration role is nuanced policy coverage for C inline linkage rules and warning heuristics; risk/study note: warning defaults depend on whether code appears header-like, not just on syntax.

## `sources/llvm-project/clang/test/Sema/int-arith-convert.c`
Purpose: verifies usual arithmetic conversions via `__typeof` in redeclarations. Important symbols/config: `1u+1l`, `1+1u`, `1ll+1u` tied to variables `x/y/z`; integration role is type system consistency in arithmetic conversions; risk/study note: very small ABI/type-promotion sentinel.

## `sources/llvm-project/clang/test/Sema/integer-overflow.c`
Purpose: massive regression suite for signed integer overflow warnings in constant-folded expressions across declarations, control flow, array indices, switch cases, loops, calls, and designated initializers. Important symbols/config: `uint64_t/uint32_t`, repeated `4608 * 1024 * 1024` overflow pattern, new constant interpreter runs, and later struct initializers overflowing to `0`; integration role is core constant-folding overflow diagnostics with wide AST coverage; risk/study note: this file is extremely wording-sensitive because many diagnostics include computed result values.

## `sources/llvm-project/clang/test/Sema/integer-overflow.cpp`
Purpose: C++ regression for overflow warnings in constructor arguments, `new[]`, array indexing, and compound literals. Important symbols/config: namespace `GH58944`, huge `1024 * ...` expression, and `-Wno-unused-value`; integration role is C++ AST coverage for the same overflow warning machinery; risk/study note: small but confirms the warning is not C-only.

## `sources/llvm-project/clang/test/Sema/integral-to-ptr.c`
Purpose: regression for mixed pointer/integer comparison involving GNU label addresses. Important symbols/config: `&&e - &&b < x` inside `x(void)`; integration role is unusual type-combination diagnostics with label-address extensions; risk/study note: compact edge case.

## `sources/llvm-project/clang/test/Sema/internal_linkage.c`
Purpose: validates `internal_linkage` attribute applicability, first-declaration requirements, argument rejection, and incompatibility with `common`. Important symbols/config: GNU and C++11-style `[[clang::internal_linkage]]` spellings, variable/function/class targets, and conflict notes; integration role is attribute semantic checking; risk/study note: first-declaration consistency is explicitly part of the contract.

## `sources/llvm-project/clang/test/Sema/invalid-cast.cpp`
Purpose: crash regression involving template instantiation over array members. Important symbols/config: template `X<T>`, `X<int[1]>`, and out-of-bounds `x0.array[17]`; integration role is parser/AST stability rather than diagnostics; risk/study note: `expected-no-diagnostics` means the bug was an assertion, not a semantic rejection.

## `sources/llvm-project/clang/test/Sema/invalid-decl.c`
Purpose: collects malformed declaration cases including missing identifiers, invalid typedefs returning function types, fields declared as functions, bad parameter lists, ellipsis misuse, and unknown types. Important symbols/config: `xtype`, `ytype`, `FunctionType`, `hid_t`, `test2/test3`, and `ellipsis1(...)`; integration role is general declaration error recovery coverage; risk/study note: several cases intentionally trigger cascades to ensure later references like `(void)bar;` still parse.

## `sources/llvm-project/clang/test/Sema/invalid-init-diag.c`
Purpose: ensures invalid scalar-to-struct initialization uses a clear “expression of incompatible type” diagnostic. Important symbols/config: global `int a;` and anonymous struct `x = a;`; integration role is diagnostic wording coverage for initialization mismatch; risk/study note: tiny targeted test.

## `sources/llvm-project/clang/test/Sema/invalid-member.cpp`
Purpose: crash/recovery regression for invalid class members formed from bad `decltype`, `typeof`, undeclared identifiers, and non-constant template arguments. Important symbols/config: `foo(42)` mismatch, `sizeof(X/Y/Z/T) == 1` static asserts, `ABC<N>`, and note chaining on `N`; integration role is recovery-AST stability and class layout fallback; risk/study note: preserving class completeness enough for `sizeof` is the key behavior.

## `sources/llvm-project/clang/test/Sema/invalid-struct-init.c`
Purpose: malformed Zend-like struct definition and initializer regression that should diagnose cleanly rather than crash. Important symbols/config: `_efree((p));` inside struct body, nested function array initializer missing braces, and large aggregate initializer `pcre_module_entry`; integration role is parser recovery across invalid struct/member syntax and later init parsing; risk/study note: expected unmatched-brace diagnostic is deliberate.

## `sources/llvm-project/clang/test/Sema/knr-def-call.c`
Purpose: K&R function-definition regression for call arity, prototype mismatch warnings, builtin interaction (`rindex`), attributes, and C23 deprecation messaging. Important symbols/config: multiple old-style definitions, promoted-type incompatibility warnings, `proto(float)`/`proto(x)`, and `__attribute__((cdecl))`; integration role is old-style function semantics and call checking; risk/study note: many diagnostics are about promotions differing from earlier prototypes, not just deprecated syntax.

## `sources/llvm-project/clang/test/Sema/knr-variadic-def.c`
Purpose: checks old-style variadic-looking definitions, `va_start` usage, and deprecation diagnostics for prototype-less declarations/definitions. Important symbols/config: `test(fmt)` using `va_list`, `exit()` without prototype, and K&R `main(argc, argv)`; integration role is legacy C parsing plus varargs support; risk/study note: `test` is declared variadic but defined old-style, which is the interesting compatibility case.

## `sources/llvm-project/clang/test/Sema/labeled-break-continue.c`
Purpose: validates named-loop `break`/`continue` semantics for C2y and Clang’s `-fnamed-loops` extension, including invalid targets through nesting, statement expressions, blocks, and switches. Important symbols/config: many labeled loops/switches `l1`..`l4`, `a`..`e`, `true`, Blocks support, and dual runs for C23 extension mode and C++; integration role is control-flow name-resolution coverage; risk/study note: diagnostics distinguish “not an enclosing loop”, “not an enclosing loop or switch”, and “continue refers to switch”.

## `sources/llvm-project/clang/test/Sema/large-bit-int.c`
Purpose: enforces maximum supported `_BitInt` width and the value of `__BITINT_MAXWIDTH__`. Important symbols/config: AArch64 triple, `-fexperimental-max-bitint-width=1024`, `_Static_assert`, valid 1024-bit declarations, and invalid larger widths; integration role is feature-limit enforcement for experimental bit-precise integers; risk/study note: both signed and unsigned overflow the configured limit differently.

## `sources/llvm-project/clang/test/Sema/libbuiltins-ctype-x86_64.c`
Purpose: codegen-adjacent test that ctype/toupper/tolower declarations receive `nounwind`, `willreturn`, and `memory(read)` attributes on x86_64 Linux. Important symbols/config: emits LLVM IR and uses `FileCheck` on both call sites and declarations; integration role is ABI/library builtin annotation propagation, relevant to optimization and binary interfaces; risk/study note: despite living under Sema, this is partly an IR contract test.

## `sources/llvm-project/clang/test/Sema/lit.local.cfg`
Purpose: local lit configuration forbidding use of the Clang driver in Sema tests. Important symbols/config: prepends a `%clang` substitution with the text `*** Do not use the driver in Sema tests. ***`; integration role is harness policy enforcement for this test directory; risk/study note: this affects how future tests must be written, not compiler semantics.

## `sources/llvm-project/clang/test/Sema/local-class-friend.cpp`
Purpose: positive test that local classes can friend each other and access private members accordingly. Important symbols/config: nested classes `c1` and `c2` inside `foo()`, `friend class c2;`, and private `testVar`; integration role is C++ access-control coverage in local class scopes; risk/study note: pure acceptance test.

## `sources/llvm-project/clang/test/Sema/logical-op-parentheses.c`
Purpose: warns for `&&` nested within `||` without explicit parentheses and verifies fix-it insertion. Important symbols/config: runs with `SILENCE`, `-Wlogical-op-parentheses`, and `-Wparentheses`; `FileCheck` validates inserted parentheses positions; integration role is precedence-warning and fix-it coverage; risk/study note: it includes constant and nonconstant operands plus string literals to ensure warning heuristics stay consistent.

## `sources/llvm-project/clang/test/Sema/loop-control.c`
Purpose: ensures `break` and `continue` inside GNU statement expressions are diagnosed relative to the actual surrounding loop/switch structure. Important symbols/config: many `pr8880_*` cases across `for`, `while`, `do`, nested loops, and switches, plus some intentionally valid inner-loop/switch cases; integration role is control-flow statement context tracking during statement-expression parsing; risk/study note: the main subtlety is that the statement expression itself is not the loop body.

## `sources/llvm-project/clang/test/Sema/m68k-rtdcall.c`
Purpose: validates the `m68k_rtd` calling convention rules, including prototype requirements, variadic prohibition, redeclaration compatibility, pointer types, and attribute misuse. Important symbols/config: runs with and without `-mrtd`, functions `nonvariadic*`, `variadic`, pointer vars `a`..`d`, and invalid attributed variable/argument cases; integration role is target-specific calling-convention semantic checking; risk/study note: behavior differs depending on whether the target default is already `m68k_rtd`, which the dual verification labels capture.
