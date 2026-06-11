## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_aes_bitperm_sha3_sm4.cpp`
Negative Sema test for SVE2-adjacent crypto/bitperm intrinsics when only `+sve` is enabled. `SVE_ACLE_FUNC` toggles overloaded vs fully suffixed ACLE names, and `test(...)` exercises AES (`svaes*`, `svpmull*`), bitperm (`svbdep/svbext/svbgrp` with vector and `_n` scalar forms), SM4, and SHA3 (`svrax1`) across `u8/u16/u32/u64` and `s64`; it depends on `<arm_sve.h>` and `-verify` diagnostics, integrating with Clang’s target-feature gating for `sve-aes`, `sve-bitperm`, `sve-sm4`, and `sve-sha3`. Main risk is brittleness to exact diagnostic text and the duplicated closing braces in some expected-error comments.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_fp8.c`
Negative test for FP8 SVE intrinsics under `+sve +bf16` without the required FP8 subfeatures. `test_features` covers conversion, dot-product, and FMA-style intrinsics over `svmfloat8_t`, `mfloat8_t`, and `fpm_t`; `test_imm_range` separately checks lane immediates for valid bounds. It depends on `<arm_sve.h>` and verifies both feature gating (`fp8`, `fp8dot2`, `fp8dot4`, `fp8fma`) and constant-range checking; study note: this file is a compact map of the feature split between base FP8 conversion and FP8 dot/FMA subsets.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_lane.cpp`
Immediate-range validator for lane-indexed SVE2 intrinsics with both overloaded and non-overloaded ACLE spellings. The three functions group checks by legal ranges `[0,7]`, `[0,3]`, and `[0,1]` across multiply-accumulate, dot/complex ops, qdml* families, and LUTI intrinsics, using `svundef_*` and `svcreate2_*` to form minimal operands. It integrates with frontend constant-evaluation for lane operands; risk is broad diagnostic coupling because many intrinsic families share the same matcher logic.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_n.cpp`
Negative immediate-range test for scalar shift/rotate/count-style `_n` SVE2 intrinsics. The file groups legal domains by element width (`[0,7]`, `[1,8]`, `[0,15]`, `[1,16]`, `[0,31]`, `[1,32]`, `[0,63]`, `[1,64]`) and checks predicated `_x/_z/_m` forms plus narrowing/insert/xar instructions via `SVE_ACLE_FUNC`. It depends on `<arm_sve.h>` and Clang’s immediate-argument validators; study note: the grouping mirrors element bit-width and is useful for tracing how frontend range rules are derived.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_rotation.cpp`
Rotation-immediate validator for complex SVE2 intrinsics. `test_90_270` checks `svcadd/svqcadd` only allow `90` or `270`, while `test_0_90_180_270` covers `svcdot`, `svcmla`, `svqrdcmlah`, and lane variants that accept the full quarter-turn set. Integration is purely semantic checking over `<arm_sve.h>` declarations; risk is message exactness because these diagnostics use enumerated-value wording rather than range wording.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_b16b16.cpp`
Feature-gating test for the `sve-b16b16` extension in both SVE and SME streaming contexts. `MODE_ATTR` conditionally applies `__arm_streaming`, `test_with_sve_b16b16` is a positive compile path under `__attribute__((target("sve-b16b16")))`, and `test_no_sve_b16b16` asserts failures for BF16 arithmetic, clamp, lane multiply, and fused ops without that feature. It depends on `<arm_sve.h>` and target attributes, integrating with Clang’s per-function target-feature model; study note: this is a good example of mixed TU-wide and function-local feature enablement.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_imm.cpp`
Immediate-argument validator for new SVE2.1 intrinsics. It covers lane extraction (`svpext_lane*`), `svwhile*` and `svcntp` count-multiple semantics, 2-way `svdot_lane_*`, BF16 lane ops guarded by `+b16b16`, `svextq_*` offsets, `svpmov_lane_*`, tuple indexers `svset*/svget*`, `svdup_laneq_*`, and AES2 lane intrinsics. This file integrates multiple frontend validators: constant-integer enforcement, closed intervals, and “multiple of 2” constraints; risk is high surface area because one file pins many unrelated diagnostics.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3.cpp`
Negative feature-gating test for SVE2.3/SME2.3 `svabal` intrinsics. `SVE_ACLE_FUNC` again abstracts overloaded vs suffixed names, and `test_svabal(...)` checks signed/unsigned widening absolute-accumulate vector and `_n` scalar forms for `s16/s32/s64` and `u16/u32/u64`. It depends on `<arm_sve.h>` and verifies frontend target-feature requirements only; study note: this is a small, focused pattern for onboarding a new ACLE intrinsic family.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_imm.cpp`
Immediate-validation test for SVE2.3 narrowing and dot-lane additions. It checks range and constness for `svqshrn*`, `svqshrun*`, `svqrshrn*`, `svqrshrun*` `_x2` forms and lane bounds for `svdot_lane_*` over 8-bit inputs. Integration point is Clang’s constant-expression and intrinsic-specific immediate tables; risk is the malformed `}}}}` endings in some regex comments, which make this file worth double-checking when editing.

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_qshrn.cpp`
Negative feature-gating companion to the previous file for SVE2.3 qshrn-family intrinsics. `test(...)` covers the same narrowing families and uses overloaded/non-overloaded name selection to ensure both APIs emit the correct missing-feature diagnostics. It depends on `<arm_sve.h>` and target-feature checks, and serves as the semantic gate before immediate-range tests in `acle_sve2p3_imm.cpp`.

## `sources/llvm-project/clang/test/Sema/aarch64-svepcs.c`
Attribute-semantics test for `aarch64_sve_pcs`. It checks invalid application to non-function types, rejected arguments, incompatibility with `preserve_all`, redeclaration mismatches against `cdecl` or default CC, and function-pointer incompatibility via `aasvepcs_fn_ty`. Integration is with Clang’s AArch64 calling-convention attribute handling; study note: function type compatibility, not just declarations, is the key behavior under test.

## `sources/llvm-project/clang/test/Sema/aarch64-vcmla-undef.c`
Header-availability negative test for FP64 complex NEON intrinsics on AArch64 with `+neon +v8.3a`. By calling `vcmla*`/`vcmlaq*` and rotated variants for `float64x1_t/float64x2_t`, it asserts those names remain undeclared in `<arm_neon.h>`. Integration role is guarding header surface area, not target features; risk is that any future header addition intentionally breaks this file.

## `sources/llvm-project/clang/test/Sema/aarch64-vpcs.c`
Attribute-semantics twin of `aarch64-svepcs.c` for `aarch64_vector_pcs`. It validates misuse on non-functions, no-argument form, incompatibility with `preserve_all`, redeclaration conflicts, and function-pointer type mismatch. Study note: compare this with the SVE PCS file to see the shared attribute validation path with different CC identifiers.

## `sources/llvm-project/clang/test/Sema/address-constant.c`
Positive baseline for address constants in initializers. It shows valid uses of object addresses (`&i`, array-to-pointer decay `a`, `&s.i`) and function addresses (`&f`) in file-scope initializers with `expected-no-diagnostics`. Integration role is a regression guard for constant-expression classification of lvalue addresses.

## `sources/llvm-project/clang/test/Sema/address-packed-member-memops.c`
Positive test that memops on packed subobjects do not trigger packed-member address warnings. `foo()` passes `&a.b` to `memcpy/memmove/memset/memcmp`, distinguishing whole-object memory operations from typed access through potentially misaligned member pointers. It integrates with Sema’s packed-member warning suppression rules; study note: this file is about operation context, not layout legality.

## `sources/llvm-project/clang/test/Sema/address-packed.c`
Comprehensive warning test for taking addresses of packed members. It covers direct/indirect member access, typedefs, unions, nested packed fields, anonymous unions, aligned packed structs, array elements, flexible-layout cases, and explicit casts to `void*`/`intptr_t` that intentionally suppress warnings. This file is central to Clang’s packed-member diagnostic policy; risk is high because warning suppression depends on subtle expression forms and alignment overrides.

## `sources/llvm-project/clang/test/Sema/address-unaligned.c`
Positive test for Microsoft-style `__unaligned` interacting with packed structs. `foo(__unaligned S1 *s1)` passes `&s1->x` to `bar(__unaligned int *)` without diagnostics, showing the qualifier carries the misalignment contract. Integration is specific to MS extensions in semantic type checking.

## `sources/llvm-project/clang/test/Sema/address_space_print_macro.c`
Diagnostic-printing test for address-space-qualified types that originate from macros. It defines several macro spellings (`AS1`, `AS2`, `AS_ND`, `AS3`, `AS5`) and ensures errors/warnings preserve useful source-facing spellings in conversions, conditional expressions, and redeclared macros. Integration role is error formatting rather than address-space semantics alone; study note: this file protects UX of diagnostics with macro-expanded attributes.

## `sources/llvm-project/clang/test/Sema/address_spaces.c`
Broad semantic test for address-space attributes in C. It checks illegal parameter qualification, missing type specifiers, multiple/duplicate address spaces, automatic variables and compound literals with address spaces, bounds/overflow of attribute arguments, invalid qualification of function types and fields, pointer conversions between spaces, and expression diagnostics for mixed-space pointers. This is a core frontend semantics file; risk is broad because it covers parsing, type building, and expression checking together.

## `sources/llvm-project/clang/test/Sema/alias-redefinition.c`
Alias-attribute redefinition test on ELF targets. It verifies that alias declarations behave like definitions for redeclaration purposes, forbids combining alias with a function/variable definition, and rejects alias-after-definition or alias-after-tentative-definition cases. Integration is with symbol attribute handling in Sema before CodeGen.

## `sources/llvm-project/clang/test/Sema/alias-unused-win.cpp`
Unused-warning behavior for aliases on MS ABI targets. It checks that aliased static functions may still warn as unused when mangled target names do not let Clang connect use-sites cleanly, especially in C++ and overloadable cases, referencing issue `#88593`. Study note: unlike ELF alias tests, this file is mainly about name mangling and “used” marking under Windows-style symbols.

