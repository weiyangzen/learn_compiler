## `sources/llvm-project/clang/test/Sema/attr-modular-format.c`
Purpose: Sema regression test for `modular_format`, mostly validating subject rules, argument shape, duplicate aspects, redeclaration merging, and order-insensitive aspect comparison. Important symbols/config are `%clang_cc1 -verify`, `format(printf, 1, 2)` coupling, and declarations like `same_attr`, `diff_attr*`, `diff_order`, `redecl`; integration role is checking attribute parsing/merging against Clang’s existing format-attribute machinery, with main risk area being canonicalization of aspect lists versus true conflicts.

## `sources/llvm-project/clang/test/Sema/attr-ms-forceinline.c`
Purpose: verifies MSVC-style `[[msvc::forceinline]]` and `[[msvc::forceinline_calls]]` handling in C under both `-fms-extensions` and non-MS mode. Key cases are function-vs-statement placement, ignored-attribute diagnostics, and zero-argument enforcement; integration-wise this is a dialect gate test, and the study note is that statement attributes intentionally redirect users toward the sibling attribute instead of silently accepting misuse.

## `sources/llvm-project/clang/test/Sema/attr-ms-forceinline.cpp`
Purpose: C++ companion to the previous file, adding lambda coverage while keeping the same MS-extension/non-MS split. Important symbols are `lambda_func`, statement calls, and bad argument forms; risk is inconsistent attribute subject handling between ordinary functions, lambdas, and statements in the C++ parser/Sema pipeline.

## `sources/llvm-project/clang/test/Sema/attr-msp430.c`
Purpose: target-specific validation for MSP430 `interrupt(N)` semantics. The test depends on `-triple msp430-unknown-unknown` and checks integer-constant evaluation, arity, required `void(void)` shape, and range bounds `0..63`; integration role is guarding ABI-facing interrupt entry validation, with risk around target-specific bounds and function signature checks drifting.

## `sources/llvm-project/clang/test/Sema/attr-musttail.c`
Purpose: ensures `musttail` in C rejects old-style non-prototype caller/callee functions. Important symbols are `NotAProtoType`, `ProtoType`, and notes suggesting `void` parameter lists; integration role is tail-call correctness enforcement in Sema before IR generation, and the main study point is that prototype-ness is treated as a hard prerequisite.

## `sources/llvm-project/clang/test/Sema/attr-musttail.cpp`
Purpose: minimal C++ test for `[[clang::musttail]]` interacting with `not_tail_called`. `foo1` is marked `not_tail_called`, `foo2` attempts a musttail return, and the expected failure is surfaced as signature incompatibility; risk is diagnostic wording obscuring the real tail-call prohibition source, but the file clearly anchors the regression.

## `sources/llvm-project/clang/test/Sema/attr-naked.c`
Purpose: broad C coverage for `naked` functions, especially the restriction to pure asm-like bodies and the ban on parameter references in inline asm operands. Important cases include subject misuse on variables, bad arguments, non-ASM statements (`return`, declarations, empty statements after asm), and operand references in `t8`/`t9`; integration role is protecting ABI-sensitive naked entry points, with risk concentrated in parsing seemingly-harmless statements that still imply prologue/epilogue needs.

## `sources/llvm-project/clang/test/Sema/attr-naked.cpp`
Purpose: C++ naked-function coverage, focused on member functions and `this` references, plus `__declspec(naked)` behavior under MS compatibility. `Foo::bar` proves `this`-based references are banned, `bar2` shows static member access is allowed, and `Bar` exercises declspec subject rules; integration role is preventing C++-specific hidden state from leaking into naked codegen.

## `sources/llvm-project/clang/test/Sema/attr-no-outline.c`
Purpose: subject/arity test for `[[clang::no_outline]]` in C. The file checks rejection on a variable, acceptance on a function declaration, and rejection of spurious arguments; integration role is narrow but ABI-relevant because outlining suppression affects codegen decisions.

## `sources/llvm-project/clang/test/Sema/attr-no-outline.cpp`
Purpose: C++ mirror of the C `no_outline` subject/arity test. It exists to keep parsing and diagnostics aligned across language modes; risk is low, but it guards against attribute subject drift between C and C++ frontends.

