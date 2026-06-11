## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-none.c`
Purpose: negative Sema coverage for Armv6-M, where exclusive load/store builtins are entirely unavailable. The `RUN` line fixes `thumbv6m` and `-verify`, and the four helpers exercise `__builtin_arm_ldrex`, `strex`, `ldrexd`, and `strexd` across several pointee types. Integration role: this is architecture-gating coverage for Clang’s ARM builtin availability checks, not IR/codegen. Risk/study note: all cases expect the same architecture-level error, so this file mainly guards target feature rejection rather than type-system nuances.

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive.c`
Purpose: broad Armv7-A semantic validation for exclusive/acquire-release builtins and `clrex`. Important symbols are `test_ldrex`, `test_strex`, `test_ldrexd`, `test_strexd`, `test_ldaex`, `test_stlex`, plus `struct Simple`; they cover valid scalar/pointer cases, wrong aggregate usage, qualifier drops, arity errors, and 8-byte-only constraints for the `*xd` variants. Dependencies/config: `-triple armv7`, Clang’s `-verify` annotations, and ARM builtin typing rules. Risk/study note: this file mixes feature checks with detailed argument typing, so it is a good map of which diagnostics come from target size rules versus generic atomic-builtin pointer validation.

## `sources/llvm-project/clang/test/Sema/builtins-arm.c`
Purpose: catch semantic checks for a large ARM builtin surface beyond exclusives: `__clear_cache`, ABI-sensitive `__builtin_va_list`, barrier/prefetch immediates, coprocessor builtins requiring constant integers, DSP/saturation/vector ACLE builtins, and VFP rounding-mode ranges. Dependencies/config: runs twice on `armv7`, once default ABI and once `apcs-gnu`, and includes `<arm_acle.h>` for vector typedefs like `int16x2_t`. Integration role: validates Sema’s builtin signatures, constant-expression enforcement, ABI-dependent builtin types, and range diagnostics. Risk/study note: the file is dense and intentionally heterogeneous; reading by function family (`test6`, `test_9_*`, `test_VFP`) is the easiest way to separate signature checking from target/ABI behavior.

## `sources/llvm-project/clang/test/Sema/builtins-arm64-exclusive.c`
Purpose: AArch64/iOS semantic coverage for exclusive/acquire-release builtins where `__int128` is accepted and no `*xd`-only variants are present. `test_ldrex`, `test_strex`, `test_ldaex`, `test_stlex`, and `test_clrex` mirror the ARM32 structure but focus on argument typing, qualifier diagnostics, and arity. Dependencies/config: `-triple arm64-apple-ios7.0` with `-verify`. Study note: compared with the ARM32 file, the notable difference is widened valid element types on arm64; this file is useful for spotting target-specific builtin signature tables.

## `sources/llvm-project/clang/test/Sema/builtins-arm64-mte.c`
Purpose: semantic validation for ARMv8.5-A Memory Tagging Extension intrinsics exposed via `<arm_acle.h>`. Important symbols cover `__arm_mte_create_random_tag`, `increment_tag`, `exclude_tag`, `get_tag`, `set_tag`, and `ptrdiff`, with C/C++-split expectations for qualifier-preserving return types and one `NO_MTE` fallback ensuring feature gating emits “needs target feature mte”. Dependencies/config: arm64 ARM EABI triple, `+mte`, dual C/C++ runs, `<stddef.h>`, and `<arm_acle.h>`. Risk/study note: this file is mostly about exact type-category checking on pointer-like builtins; qualifier propagation and “null or pointer” rules are the key semantic details.

## `sources/llvm-project/clang/test/Sema/builtins-arm64.c`
Purpose: compact AArch64 builtin diagnostics for cache clear, memory barriers, prefetch/range-prefetch, and `__builtin_arm_trap`. Configuration is `arm64-apple-ios`, with one mode that predeclares `__clear_cache` to ensure builtin and declaration interoperate. Integration role: checks constant range enforcement and argument count/type handling for arm64-specific builtin spellings. Study note: `test_trap` is notable because out-of-range constants can warn via implicit conversion before constant-range logic fully rejects the call.

## `sources/llvm-project/clang/test/Sema/builtins-bpf.c`
Purpose: verify BPF-specific reflection/preservation builtins for fields, types, and enum values. Important symbols are `__builtin_preserve_field_info`, `__builtin_preserve_type_info`, and `__builtin_preserve_enum_value`, exercised on structs, unions, typedefs, anonymous enums, and invalid non-field/non-constant cases. Dependencies/config: `bpf-pc-linux-gnu` plus DWARF v4, which matters because these builtins feed BPF CO-RE/debug metadata workflows. Risk/study note: the main semantic boundary is “expression shape” rather than normal C typing; field-access form and valid enum-value provenance are what this test protects.

## `sources/llvm-project/clang/test/Sema/builtins-decl.c`
Purpose: ensure Clang accepts explicit user declarations matching certain builtin names used by mingw-w64 headers. Symbols are x86 CRC32 builtins and `ffs` family declarations, with no diagnostics expected on MinGW 32/64-bit triples. Integration role: guards builtin redeclaration compatibility with system headers. Study note: this is a header-interop regression test, not a semantic usage test.

## `sources/llvm-project/clang/test/Sema/builtins-elementwise-math.c`
Purpose: exhaustive Sema coverage for the generic `__builtin_elementwise_*` family across integer, floating, vector, enum, `_BitInt`, address-space-qualified, and const-qualified operands. Important symbols are the vector typedefs (`float4`, `int3`, etc.) and a long set of per-builtin test functions covering arity, exact-type matching, category restrictions, deprecated aliases (`max`/`min`), vector lane-count compatibility, and return-type preservation. Dependencies/config: C99 on x86_64 Darwin, ext-vector types, and `-pedantic -verify`. Risk/study note: the file is effectively a semantic spec for these builtins; the most important pattern is that Clang usually requires identical operand types rather than usual arithmetic conversions.

## `sources/llvm-project/clang/test/Sema/builtins-gnu-mode.c`
Purpose: confirm that common GNU/POSIX library identifiers can still be used as plain variables in C99 without builtin-name conflicts. It has no executable logic and expects no diagnostics. Integration role: protects frontend name lookup / builtin fallback behavior in GNU mode. Study note: this is a namespace collision regression test.

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v55.c`
Purpose: negative feature-gating test for Hexagon builtins introduced after v55. `builtin_needs_v60`, `builtin_needs_v62`, and `builtin_needs_v65` are conditionally compiled with macros to assert specific “needs target feature” errors when the CPU is `hexagonv55`. Dependencies/config: `hexagon-registered-target`, `-target-cpu hexagonv55`, and macro-controlled variants. Study note: this is a minimal target-feature matrix slice, focused only on availability diagnostics.

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v60.c`
Purpose: same Hexagon feature matrix one step forward: v60 builtin now allowed, v62/v65 still rejected. Configuration mirrors the v55 file but with `-target-cpu hexagonv60`. Integration role: together with sibling files, this forms monotonic coverage of builtin enablement by CPU level. Study note: the structure makes diffing feature thresholds straightforward.

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v62.c`
Purpose: feature matrix for Hexagon v62 where both v60 and v62 builtins succeed but v65 remains gated. Configuration is identical aside from `-target-cpu hexagonv62`. Study note: these tiny files are valuable because each isolates one feature boundary, which keeps failures easy to localize.

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v65.c`
Purpose: positive end-state for the prior Hexagon matrix; all three builtin families should be accepted on `hexagonv65`. It expects no diagnostics and uses `-fsyntax-only`. Integration role: confirms the highest feature set fully unlocks the builtin surface covered by the lower-threshold tests.

## `sources/llvm-project/clang/test/Sema/builtins-hvx-none.c`
Purpose: negative availability checks for Hexagon HVX vector builtins when no HVX feature is enabled. Important symbols are the explicit 128-byte/256-byte vector typedefs aliased to `HVX_Vector` and `HVX_VectorPair`, plus one builtin per HVX version tier (`hvxv60`, `hvxv62`, `hvxv65`). Dependencies/config: Hexagon target without HVX features, macro-selected subtests. Study note: unlike the scalar Hexagon files, these also validate that the frontend accepts the HVX vector typedef forms themselves.

## `sources/llvm-project/clang/test/Sema/builtins-hvx-v60.c`
Purpose: HVX availability matrix at `hvxv60`: v60 builtin accepted, v62/v65 rejected. Configuration adds `+hvx-length128b` and `+hvxv60` on `hexagonv60`. Integration role: target-feature gating for vector builtins, parallel to the scalar Hexagon series.

## `sources/llvm-project/clang/test/Sema/builtins-hvx-v62.c`
Purpose: HVX availability matrix at `hvxv62`, allowing v60 and v62 builtin calls while rejecting v65-only functionality. Dependencies/config: `+hvx-length128b` and `+hvxv62`. Study note: these HVX tests are narrow but ABI-relevant because the vector types and builtin enablement are tightly coupled.

## `sources/llvm-project/clang/test/Sema/builtins-hvx-v65.c`
Purpose: positive HVX endpoint where all tested HVX builtins are legal on `hvxv65`. Important symbols are the same vector typedefs and three wrapper functions. Integration role: confirms the full feature set eliminates earlier gating diagnostics.

## `sources/llvm-project/clang/test/Sema/builtins-memcpy-inline.cpp`
Purpose: C++ semantic tests for `__builtin_memcpy_inline`, including feature detection via `__has_builtin`. It covers invalid argument types, nullability warnings conditioned on constant zero size, requirement that size be a constant integer except in uninstantiated templates, implicit array-to-pointer conversions, and arity diagnostics. Integration role: enforces frontend-only contracts for a builtin that is intended to inline fixed-size copies. Study note: the template case is the subtle one; Clang intentionally defers evaluating dependent sizes.

## `sources/llvm-project/clang/test/Sema/builtins-memset-inline.cpp`
Purpose: sibling test for `__builtin_memset_inline`, with the same themes: feature macro presence, invalid destination typing, null-destination warning suppression for zero size, constant-size enforcement, templates, conversions, and arity. Dependencies/config: C++ `-verify`. Study note: compared with `memcpy_inline`, this file is smaller because only the destination is pointer-typed.

## `sources/llvm-project/clang/test/Sema/builtins-microsoft-arm64.c`
Purpose: validate Microsoft ARM64 intrinsic spellings from `<intrin.h>` under MS-compat mode. Important symbols are `__break`, `__hlt`, `__getReg`, `_ReadStatusReg`, `_WriteStatusReg`, and `__sys`, with tests for constant-integer requirements, numeric ranges, and one noted superfluous return value on `__sys`. Dependencies/config: `arm64-windows`, `-fms-compatibility`, `-ffreestanding`. Study note: this is compatibility-layer coverage, ensuring Clang’s builtin surface matches MSVC header expectations closely enough for Windows ARM64 code.

## `sources/llvm-project/clang/test/Sema/builtins-mips-features.c`
Purpose: negative target-feature checks for MIPS DSP, DSP R2, and MSA builtins. Symbols include `__builtin_mips_addu_qb`, `lwx`, `absq_s_qb`, `subuh_r_qb`, and `__builtin_msa_*`; each must emit a “please use -m…” diagnostic on a plain `mips64` triple. Integration role: availability gating for MIPS ASE-specific builtins. Study note: this file is a clean example of feature-name-specific diagnostic wording.

## `sources/llvm-project/clang/test/Sema/builtins-overflow.c`
Purpose: semantic checks for overflow builtins, especially `__builtin_add_overflow` and `__builtin_mul_overflow`. It verifies operand/result type categories, non-const result-pointer rejection, arity, and special `_BitInt` support boundaries: signed operands above 128 bits are rejected while unsigned can be accepted if the implementation width permits. Integration role: protects builtin typing and recent `_BitInt` behavior. Study note: the `_BitInt` blocks are the highest-value part because they encode width-sensitive policy, not just generic integer checks.

## `sources/llvm-project/clang/test/Sema/builtins-ppc-crypto.c`
Purpose: PowerPC crypto builtin range and constness checks for “future” CPUs. Important symbols are `__builtin_dmsha2hash`, `dmsha3hash`, `dmxxshapad`, and the SHA3/SHAKE padding builtins, each tested for out-of-range immediates and non-constant arguments using PPC vector/matrix-like types (`__dmr2048`, `__dmr1024`, `__vector_pair`). Dependencies/config: big- and little-endian PPC64 triples with `-target-cpu future`. Study note: this file is almost entirely immediate-operand validation rather than type matching.

## `sources/llvm-project/clang/test/Sema/builtins-ppc-deeply-compressed-weights-error.c`
Purpose: negative semantic coverage for Altivec helper APIs related to deeply compressed weights. It includes `<altivec.h>` and tests both C wrapper overload typing (`vec_uncompresshn`, `vec_unpack_hsn_to_byte`) and builtin-backed immediate constraints for unpack helpers such as `vec_unpack_int4_to_bf16` and `vec_unpack_int8_to_fp32`. Integration role: ensures header-layer wrappers surface clear frontend diagnostics and notes. Study note: many diagnostics are anchored in `altivec.h` parameter notes, so this file is also a header UX test.

## `sources/llvm-project/clang/test/Sema/builtins-reduction-math.c`
Purpose: semantic coverage for reduction builtins like `__builtin_reduce_max/min/add/mul/xor/or/and` and floating reductions such as `__builtin_reduce_assoc_fadd` and `__builtin_reduce_in_order_fadd`. Important symbols are the vector typedefs and one test per builtin family checking vector-only requirements, integer-vs-float restrictions, arity, and result typing. Integration role: this is the reduction counterpart to `builtins-elementwise-math.c`. Study note: the distinction between generic vector reductions and floating-only reductions is the main rule set to remember.

## `sources/llvm-project/clang/test/Sema/builtins-wasm.c`
Purpose: semantic validation for WebAssembly reference-type and table builtins, plus function-pointer signature testing. Important symbols include `__builtin_wasm_ref_null_*`, `ref_is_null_extern`, table size/grow/fill/copy builtins, and `__builtin_wasm_test_function_pointer_signature`; the file uses `_Generic` static assertions to check return types and `MULTIVALUE` to gate ABI-specific rejections for struct parameter/return function pointers. Dependencies/config: `wasm32`, `+reference-types`, optional experimental multivalue ABI. Risk/study note: this file tests both exotic builtin argument categories (“WebAssembly table”, `externref`) and ABI-level restrictions on indirect call signatures.

## `sources/llvm-project/clang/test/Sema/builtins-x86.c`
Purpose: x86/x86_64 semantic tests for builtin immediate ranges, invalid rounding controls, gather scale constraints, 32-bit-only builtin rejection, and constant-integer requirements. Important symbols are SSE/AVX compare builtins, `vpcom*`, `getmant*`, gather/shld/shrd builtins, and LWP builtins. Dependencies/config: `x86_64-apple-darwin`, so `readeflags_u32`/`writeeflags_u32` are deliberately unavailable. Study note: this file is mostly “immediate operand validator” coverage for a wide SIMD builtin surface.

## `sources/llvm-project/clang/test/Sema/builtins-x86.cpp`
Purpose: C++ template-instantiation regression test ensuring dead branches with invalid immediates do not eagerly diagnose when a template computes the valid value. The single `test<Imm>` template wraps `__builtin_ia32_pshuflw` in a compile-time branch and explicitly instantiates `Imm` from 0 to 7. Integration role: protects constant-evaluation and deferred-diagnostic behavior in templated builtin calls. Study note: there is no negative expectation here; the absence of diagnostics is the regression target.

## `sources/llvm-project/clang/test/Sema/builtins-x86_64.c`
Purpose: negative test on an `i386` triple verifying that x86_64-only builtin spellings are unknown rather than merely ill-typed. It declares vector aliases and then calls many `*_64` builtins, each expected to produce “use of unknown builtin”. Integration role: this complements positive feature/range tests by ensuring target builtin registration itself is scoped correctly. Study note: every failure is at name-lookup/registration level, not semantic argument checking.

## `sources/llvm-project/clang/test/Sema/builtins.c`
Purpose: broad generic builtin-semantic regression suite covering FP classification builtins, CFString maker, GCC atomics, `__builtin_constant_p`, fortified libc builtins, Microsoft builtin absence in plain C, C++-only builtins rejected in C, `_BitInt` with atomics, `__builtin_launder`, `__builtin_complex`, `__builtin_isfpclass`, and more. Dependencies/config: i686 Darwin, pedantic mode, fortified-size warnings, and several warning toggles. Integration role: this is a grab-bag Sema safety net for long-standing builtin behavior and diagnostics. Risk/study note: because it spans unrelated builtin families, the file is best read as independent micro-regressions rather than a coherent subsystem.

## `sources/llvm-project/clang/test/Sema/c++-keyword-in-c.c`
Purpose: ensure C mode warns when identifiers conflict with C++ keywords while C++ mode rejects them as syntax/semantic errors. It tests globals, struct members, enumerators, tags, function names, parameters, alternative operator keywords, and conditionally-keyword cases (`module`, `import`, etc.). Dependencies/config: multiple `-verify` modes for C with warnings, plain C with no warnings, and C++2c with hard errors. Integration role: this is parser and diagnostic policy coverage for cross-language compatibility warnings. Study note: the file intentionally duplicates many cases in different declaration contexts because parser recovery differs per context.

## `sources/llvm-project/clang/test/Sema/c11-typedef-redef.c`
Purpose: C11 typedef redefinition rules, especially for variably modified types. Top-level simple typedef redeclarations are accepted, but inside `f(int N)` repeated typedefs of `int[N]` and aliases to such VLAs must error as redefinitions of variably modified types. Integration role: type system and scope-rule coverage for C11. Study note: the important distinction is ordinary compatible typedef redeclaration versus VLA-based typedefs, which carry runtime-dependent identity.

## `sources/llvm-project/clang/test/Sema/c23-decl-in-prototype.c`
Purpose: C23-specific rule change for declarations inside prototypes: only incomplete tag declarations should warn for invisibility, while complete inline definitions are tolerated if compatible. `f` warns on `struct Incomplete`, `g` is accepted with an inline complete definition, and the later `complicated`/`also_complicated` cases test nested tag compatibility by field name. Integration role: parser/type-merging coverage for new C23 prototype semantics. Study note: nested tag identity, not just outer struct name, is what drives the incompatibility diagnostic.

## `sources/llvm-project/clang/test/Sema/c23-delayed-typo-correction-crashes.c`
Purpose: crash-regression coverage for C23 parsing/typo-correction paths. `GH139913_test` checks that an undeclared macro-like identifier in a variadic call reports undeclared identifiers and expected-expression errors instead of crashing, while `GH137867_test` combines `_Atomic` member misuse with undeclared `atomic_load`. Integration role: defensive parser/Sema stability test. Study note: the value is in surviving bad syntax/lookup combinations, not in subtle standards behavior.

## `sources/llvm-project/clang/test/Sema/c23-fixed-underlying-enum.c`
Purpose: verify C23 fixed-underlying-type enum typing semantics via `_Generic` and `typeof`. The `t1`–`t4` blocks compare anonymous enums with no fixed type, fixed `: int` enums, enums forced by large negative values, and matching fixed-underlying declarations. Integration role: frontend type identity coverage for new C23 enum forms. Study note: the file demonstrates that fixed underlying types affect type identity much more strictly than traditional anonymous-enum integer compatibility.

## `sources/llvm-project/clang/test/Sema/c23-switch.c`
Purpose: ensure `auto`/`__auto_type` deduction preserves enum type sufficiently for `-Wswitch` exhaustiveness in C23. `test1`–`test3` all build a value from `E0` and switch over it, expecting the unhandled-enum-value warning. Integration role: this ties new C23 type-deduction syntax back into existing switch-analysis diagnostics. Study note: the subtle point is that flow through `__auto_type` variables should not decay into plain integer handling.

## `sources/llvm-project/clang/test/Sema/c23-varargs.c`
Purpose: validate `__builtin_c23_va_start` and the C23 `va_start` macro behavior versus pre-C23 modes. Important coverage includes minimum/maximum arity, optional second argument, warning when the second argument is not the last named parameter, and split expectation sets for older standards where the builtin is unknown and the macro form diagnoses at preprocessing level. Dependencies/config: C23 and C17, multiple triples, freestanding mode, and `<stdarg.h>`. Study note: this file is mainly about language-version-dependent diagnostics, not ABI layout.

## `sources/llvm-project/clang/test/Sema/c2x-attr.c`
Purpose: tiny extension/compatibility test for empty C23 attribute syntax `[[]]`. In C2x mode before C23 compatibility it warns as pre-C23-incompatible; in C17 it warns as a C23 extension. Integration role: parser acceptance and standards-warning coverage for the new attribute syntax.

## `sources/llvm-project/clang/test/Sema/c2x-auto.c`
Purpose: large semantic suite for C2x `auto` type deduction. It covers required initializers, deduction from casts/compound literals/string literals, qualifier stripping, pointer declarators as a Clang extension, array and initializer-list rejection, `nullptr`, shadowing/self-reference, `typeof` interactions, GNU statement expressions, and invalid usage in function return/prototype positions. Integration role: this is effectively the C frontend spec test for C2x `auto`. Risk/study note: many accepted cases still produce extension warnings, so this file documents both the standard core and Clang-specific affordances.

## `sources/llvm-project/clang/test/Sema/c2x-bool.c`
Purpose: C2x boolean literal/type coverage for `true`, `false`, and `bool`. It uses `_Generic`, arithmetic promotions, bit-field promotion, pointer/null conversion warnings, array sizes, and preprocessor `#if` checks to prove these tokens behave as built-in boolean constants. Integration role: language core typing and preprocessing consistency test. Study note: the promotion checks (`+true`, `+s.b`) are the most informative details.