## `sources/llvm-project/clang/test/Sema/alias-unused.cpp`
ELF-side counterpart to the previous file for alias and ifunc usage tracking. It verifies that aliases/ifuncs can mark specific statics as used, but only when the demangled target can be resolved; overloads, namespaces, templates, and resolver overloads expose edge cases and current limitations. Integration role is warning suppression logic tied to alias target lookup.

## `sources/llvm-project/clang/test/Sema/align-arm-apcs.c`
ABI alignment regression for `apcs-gnu` on ARM. A single `__alignof__` check ensures `struct s0 { double; int; }` aligns to 4, matching APCS rather than EABI expectations. This is a compact ABI-contract sentinel.

## `sources/llvm-project/clang/test/Sema/align-systemz.c`
ABI vs preferred-alignment regression for SystemZ globals. It asserts `__alignof__` on `char` and a one-byte struct remains `1` even though the target may prefer greater global alignment. Integration role is distinguishing semantic ABI alignment from backend placement preferences.

## `sources/llvm-project/clang/test/Sema/align-x86-64.c`
Regression for aligned aggregate array element sizing on x86-64. `UINT192` is a 24-byte struct with `aligned(16)`, and initializing `ten2mk192M[]` is expected to fail with “size of array element”, while `sizeof` still reflects the padded total. Study note: this file documents a tricky interaction between explicit alignment and array element size rules.