## `sources/llvm-project/clang/test/Sema/attr-nocf_check.c`
Purpose: validates `nocf_check` in C under `-fcf-protection=branch`, including declaration/definition mismatch, function-pointer typing, and no-argument enforcement. Important symbols are `FuncPointerWithNoCfCheck`, `testNoCfCheck`, and `testNoCfCheckMismatch`; integration role is control-flow-protection typing, with main risk being silent type mismatches when attributed and unattributed function pointers mix.

## `sources/llvm-project/clang/test/Sema/attr-nocf_check.cpp`
Purpose: C++ version of `nocf_check` coverage using `[[gnu::nocf_check]]`, with stricter type-placement diagnostics than C. Key study points are function-pointer typedef acceptance, hard errors for applying the attribute to `int`, and mismatch on initialization; this helps validate attributed type propagation in the C++ type system.

## `sources/llvm-project/clang/test/Sema/attr-nodebug.c`
Purpose: checks legal subjects for `nodebug` and rejects argumented forms. The file shows the attribute is valid on variables/functions but not on parameters in this context; integration role is debug-info emission control, and the risk is inconsistent subject classification across declaration kinds.

## `sources/llvm-project/clang/test/Sema/attr-noduplicate.c`
Purpose: basic subject/arity coverage for `noduplicate`. It asserts the attribute belongs on functions only and takes no arguments; integration role is optimization-control Sema gating.

## `sources/llvm-project/clang/test/Sema/attr-noinline.c`
Purpose: C-side subject and arity test for GNU `noinline`. It distinguishes variable misuse from valid function declarations; this is a small gatekeeper test for codegen-affecting attributes.