## `sources/llvm-project/clang/test/Sema/c2x-expr-range.c`
Purpose: regression tests for extreme shift-count expressions in C2x, especially with wide integer literals and `_BitInt`. It verifies that huge shift counts produce warnings rather than assertions, while valid 128-bit shifts remain quiet. Integration role: constant-range analysis robustness. Study note: the main behavior under test is safe diagnostic emission when the shift amount itself exceeds normal host integer widths.

## `sources/llvm-project/clang/test/Sema/c2x-fallthrough.c`
Purpose: validate C23 `[[fallthrough]]` placement and subject rules. It checks correct use in switches, misuse inside loops/labels/declarations/expressions, duplicate attributes, and a few known FIXME holes. Integration role: statement-attribute semantic checking for C23. Study note: “directly precede a switch label” is the central rule; many cases are crafted to ensure parser acceptance still leads to precise semantic rejection.

## `sources/llvm-project/clang/test/Sema/c2x-func-prototype.c`
Purpose: capture the C23 change where `void f();` is a zero-parameter prototype rather than old-style unspecified arguments. `call` verifies too-many-argument errors and function-pointer compatibility, and `redecl1`/`redecl2` ensure declarations with and without explicit parameters no longer merge in C23. Dependencies/config: compared across C2x and older modes. Study note: this file is important for understanding how C23 tightens both calls and redeclaration merging.