## `sources/llvm-project/clang/test/Sema/align-x86-abi7.c`
ABI-compatibility check for i386 Darwin with `-fclang-abi-compat=7`. `CHECK_ALIGNMENT` asserts `__alignof__` and `_Alignof` are all 8 for doubles, long longs, an array typedef, and a large enum under the old compatibility mode. Integration is with historical ABI emulation.

## `sources/llvm-project/clang/test/Sema/align-x86.c`
Current i386 Darwin alignment semantics test. It distinguishes preferred alignment (`__alignof__` 8) from ABI alignment (`_Alignof` 4) for scalar and complex types, checks packed struct behavior, and exercises the subtle difference between `aligned` placed before vs after a struct definition on array element size. This file is a key study note for Clang’s dual-alignment model.

## `sources/llvm-project/clang/test/Sema/align_value.c`
Attribute validator for `align_value`. It accepts pointer typedef/parameter uses, rejects non-power-of-two and malformed arguments, warns on non-pointer application and unsupported declaration kinds, and allows constant expressions like `32*2`. Integration is straightforward attribute parsing/type validation.

## `sources/llvm-project/clang/test/Sema/alignas.c`
C11/C23 `_Alignas`/`alignas` semantic test. It checks illegal alignments, minimum alignment behavior, disallowed use on bit-fields, typedefs, parameters, and `register` vars, then uses static assertions to confirm resulting alignment/size. Study note: the file also intentionally hits GNU-extension warnings when `alignof` is applied to expressions under older syntax modes.