## `sources/llvm-project/clang/test/Sema/attr-noinline.cpp`
Purpose: large C++ matrix for statement `[[clang::noinline]]`/`[[msvc::noinline]]`, precedence over function-level `always_inline`/`flatten`, ignored placements, and template-instantiation diagnostics. Important symbols include `always_inline_fn`, `flatten_fn`, `baz`, `variadic_baz`, `qux`, and `variadic_qux`; integration role is statement-attribute lowering and diagnostic suppression across templates, with notable risk in phase-1 vs instantiation-time duplicate diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-nomerge-ast.cpp`
Purpose: AST-dump test ensuring `[[clang::nomerge]]` survives redeclarations, inheritance on redecls, and application to function pointers. `FileCheck` expectations focus on `NoMergeAttr` placement in dumped `FunctionDecl`/`VarDecl` nodes; integration role is AST canonicalization rather than pure diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-nomerge.cpp`
Purpose: Sema coverage for `[[clang::nomerge]]` on statements, functions, and variables, including ignored/no-call cases and bad placements. Key cases are statement-call wrapping, rejected arguments, invalid label placement, and warning when applied to a non-function-pointer variable; risk is in distinguishing declaration-vs-statement semantics cleanly.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints-ms.cpp`
Purpose: MS-extension-specific constraint test for `[[clang::nonblocking]]`, especially `__try/__except` and `__declspec(property(...))` accessors. Important symbols are `f1`, `S::x`, `S::nb`, and `S::nb2`; integration role is function-effects analysis reaching through MS-specific syntax, with risk around property getter inference.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.c`
Purpose: C89 constraint test for `nonblocking` on no-prototype functions, explicit `blocking` declarations, and library calls like `longjmp`. Dependencies/config include `-Wfunction-effects` and `<setjmp.h>`; the study note is that lack of a prototype does not automatically make a callee unsafe if its definition is inferably trivial, but explicit `blocking` and known control-transfer functions do.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-constraints.cpp`
Purpose: comprehensive C++ effects-analysis test for `[[clang::nonblocking]]`. It exercises allocation, exceptions, statics, virtual dispatch, template expansion, lambdas/blocks, function pointers, constructors/destructors, default arguments, member initializers, builtins, requires/noexcept skipping, and the warning that nonblocking implies `noexcept`; integration role is the core FXAnalysis surface, and the biggest risk area is missed implicit calls or over-traversal into unevaluated/template-only contexts.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.c`
Purpose: C syntax/semantic gate for `nonblocking`, specifically requiring prototypes in C89. `noproto` and redeclared `f1` show that old-style declarations cannot carry the attribute; this is foundational validation before deeper effects analysis runs.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-sema.cpp`
Purpose: sema-level syntax and redeclaration testbed for `nonblocking`/`nonallocating`/`blocking`/`allocating`, including subject placement, argument counts, type conversions, virtual overrides, redeclarations, overloads, and computed boolean arguments. Important symbols are `type_conversions`, `PTMF`, `Base`/`Derived`, and templated `ambiguous`; risk is high because these attributes affect both declaration merging and attributed function-pointer types.

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-syntax.cpp`
Purpose: AST-shape test for where `nonblocking`/`blocking`/`nonallocating`/`allocating` attach in declarations, typedefs, fields, blocks, lambdas, and dependent expressions. It depends on `-ast-dump` plus `FileCheck`; integration role is proving canonical attributed types and override propagation, which is critical for later effect analysis and type conversion diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-nonnull.c`
Purpose: narrow test for `nonnull` argument indexing and the “no pointer arguments” warning path. `f1` stresses a long parameter index list, while `f2` checks empty `nonnull()` on a pointerless function; study note: this is mainly parser/semantic bounds coverage, not call-site checking.

## `sources/llvm-project/clang/test/Sema/attr-nonstring.c`
Purpose: extensive diagnostics test for `nonstring` suppressing the “unterminated string initialization” suggestion on character arrays and members. Important symbols are `bar`, `StructWithArrays`, deeply nested aggregate initializers, and misuse cases on functions/non-char arrays/pointers; integration role is warning quality for C vs C++ compatibility modes, with risk in recursive aggregate traversal and in distinguishing genuine overflow from “missing terminator only” cases.

## `sources/llvm-project/clang/test/Sema/attr-nonstring_safe.c`
Purpose: complementary “safe” cases showing when C accepts exact-size arrays containing embedded `\0` while C++ rejects them more strictly. The file also checks alternate character encodings, list initialization, and zero-length arrays; study note: this is a language-mode diagnostics boundary test, not attribute parsing proper.

## `sources/llvm-project/clang/test/Sema/attr-noreturn.c`
Purpose: broad C coverage for `noreturn`, including K&R declarations, bad subjects, bad arguments, diagnostics promoted to error, pointer/function-pointer placements, and control-flow warnings on returning definitions. Important symbols are `f0`–`f10`, `fp`, `fps`, `ifps`; integration role is CFG/control-flow validation and attributed function-type propagation.

## `sources/llvm-project/clang/test/Sema/attr-notail.c`
Purpose: validates `not_tail_called` compatibility rules and basic subject/arity checks. The key cases are incompatibility with `always_inline`, rejection on variables, and no-argument enforcement; ABI relevance is direct because it constrains tail-call optimization.

## `sources/llvm-project/clang/test/Sema/attr-nothrow.c`
Purpose: regression test for `nothrow` declaration merging in C, especially avoiding assertion failures when exception specs appear during merge. It uses both `-verify` and `-ast-dump`; integration role is ensuring the attribute is preserved on redeclarations without C-specific type-merge crashes.

## `sources/llvm-project/clang/test/Sema/attr-only-in-default-eval.cpp`
Purpose: verifies `available_only_in_default_eval_method` is restricted to typedefs/type aliases. It probes invalid attachment to classes, structs, functions, and type positions; study note: this is mostly subject-placement enforcement for a niche attribute.

## `sources/llvm-project/clang/test/Sema/attr-osobject.cpp`
Purpose: semantic validation for OSObject ownership attributes such as `os_returns_retained`, `os_returns_not_retained`, `os_consumed`, `os_consumes_this`, and out-parameter variants. Important symbols are `S`, pointer-returning methods/functions, and `S**`/`S*&` out parameters; integration role is static ownership modeling, with risk around pointer-shape recognition through typedefs, cv-qualifiers, and member/static distinctions.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior-constexpr.cpp`
Purpose: constexpr-focused test for experimental overflow-behavior types (`__ob_wrap`, `__ob_trap`) in arithmetic and template deduction. `add`, `sub`, `preinc`, `postinc`, and deduction helpers validate wrap semantics vs constant-evaluation rejection on trap types; integration role is constant interpreter and attributed-integer type identity.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior-format-strings.c`
Purpose: ensures overflow-behavior integer typedefs participate in `printf`/`scanf` format checking as their underlying integer types. Important symbols are `wrap_int`, `no_trap_long`, `wrap_byte`, `safe_longlong`; risk is false positives if format analysis forgets to strip or compare the overflow-behavior wrapper correctly.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior-off.c`
Purpose: single-case guard that `overflow_behavior` is ignored unless the experimental feature flag is enabled. Integration role is feature-gating and warning quality rather than deep semantics.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior-templates.cpp`
Purpose: template/overload-resolution coverage for overflow-behavior types. It shows explicit overloads for `int`, `__ob_wrap int`, and `__ob_trap int`, specialization fallback to generic templates when only the underlying type is specialized, and warnings on implicit conversions that discard behavior; study note: type identity is intentionally stronger than mere underlying-type equivalence.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior.c`
Purpose: large C semantics test for experimental overflow-behavior types, covering attribute parsing, arithmetic warnings, pointer compatibility, function-boundary conversions, constant conversion, typedef merging, conflicting/duplicate behavior specs, pointer arithmetic, and specifier-vs-attribute conflicts. Important symbols include `ok_wrap`, `imp_disc_test`, `test_obt_pointer_compatibility`, `test_pointer_arithmetic_crash_fix`; integration role is core C typing/implicit conversion logic for a new integer ABI surface, with high risk around canonical type merging and pointer qualification rules.