## `sources/llvm-project/clang/test/Sema/c2x-maybe_unused-errors.c`
Purpose: negative tests for C23 `[[maybe_unused]]` misuse. Valid struct/field placement is shown first, then an argument-list form and a type-position array declaration are rejected. Integration role: attribute subject validation. Study note: it complements the positive `c2x-maybe_unused.c` file by isolating the invalid placements.

## `sources/llvm-project/clang/test/Sema/c2x-maybe_unused.c`
Purpose: positive coverage for C23 `[[maybe_unused]]` on structs, fields, enums, enumerators, functions, parameters, typedefs, variables, and labels. It also checks that normal unused-variable/typedef/label warnings are suppressed only where annotated. Integration role: warning-suppression semantics for the new standard attribute. Study note: the label case is a useful reminder that the attribute affects more than declarations.

## `sources/llvm-project/clang/test/Sema/c2x-nodiscard.c`
Purpose: C23 `[[nodiscard]]` behavior on structs, enums, functions, and ignored typedef uses. It verifies warning emission when return values of annotated entities are dropped, optional message strings, no-warning `(void)` suppression, and that applying the attribute to plain variables or typedefs is ineffective/diagnosed as ignored. Integration role: attribute propagation into expression-result warnings. Study note: the typedef section is particularly important because it documents which attribute spellings do and do not attach meaningfully to aliases.