## `sources/llvm-project/clang/test/Sema/alloc-align-attr.c`
Validator for `alloc_align`. It checks application only to pointer-returning function types, parameter index bounds, integer-typed parameter requirements, correct arity, and runtime call-site warnings when the inferred alignment argument is not a power of two or is too large. Integration spans declaration checking and use-site diagnostics based on attribute metadata.

## `sources/llvm-project/clang/test/Sema/alloc-size.c`
Broad validator for `alloc_size`. It rejects missing/invalid/bounds-broken arguments, non-pointer returns, K&R/non-function misuse, non-integer parameters, and oversized constant expressions; it also covers function pointers and typedef placement, plus assignment compatibility between attributed and unattributed function pointers. Study note: this file shows `alloc_size` does not participate in function type identity for assignment warnings.

## `sources/llvm-project/clang/test/Sema/amdgcn-address-spaces.c`
AMDGCN-specific address-space conversion test. It demonstrates which address spaces can or cannot implicitly convert to generic `void *`, using both numeric spaces and OpenCL spelling (`opencl_local`), plus returning generic-to-specific pointers. Integration is target-specific pointer-address-space semantics rather than generic C rules.

## `sources/llvm-project/clang/test/Sema/amdgcn-va-list-type.c`
Positive smoke test that a simple `typedef char* va_list;` works with AMDGCN and SPIR-V AMD triples. `foo(...)` uses `__builtin_va_start/__builtin_va_end` and expects no diagnostics. Integration role is preserving backend-specific builtin support for variadics.

## `sources/llvm-project/clang/test/Sema/annotate-type.c`
Extensive test for `[[clang::annotate_type]]`. It validates correct placement on types, multiple constant-expression payload arguments, rejection of GNU spelling, and many invalid placements on declarations/statements plus non-string or non-constexpr arguments. Study note: this is type-annotation semantics, distinct from declaration-level `annotate`.

## `sources/llvm-project/clang/test/Sema/annotate.c`
Declaration/statement annotation test for `annotate` and `__builtin_annotation`. It checks string-literal requirements, optional payload constants, the builtin’s operand restrictions, and empty-argument-list diagnostics for both GNU and C++11 attribute spellings. Integration is with metadata-oriented attributes rather than type system changes.

## `sources/llvm-project/clang/test/Sema/anonymous-struct-union-c11.c`
Language-mode diagnostic test for anonymous structs/unions. Under C99 it expects C11-extension warnings; under C11 with pedantic+Werror it expects no diagnostics. It is a small front-end mode gate.

## `sources/llvm-project/clang/test/Sema/anonymous-struct-union.c`
Large semantic test for anonymous struct/union behavior. It covers member injection, qualifier propagation, redeclarations and duplicate members, scope of anonymous top-level declarations, parsing recovery, deprecated members, and non-anonymous compound literals/typedefs. This file is central for anonymous aggregate semantics; risk is high because it mixes lookup, parsing, and diagnostics.

## `sources/llvm-project/clang/test/Sema/arg-duplicate.c`
Old-style function definition diagnostic test. `f3` intentionally duplicates parameter names in both identifier list and declarator declarations, and `f4` checks a follow-on too-many-arguments warning when calling it. Integration is with legacy K&R parameter parsing and redeclaration diagnostics.