## `sources/llvm-project/clang/test/Sema/attr-overflow-behavior.cpp`
Purpose: C++ counterpart to the previous file, adding overload ambiguity, templates, casts, constexpr narrowing, canonical-type checks, and data-member support. Key cases are `TestOverload`, `func` overloads, forbidden `static_cast` to OBT pointers, and `DataMembers`; risk centers on C++ overload resolution and initialization semantics treating OBTs neither as plain ints nor as unrelated opaque types.

## `sources/llvm-project/clang/test/Sema/attr-ownership.c`
Purpose: validates `ownership_takes`, `ownership_returns`, and `ownership_holds` argument counts, bounds, subject restrictions, parameter type requirements, and merge compatibility. Important symbols are `f1`–`f22`; integration role is ownership contract checking, with risk in multi-argument index validation and redeclaration merging of attribute class/index pairs.

## `sources/llvm-project/clang/test/Sema/attr-ownership.cpp`
Purpose: tiny C++ regression for conflicting `ownership_returns` indices on a member function. It exists mainly to ensure C++ method declarations hit the same merge diagnostics as C functions.

## `sources/llvm-project/clang/test/Sema/attr-preferred-type.cpp`
Purpose: parser/Sema test for `[[clang::preferred_type(T)]]` on bit-fields. It covers valid enum/bool cases and malformed forms with missing/extra arguments; integration role is debug/type-preference metadata attachment for bit-fields, with risk mostly in attribute parsing.

## `sources/llvm-project/clang/test/Sema/attr-print-zos.c`
Purpose: AST-printer test for z/OS pointer-width qualifiers such as `__ptr32`. It depends on `-ast-print -fzos-extensions` and checks canonical pretty-printing for variables and function signatures; this is ABI-printing coverage rather than diagnostics.

## `sources/llvm-project/clang/test/Sema/attr-print.c`
Purpose: generic AST-printer coverage for GNU attributes, `__declspec`, pointer-width/ownership qualifiers, availability spelling normalization, and asm labels. `FileCheck` asserts printed source form for declarations like `aligned`, `const`, `__ptr32/__ptr64`, and `availability(macos, ...)`; integration role is source regeneration/canonical spelling fidelity.

## `sources/llvm-project/clang/test/Sema/attr-read-only-placement.cpp`
Purpose: semantic test for `enforce_read_only_placement` on classes/structs, warning on objects that cannot live in read-only storage. Important cases are globals, arrays, local statics, forward declarations, inheritance/wrappers, mutable members, non-constexpr constructors, and documented `FIXME` gaps; integration role is storage-placement analysis, and study notes highlight intentionally unimplemented cases like heap/stack instances and transitive wrappers.

## `sources/llvm-project/clang/test/Sema/attr-regparm.c`
Purpose: target-specific validation for `regparm(N)` on i386 Darwin. It checks integer-constant/range rules, redeclaration conflicts, and GNU attribute spelling/placement quirks; integration role is ABI-affecting calling-convention enforcement.