## `sources/llvm-project/clang/test/Sema/c2x-noreturn.c`
Purpose: C23 `[[noreturn]]` and legacy `_Noreturn` support, including `__has_c_attribute` values, deprecation of `[[_Noreturn]]`, subject/argument-list errors, and interaction with `<stdnoreturn.h>`. Dependencies/config: compared in C2x and C17, with deprecation warnings optionally suppressed. Integration role: attribute spelling compatibility and diagnostics across standard/library forms. Study note: this file is as much about preprocessor and header integration as about function semantics.

## `sources/llvm-project/clang/test/Sema/c2x-typeof.c`
Purpose: comprehensive typing test for `typeof` and `typeof_unqual` in C2x. It checks redeclaration compatibility, qualifier stripping (`const`, `_Atomic`, `restrict`, address-space attributes), incomplete types completed later, invalid bit-field operands, nested `typeof` composition, and array qualification removal. Integration role: core type-system semantics for two new operators. Risk/study note: `typeof_unqual` strips more than top-level CV qualifiers in some cases, including type attributes, which is the most important behavior encoded here.

## `sources/llvm-project/clang/test/Sema/c2x-warn-strict-prototypes.c`
Purpose: confirm `-Wstrict-prototypes` stays quiet in C2x for `foo();`/`bar()` forms that now mean zero-parameter prototypes. The same source is also run with `-fno-knr-functions`. Integration role: warning policy adjustment for the C23/C2x function-declaration model.