## `sources/llvm-project/clang/test/Sema/arg-scope-c99.c`
Positive test for C99 VLA parameter scope. `bb(int sz, int ar[sz][sz])` confirms earlier parameters are visible in later parameter array bounds. It is a minimal scoping regression.

## `sources/llvm-project/clang/test/Sema/arg-scope.c`
Another positive parameter-scope test. `sizeof b` in `aa` and `A[i]` in `foo` confirm parameter names are in scope for subsequent declarators even outside the explicit C99 VLA case. Integration is parser/sema name lookup.

## `sources/llvm-project/clang/test/Sema/arithmetic-fence-builtin.c`
Builtin semantic test for `__arithmetic_fence`. It validates supported operand categories (floating, complex, vectors), argument count, template instantiation diagnostics, constexpr usability, and target rejection on PPC; it also ties `-fprotect-parens` to target support. Study note: this builtin is intentionally narrow and target-sensitive, so the file guards both type rules and CLI behavior.

## `sources/llvm-project/clang/test/Sema/arm-asm.c`
ARM inline-asm constraint validation. It checks an invalid output constraint (`=&b`), acceptance of 64-bit `"r"` operands, and conflicts between fixed register variables and clobber lists. Integration is with ARM backend constraint parsing surfaced through Sema.

## `sources/llvm-project/clang/test/Sema/arm-bfloat.cpp`
C++ semantic test for scalar `__bf16` and NEON `bfloat16x4_t` operations. It verifies arithmetic/operator availability within same-type domains, incompatibility with `__fp16`, and vector arithmetic between BF16 and FP16 vectors when NEON is enabled; on AArch64 without BF16 the scalar type should still exist. Study note: this file distinguishes language-type availability from intrinsic-feature availability.

## `sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-err.c`
Negative parser/validator for `target("branch-protection=...")` on Thumbv7-M. It exercises malformed specs, empty components, misplaced `leaf`, invalid `bkey`, and unsupported token spelling. Integration is attribute-string parsing for ARM branch-protection suboptions.

## `sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-warn.c`
Warning-focused branch-protection test on unsupported Thumbv6-M/cortex-m0 configurations. Each function shows that unsupported `branch-protection` in a `target` attribute causes the whole target attribute to be ignored with a warning. This complements the error-only parser coverage.

## `sources/llvm-project/clang/test/Sema/arm-branch-protection.c`
Positive acceptance test for valid branch-protection strings across Cortex-M55/M33/M3/M4 target attributes. It ensures `bti`, `pac-ret`, combined, and `+leaf` forms are all accepted under supported architectures. Integration role is a no-diagnostics matrix for architecture gating.

## `sources/llvm-project/clang/test/Sema/arm-cde-immediates.c`
Large immediate-validation suite for Arm CDE/CDEFP/MVE builtins. It checks coprocessor-role gating (`GCP` vs `CDE`), constant-integer requirements, precise valid ranges for `__arm_cx*`, `__arm_vcx*`, and vector variants, plus “multiple of” style constraints. Study note: this file effectively documents the frontend contract for Arm CDE builtin encodings.

## `sources/llvm-project/clang/test/Sema/arm-cmse-no-diag.c`
Positive CMSE test with `-mcmse` and warning suppression. It returns/passes a union across secure boundary through `cmse_nonsecure_call`/`cmse_nonsecure_entry` without diagnostics because `-Wno-cmse-union-leak` is active. Integration is warning-control coverage.

## `sources/llvm-project/clang/test/Sema/arm-cmse.c`
Main CMSE semantic and warning test. It validates attribute placement/arguments, incompatibility of secure vs non-secure function-pointer types, internal-linkage restrictions for `cmse_nonsecure_entry`, ignored application to variables, and union-leak warnings across security boundaries in parameters and returns. This is a key file for ARMv8-M security ABI diagnostics.

## `sources/llvm-project/clang/test/Sema/arm-darwin-aapcs.cpp`
Positive ABI compatibility check for Darwin embedded targets using AAPCS with iOS-style headers. It proves `size_t` as `unsigned long` still works for `malloc` and `operator new`. Integration is target ABI/header interoperability rather than semantics of allocation itself.