## `sources/llvm-project/clang/test/Sema/attr-retain.c`
Purpose: tests `retain` subject rules and merging, especially on non-ELF targets where it is allowed for portability with `used`. Important symbols are retained globals, static locals, retained functions `f0`/`f1`/`f2`, and the `tentative` variable redeclaration chain; risk is subtle linkage/storage-duration filtering.

## `sources/llvm-project/clang/test/Sema/attr-returns-twice.c`
Purpose: basic validation of `returns_twice` subject/arity rules across functions, variables, and typedef’d function pointers. Integration role is control-flow attribute gating for setjmp-like functions.

## `sources/llvm-project/clang/test/Sema/attr-riscv-rvv-vector-bits.c`
Purpose: exhaustive target-specific test for `riscv_rvv_vector_bits`, defining fixed-length RVV typedefs from scalable RVV types and comparing them with GNU vectors. Important content includes many typedef matrices, size/alignment `_Static_assert`s, implicit cast tests, ambiguity errors mixing GNU/scalable/fixed vectors, overloadable calls, vector initialization, and generated arithmetic/comparison ops; integration role is substantial ABI/type-system coverage for fixed-length RVV lowering, with major risk around canonical type equivalence and expression result selection.

## `sources/llvm-project/clang/test/Sema/attr-section.c`
Purpose: Mach-O `section("seg,sec")` validation and redeclaration/type-conflict checks. Important cases cover non-string args, malformed specifiers, local-variable misuse, redeclaration mismatch, section type conflicts between functions and variables, and redeclared globals; integration role is object-file section metadata correctness.

## `sources/llvm-project/clang/test/Sema/attr-selectany.c`
Purpose: Windows-focused `selectany` subject/linkage test across several triples. It checks extern-with-initializer behavior and rejects use on functions; ABI relevance is COMDAT/linker semantics.

## `sources/llvm-project/clang/test/Sema/attr-self-alias.c`
Purpose: single regression for detecting alias cycles when a symbol aliases itself. Integration role is early rejection of invalid alias graphs before LLVM IR emission.