## `sources/llvm-project/clang/test/Sema/c2y-invalid-constexpr.c`
Purpose: crash/regression test for invalid C23/C2y `constexpr` usage around an incomplete self-referential struct with a constructor-like token. It expects parser/type errors inside the struct and then a non-constant `constexpr` variable error. Integration role: robust failure handling for incomplete/invalid types in constant-evaluation paths. Study note: the point is graceful diagnostics, not meaningful constexpr semantics.

## `sources/llvm-project/clang/test/Sema/c89.c`
Purpose: broad C89 conformance/extension-warning suite covering mixed declarations and code, `long long`, VLAs, `restrict`, implicit `int`, omitted parameter names, flexible array members, designated initializers, non-lvalue array subscripting, duplicate qualifiers, `main` return type, aggregate non-constant initializers, and more. Dependencies/config: `-std=c89 -pedantic` with selected warnings enabled. Integration role: this is a legacy-language compliance safety net. Risk/study note: many warnings are extension-acceptance rather than hard errors, so the file documents Clang’s permissive-but-diagnostic stance in C89 mode.

## `sources/llvm-project/clang/test/Sema/call-with-static-chain.c`
Purpose: semantic validation for `__builtin_call_with_static_chain`. It requires the first argument to be a non-member non-block non-builtin call expression and the second to be a pointer type. Integration role: specialized builtin argument-shape checking. Study note: this builtin is unusual because the first operand is validated syntactically as a call expression, not just typed semantically.