## `sources/llvm-project/clang/test/Sema/arm-execute-only-tls.c`
Target-feature restriction test for execute-only ARM. `_Thread_local int t;` is accepted normally but rejected with `+execute-only` because TLS lowering needs data relocations/constant pools. Study note: this is a policy test tying frontend acceptance to backend codegen feasibility.

## `sources/llvm-project/clang/test/Sema/arm-interrupt-attr.c`
Validator for `interrupt` on ARM. Without VFP it checks accepted string kinds, bad casing, non-string/extra args, and forbids direct calls to ISR functions; with VFP it emits the warning about clobbering floating-point state. Integration spans attribute parsing and call restrictions.

## `sources/llvm-project/clang/test/Sema/arm-interrupt-save-fp-attr.c`
Parallel validator for `interrupt_save_fp`. On non-VFP targets it warns the attribute degrades to regular `interrupt`; on VFP targets it checks argument parsing and forbids direct calls just like `interrupt`. Study note: this file documents the only semantic delta from `interrupt`: FP-state preservation intent.

## `sources/llvm-project/clang/test/Sema/arm-layout.c`
ABI layout regression for ARM APCS vs AAPCS. Using `check(...)` macros, it verifies struct size, alignment, and field offsets for cases involving `double`, `long double`, bit-fields, and aligned bit-fields, switching expectations on `__ARM_EABI__`. Integration role is hard ABI layout preservation.

## `sources/llvm-project/clang/test/Sema/arm-mfp8.c`
Negative C semantic test for scalar `__mfp8` when FP8 support is disabled. It asserts casts to/from integer-like types are rejected because `__mfp8` is not treated as a normal arithmetic type here. This complements richer C++/vector coverage in the next file.

## `sources/llvm-project/clang/test/Sema/arm-mfp8.cpp`
Comprehensive negative C++ test for `__mfp8` and `mfloat8` vector types without FP8 support. It rejects scalar casts, arithmetic, increments, mixed operations with `char`, and vector arithmetic for SVE/NEON `mfloat8` types, while also checking truncation diagnostics for SVE mixed-type ops. Study note: this file is about language/operator surface, not ACLE intrinsics.

## `sources/llvm-project/clang/test/Sema/arm-microsoft-intrinsics.c`
MS extension intrinsic immediate-check test for ARM. `_MoveFromCoprocessor` and `_MoveToCoprocessor` require certain operands to be constant integers, and this file asserts those diagnostics. Integration is with Microsoft intrinsic wrappers over ARM builtin forms.

## `sources/llvm-project/clang/test/Sema/arm-mve-alias-attribute.c`
Validator for `__clang_arm_builtin_alias`. It checks that the attribute only applies to functions, takes exactly one identifier argument, and that the identifier names an ARM builtin aliasable in this context. Study note: this is a narrowly scoped attribute sanity test.

## `sources/llvm-project/clang/test/Sema/arm-mve-immediates.c`
Large MVE immediate/range test. It covers gather/scatter offsets, lane indices, immediate shifts, narrowing shifts, bitmask immediates for `vbicq/vorrq/vmvnq`, `vidup` power-of-two constraints, and fixed-point `vcvtq_n_*` ranges, all through `<arm_mve.h>`. This is the MVE analogue of the SVE immediate suites and is valuable for mapping frontend encoding constraints.

## `sources/llvm-project/clang/test/Sema/arm-neon-decl-after-stmt.c`
Regression for declaration-after-statement warnings with NEON headers. `x()` simply returns `vshrq_n_u8(a, 8)` and the file asserts no spurious `-Wdeclaration-after-statement` diagnostics from header expansion. Integration is warning hygiene around intrinsic headers.

## `sources/llvm-project/clang/test/Sema/arm-neon-target.c`
Per-function target-attribute gating test for NEON intrinsics. Positive functions use `target("dotprod")`, `fullfp16`, `i8mm`, `bf16`, `v8.1a`, and `v8.3a,fullfp16`; `undefined(...)` calls the same intrinsics without those features and expects missing-feature diagnostics. Study note: this file is a concise reference for which NEON intrinsics are guarded by which feature bits.