## `sources/llvm-project/clang/test/Sema/attr-sentinel.c`
Purpose: call-site diagnostic coverage for `__sentinel__` on variadic functions and function pointers. Important symbols are `foo1`, `foo5`, `foo6`, `foo7`, pointer vars `b/z/y`, and macro `FOOMACRO`; risk is off-by-one interpretation of sentinel position and macro-expanded call handling.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-last-field.c`
Purpose: semantic checks for `sized_by(field)` on struct members, especially field lookup rules, same-struct requirements, integer-type requirements, and unsupported applications to arrays/non-pointers/function pointees. Important symbols are the many negative structs plus incomplete/void/function-pointer pointee examples; integration role is bounds-safety annotation validation, with risk around name lookup across anonymous/nested structs and late parsing.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-off.c`
Purpose: demonstrates the effect of enabling or disabling experimental late parsing for `sized_by` in declaration position. Under `NEEDS_LATE_PARSING`, `buf __sized_by(count)` before `count` fails; otherwise the reordered declaration succeeds, making this a focused parser-timing regression.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-late-parsed-struct-ptrs.c`
Purpose: late-parsed `sized_by` coverage for struct member pointers, contrasting declaration-position success with type-position failures that still are not late parsed. Important groups cover complete/incomplete/void/function-pointer pointees, structs with flexible array members, anonymous subobjects, and TODO-marked type-attribute cases; study note: this file is explicitly documenting current parser limitations, not just intended semantics.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-last-field.c`
Purpose: same semantic matrix as `attr-sized-by-last-field.c`, but for `sized_by_or_null(field)`. Integration role is bounds-safety validation for nullable buffers; risks and study points mirror `sized_by`, with the same nested-struct lookup and pointee-size restrictions.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-late-parsed-off.c`
Purpose: parser-timing regression for `sized_by_or_null`, analogous to the non-nullable version. It shows declaration-order sensitivity disappears only when late parsing is available or unnecessary.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-late-parsed-struct-ptrs.c`
Purpose: late-parsed `sized_by_or_null` coverage for struct member pointers. It mirrors the `sized_by` late-parsed file: declaration-position uses succeed where intended, type-position uses remain TODO/failing, and flexible-array/function-pointee restrictions are enforced.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs-sizeless-types.c`
Purpose: ARM64-specific negative test proving `sized_by_or_null` rejects pointers to sizeless element types like `__SVInt8_t`, and also rejects use on a raw sizeless field. Integration role is bounds-safety interaction with SVE sizeless types.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs.c`
Purpose: main semantics test for `sized_by_or_null` on struct pointer members in both declaration and type positions. Important content covers complete/incomplete/void/function-pointer pointees, flexible-array-member pointees, anonymous structs, nested pointers, and mistaken use on arrays/non-pointers; risk is the current declaration-attribute parsing loophole that still allows some nested/type-position patterns.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-vla-sizeless-types.c`
Purpose: negative test showing `sized_by_or_null` does not apply to arrays, especially arrays of sizeless SVE types. It is a small guard against mixing pointer-only bounds annotations with VLA/sizeless array forms.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-struct-ptrs-sizeless-types.c`
Purpose: non-nullable counterpart to the sizeless-type negative test above. It confirms `sized_by` rejects both pointer-to-sizeless and direct sizeless fields.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-struct-ptrs.c`
Purpose: primary `sized_by` struct-member semantics test in normal parsing mode. It covers valid declaration/type-position examples, invalid function/flexible-array pointees, anonymous subobjects, nested pointers, and wrong-type applications; integration role is baseline bounds-safety annotation behavior, with explicit TODOs documenting currently-overpermissive type-position parsing.

## `sources/llvm-project/clang/test/Sema/attr-sized-by-vla-sizeless-types.c`
Purpose: negative coverage for `sized_by` on arrays of sizeless SVE types. Like the `_or_null` version, it guards the pointer-only subject rule and array element completeness checks.

## `sources/llvm-project/clang/test/Sema/attr-standalonedebug.cpp`
Purpose: subject/arity coverage for `standalone_debug`, with separate C++ and C expectations. It proves the attribute is class-only in C++ and ignored in C; integration role is debug-info metadata gating.

## `sources/llvm-project/clang/test/Sema/attr-swiftcall.c`
Purpose: semantic validation for `swiftcall`/`swiftasynccall` calling conventions and companion parameter attributes like `swift_indirect_result`, `swift_error_result`, `swift_context`, and `swift_async_context`. Important cases are incompatibility with variadics, unprototyped functions, vectorcall, parameter ordering, and pointer-type requirements; integration role is ABI-significant calling-convention checking for Swift interop.

## `sources/llvm-project/clang/test/Sema/attr-target-clones-aarch64.c`
Purpose: AArch64 multiversioning test for `target_clones`, including feature-string parsing, compatibility with `target_version`, redeclaration matching, duplicate/empty/default handling, first-use restrictions, `main` prohibition, and `priority=` parsing. Important symbols are `redecl*`, `redef*`, `dup*`, `mv_after_use`, and priority examples; risk is feature-list canonicalization and version deduplication across reordered strings.

## `sources/llvm-project/clang/test/Sema/attr-target-clones.c`
Purpose: x86 multiversioning coverage for `target_clones`, focusing on the required `default` target, interactions with `target`, redeclaration/redefinition matching, duplicate entries, empty entries, first-use restriction, overloading conflicts, and incompatibility with `overloadable`. Important symbols are `redecl*`, `redef*`, `dupes`, `mv_after_use`, and `good_overload*`; integration role is function multiversioning Sema before backend dispatch generation.

## `sources/llvm-project/clang/test/Sema/attr-target-loongarch.c`
Purpose: target-attribute diagnostics for LoongArch, where function multiversioning is unsupported and feature/CPU strings are tightly validated. It checks `target("default")`, invalid `arch=`, unsupported `+/-feature` syntax, duplicate `arch=`, and bad `tune=` CPU names; ABI relevance is target-feature parsing only.

## `sources/llvm-project/clang/test/Sema/attr-target-mv-bad-target.c`
Purpose: negative test proving `target(...)` multiversioning is rejected on unsupported targets (`arm-none-eabi`). It uses redeclarations with different targets plus a `default` definition; integration role is preventing accidental multiversioning enablement on unsupported backends.