## `sources/llvm-project/clang/test/Sema/calling-conv-complete-params.c`
Purpose: calling-convention completeness checks for parameters passed by value under `__stdcall`, `__fastcall`, and `__vectorcall`, plus a C++ template wrapper case. Important symbols are forward-declared `struct Foo`, function declarations using different conventions, and pointer initializations that force the declarations to be formed. Dependencies/config: Win32/Win64, C and C++, optional `extern "C"`. Study note: `vectorcall` is stricter across targets here, and C++ template instantiation is used to surface incompleteness through a wrapper type.

## `sources/llvm-project/clang/test/Sema/callingconv-cast.c`
Purpose: warning and fix-it coverage for casts between incompatible calling conventions on Windows x86. Important symbols are `WINAPI`, `callback_t`, several mismatched function definitions/declarations, and use sites that should or should not warn. Dependencies/config: MSVC and GNU Windows ABIs, parseable fix-it output checks. Integration role: diagnostics UX for calling-convention mismatches, including source-fix suggestions. Study note: the test intentionally shows suppression paths like routing through `void *`, which clarifies the warning’s scope.

## `sources/llvm-project/clang/test/Sema/callingconv-devicekernel.cpp`
Purpose: validate `[[clang::device_kernel]]` visibility requirements on GPU/SPIR targets. Externally visible `kernel1`/`kernel3` are fine, while an anonymous-namespace function and a `static` function are rejected as not externally visible. Dependencies/config: AMDGCN, NVPTX, SPIR, SPIR-V triples. Study note: this is attribute semantic checking tied to linkage/visibility, not calling convention lowering.