## `sources/llvm-project/clang/test/Sema/arm-neon-types.c`
Type-checking regression for NEON intrinsics. It ensures compatible vector conversions are silent, incompatible ones warn or error, immediate ranges are enforced, vector typedef interoperability works, and pointer types to load/store intrinsics are checked. The self-include pattern also guards header inline behavior in mixed C/external-inline scenarios.

## `sources/llvm-project/clang/test/Sema/arm-no-cmse.c`
Negative/ignored-attribute test when CMSE is not enabled. `cmse_nonsecure_call` on a typedef and `cmse_nonsecure_entry` on a function both warn that the attributes are ignored. Integration role is feature-dependent attribute availability.

## `sources/llvm-project/clang/test/Sema/arm-no-fp16.c`
Header-surface regression for Neon FP16 intrinsics when `-fp16` is disabled. It calls many `*_f16` load/store/convert/round/minmax intrinsics and expects implicit-declaration warnings plus incompatible-return-type errors, ensuring those names are not exposed without feature support. Study note: this file protects header gating rather than semantic feature diagnostics.

## `sources/llvm-project/clang/test/Sema/arm-special-register.c`
Builtin string-literal/register-name validator for `__builtin_arm_{w,r}sr*`. It checks literal-only requirements, accepted generic and coprocessor-form register strings, and rejection of malformed or width-incompatible register names for 32-bit, pointer, and 64-bit accesses. Integration is with Arm special-register parser logic in builtins.

## `sources/llvm-project/clang/test/Sema/arm-sve-target.cpp`
Target-availability test for raw SVE vector types in C++. Without TU-level SVE, direct uses of `__SVFloat32_t` and `__clang_svint32x4_t` in variables, returns, arguments, and locals are rejected, while function-local `target("sve")`/`("sve2")`/`("sve2-bitperm")` re-enable them; pointers to SVE types remain usable. Study note: type existence and value-level usability are deliberately separated.

## `sources/llvm-project/clang/test/Sema/arm-vector-types-support.c`
Feature-availability test for vector-type attributes themselves. On M-profile without MVE, `neon_vector_type` and `neon_polyvector_type` are rejected; without SVE, `arm_sve_vector_bits` is rejected on both ARM and AArch64. Integration is front-end gating for type attributes before any intrinsic use.

## `sources/llvm-project/clang/test/Sema/arm64-inline-asm.c`
AArch64 inline-asm constraint/modifier validator. It checks `"z"` constraint use with `%0/%x0/%w0`, warns when operand width and modifier mismatch, and rejects clobber conflicts with fixed register variables (`x1`). Study note: this is the 64-bit sibling of the ARM asm constraint tests.

## `sources/llvm-project/clang/test/Sema/arm64-neon-args.c`
Small AArch64 NEON semantic test. `vcopyq_laneq_f32` must take a constant lane index, while `vmlsq_lane_f32` is shown in a valid use. Integration is intrinsic argument-constness checking through `<arm_neon.h>`.

## `sources/llvm-project/clang/test/Sema/arm64-neon-header.c`
Header type-safety regression for AArch64 NEON. `foo` returns `vqmovun_high_s16`, expecting an incompatible-vector-types warning because the intrinsic returns `uint8x16_t` while the function claims `int16x8_t`. This guards signature exposure and vector-conversion diagnostics.

## `sources/llvm-project/clang/test/Sema/arm_acle.c`
Immediate-constness test for core Arm ACLE builtins from `<arm_acle.h>`. It checks barriers (`__dmb/__dsb/__isb`), saturating ops (`__ssat/__usat`), prefetch (`__pldx`), and debug (`__dbg`) all require compile-time constant control operands. Integration is builtin signature enforcement.

## `sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints.c`
Comprehensive ARM/Thumb inline-asm constraint test matrix. Across `armv6/armv7/thumbv6/thumbv7`, it validates immediate constraints (`j/I/J/K/L/M/N/O`), low/high GPR constraints (`l/h`), relocatable constant `s`, and FP/SIMD register constraints (`w/x/t`). This file is a primary reference for target-dependent constraint semantics and how diagnostics vary by sub-architecture.