## `sources/llvm-project/clang/test/Sema/callingconv-iamcu.c`
Purpose: calling-convention diagnostics on the Intel IAMCU target, where several x86/ARM-related conventions are unsupported. It checks warnings for `fastcall`, `stdcall`, `thiscall`, `pcs`, `intel_ocl_bicc`, invalid attribute arguments, and misuse on non-functions. Integration role: target-specific attribute availability and validation. Study note: unlike plain i386 tests, many cases warn because the syntax is recognized but semantically unsupported on this target.

## `sources/llvm-project/clang/test/Sema/callingconv-ms_abi.c`
Purpose: verify function pointer compatibility for `ms_abi` and `sysv_abi` on Win64/UEFI. `foo` with `ms_abi` can initialize a plain function pointer, but `bar` with `sysv_abi` cannot, and explicitly mismatched function-pointer types also fail. Integration role: ABI attributes participate in function type compatibility on these targets.

## `sources/llvm-project/clang/test/Sema/callingconv-sysv_abi.c`
Purpose: mirror of the previous file on a SysV x86_64 target. Here `sysv_abi` matches plain pointers, while `ms_abi` mismatches. Integration role: confirms the “default ABI” side of function type compatibility is target-dependent.

## `sources/llvm-project/clang/test/Sema/callingconv.c`
Purpose: main i386 calling-convention semantic suite covering `fastcall`, `stdcall`, `thiscall`, `cdecl`, `pcs`, AArch64 PCS attributes on the wrong target, AMDGPU/SYCL kernel attrs, typedef redeclarations, builtin functions, and function-pointer compatibility. Dependencies/config: i386, optionally with MS compatibility. Integration role: broad attribute validation and function-type compatibility coverage. Risk/study note: this file mixes hard errors, target-unsupported warnings, and variadic-function restrictions, so reading by attribute family is easiest.