## `sources/llvm-project/clang/test/Sema/arm_inline_asm_constraints_no_fp_regs.c`
Negative companion for FP/SIMD register asm constraints when `-fpregs` is disabled. It asserts `w/x/t` constraints become invalid output constraints. Integration is direct feature gating of asm register classes.

## `sources/llvm-project/clang/test/Sema/arm_vfma.c`
Positive smoke test for VFP4/NEON fused multiply-add/subtract intrinsics on Thumbv7. `vfma_f32/vfmaq_f32/vfms_f32/vfmsq_f32` must all compile under `+neon +vfp4`. It is a minimal header/feature availability sentinel.

## `sources/llvm-project/clang/test/Sema/array-bounds-ptr-arith.c`
Warning test for `-Warray-bounds-pointer-arithmetic`. It covers pointer arithmetic past fixed arrays, typedef-wrapped arrays, flexible-array strictness modes, and an `asm goto` case that previously crashed. Integration is warning analysis over array provenance, with `-fstrict-flex-arrays` changing expectations.

## `sources/llvm-project/clang/test/Sema/array-bounds-zero-length-elem-gh64564.c`
Regression for huge indices into tentative zero-length arrays. `a[][0]` and `S s[]` trigger tentative-definition warnings, while later oversized indices must not crash Sema. Study note: this file is mostly about robustness around degenerate array types.

## `sources/llvm-project/clang/test/Sema/array-constraint.c`
General C array-constraint validator. It rejects arrays of incomplete types/functions, warns on arrays of structs with flexible array members, checks non-integer/negative/zero sizes, forbids VLAs at file scope, and surfaces qualifier-loss when passing string literals/const arrays. This is a broad standards-conformance file for array declarators.

## `sources/llvm-project/clang/test/Sema/array-declared-as-incorrect-type.c`
Redeclaration consistency test for arrays. It checks that incomplete declarations can be completed compatibly (`a1`, `a3`) but mismatched element type, rank, or dimension order cause redefinition errors (`a2`, `a4`, `a5`). Integration is with tentative/incomplete array type merging.

## `sources/llvm-project/clang/test/Sema/array-init.c`
Very broad array/aggregate initializer semantics file. It covers file-scope constant-expression rules, VLA initialization rejection, excess/braced scalar initializers, nested arrays/structs/unions, flexible array member initialization as GNU extension, char-array string rules, empty initializers, compound-literal-to-array GNU extension, and many size/compatibility regressions. Study note: this is one of the densest initializer behavior maps in the Sema suite.

## `sources/llvm-project/clang/test/Sema/array-parameter.c`
`-Warray-parameter` behavior for C. It checks when differing array bounds across declarations are considered mismatched, and when qualifiers like `const/static/restrict/volatile` or VLA `[*]` should suppress warnings. Integration is function type redeclaration diagnostics.

## `sources/llvm-project/clang/test/Sema/array-parameter.cpp`
C++ counterpart for `-Warray-parameter`. It focuses on templates, explicit specialization with reference-to-array parameters, constant-expression extents, and member function templates where bounds should match exactly. Study note: unlike C, template substitution makes “same bound” reasoning more symbolic.

## `sources/llvm-project/clang/test/Sema/array-size-64.c`
Array-size overflow test on 64-bit Darwin. It rejects enormous multidimensional arrays and a `typedef char a[1LL<<61]`, then uses `sizeof(a)` in a later typedef to ensure analysis survives prior failure. Integration is size computation overflow/limit handling.

## `sources/llvm-project/clang/test/Sema/array-size.c`
32-bit Darwin companion for array size limits. It shows the boundary around `1073741824` elements for `int` arrays, with `x4` just below the failing threshold. This is a pure implementation-limit regression.

## `sources/llvm-project/clang/test/Sema/artificial.c`
Simple attribute validator for `artificial`. An inline function may carry the attribute, but a non-inline function warns that the attribute only applies to inline functions. Integration is straightforward declaration-attribute checking.