## `sources/llvm-project/clang/test/Sema/captured-statements.c`
Purpose: semantic rules for `#pragma clang __debug captured` regions. It tests label visibility across capture boundaries, invalid `break`/`continue`/`return`, lexical access through nested captures, and interactions with blocks and `__block` variables. Integration role: frontend support for Clang’s captured-statement extension. Study note: the block/captured-statement interaction rules are the most specialized part, especially the prohibition on capturing `__block` variables into captured statements.

## `sources/llvm-project/clang/test/Sema/caret-diags-complex-init.cpp`
Purpose: caret-diagnostic formatting test for invalid `_Complex` initializers in C++ mode. The source intentionally triggers excess-element and bad-conversion errors and uses `FileCheck` to verify the exact caret column selection. Integration role: diagnostic presentation regression coverage, not semantic policy development. Study note: the comments with `CHECK` lines are the real payload.

## `sources/llvm-project/clang/test/Sema/caret-diags-register-variable.cpp`
Purpose: caret-formatting test for named register variable diagnostics. It checks unsupported global register variable types, unsuitable registers, and size mismatches, again using `FileCheck` to pin the caret location. Dependencies/config: i386 Linux, C++11. Integration role: frontend diagnostic UX regression test.

## `sources/llvm-project/clang/test/Sema/cast-incomplete.c`
Purpose: ensure casts to incomplete enum/struct/union types are rejected cleanly. It forward-declares `enum x`, `struct y`, and `union z`, then attempts value and lvalue casts to each. Integration role: basic type-completeness enforcement in cast expressions. Study note: simple but important because all failures hinge on incompleteness, not incompatibility.

## `sources/llvm-project/clang/test/Sema/cast-to-union.c`
Purpose: GNU-extension and error coverage for casting to union types. `union u` permits casts from `int` but rejects casts from `int *`, `unsigned`, and `double` because those types are not present as union members; it also checks initialization rules and compile-time-constant requirements. Integration role: semantic handling of the GNU union-cast extension. Study note: the difference between allowed cast form and allowed initializer form is explicitly exercised.
