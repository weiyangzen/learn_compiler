## `sources/llvm-project/clang/test/Sema/pragma-attribute.c`
Negative Sema coverage for `#pragma clang attribute` stack handling. It exercises unmatched `pop`, unused `annotate`, nested `push` regions, duplicate-error suppression, conflict reporting with `optnone` vs `always_inline`, and EOF unterminated-region diagnostics under `-verify`. Integration point is Clang’s pragma attribute state machine; main risk is regressions in deferred application, note locations, or stack balance.

## `sources/llvm-project/clang/test/Sema/pragma-clang-section-macho.c`
Mach-O-specific validation for `#pragma clang section` on `arm64-apple-ios`. Important config is the target triple and Mach-O section syntax rules (`segment,section`, section-name length). It checks accepted empty/default cases and rejected malformed `text` specifiers; study this when tracing target-dependent section-name parsing.

## `sources/llvm-project/clang/test/Sema/pragma-clang-section.c`
Generic/COFF-ELF-style `#pragma clang section` diagnostics on `arm-none-eabi` and `arm64-windows-msvc`. Key symbols are section kinds (`bss`, `data`, `rodata`, `text`, `relro`), syntax errors, and conflicts between pragma-declared section types and explicit `section(...)` attributes. Integration role is semantic section-kind bookkeeping; risk is mismatched conflict detection or reset semantics.

## `sources/llvm-project/clang/test/Sema/pragma-export-failing.c`
z/OS extension failure cases for `#pragma export` in C, gated by `systemz-registered-target` and `-fzos-extensions`. It checks unresolved names, static/internal-linkage rejection, visibility mismatch errors, “must appear before definition”, and file-scope-only enforcement. This is a semantic policy test for z/OS symbol export rules; fragile areas are declaration lookup timing and linkage classification.

## `sources/llvm-project/clang/test/Sema/pragma-export-failing.cpp`
C++ counterpart for failing `#pragma export` handling on z/OS. It stresses parser ambiguities around function-like names in namespaces, unresolved overload lookup, and illegal use inside a template/class scope. Integration is C++ name parsing plus z/OS pragma semantics; study missing-`)` warnings and scope restrictions.

## `sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.c`
MS extension test for `#pragma alloc_text` in C. It shows valid use on ordinary and `static` functions and rejects non-function symbols. Integration is simple pragma-to-function-section attachment; the main risk is over-accepting variables.

## `sources/llvm-project/clang/test/Sema/pragma-ms-alloc-text.cpp`
Broader MSVC `#pragma alloc_text` parsing/semantic coverage in C++. It validates malformed argument lists, requirement for a narrow string literal and C linkage, file-scope restriction, interplay with later `extern "C"` declarations, and acceptance of `static` C-linkage cases. This is a good study file for language-linkage-sensitive pragmas.

## `sources/llvm-project/clang/test/Sema/pragma-ms_struct.c`
Tests `#pragma ms_struct` toggling and related `ms_struct` attributes under `-fms-extensions`. It covers `on/off/reset`, extra-token warnings, layout-sensitive examples with bitfields and zero-width fields, rejected attribute placement on members/enums, and unsupported `__declspec(ms_struct)`. Integration role is layout-mode switching; risk is ABI drift in packed/bitfield layout.

## `sources/llvm-project/clang/test/Sema/pragma-pack-2.c`
Positive layout test for `#pragma pack` using `offsetof` and nested local structs. It demonstrates baseline alignment, `push/pop`, reset via `pack()`/`pack(0)`, and that function-scope pack state affects nested tags. This guards semantic/AST pack-state propagation.

## `sources/llvm-project/clang/test/Sema/pragma-pack-3.c`
Stack-behavior test for `#pragma pack` state transitions. Comments document the expected internal stack, especially that `pack()` resets current alignment without popping, matching MSVC rather than GCC. Integration role is pack stack semantics; useful when debugging push/pop implementation differences.

## `sources/llvm-project/clang/test/Sema/pragma-pack-4.c`
ABI/layout regression test combining `#pragma pack(4)` with stronger per-field `aligned(8)` attributes. The final `sizeof(struct s1) % 64 == 0` assertion checks aggregate layout composition. Risk area is interaction between global pack limits and explicit alignment attributes.

## `sources/llvm-project/clang/test/Sema/pragma-pack-5.c`
Bitfield-focused pack regression for `#pragma pack(2)` on x86_64 Darwin. It uses `sizeof` and `offsetof` checks to lock down zero-width bitfield behavior and placement of following members. This is an ABI-sensitive layout test.

## `sources/llvm-project/clang/test/Sema/pragma-pack-6.c`
Covers pack handling across forward declarations and later tag definitions. `struct X` is defined while `pack(2)` is active, `struct Y` after reset, and `__alignof` asserts the captured alignment. Integration role is making sure pack state is applied at definition time, not declaration time.

## `sources/llvm-project/clang/test/Sema/pragma-pack-and-options-align.c`
Checks that `#pragma pack` and Apple `#pragma options align` share one stack. It mixes `push/pop` with `align=natural/native/power/reset` and validates resulting sizes plus empty-stack warnings. Study this for shared implementation state across two pragma families.

## `sources/llvm-project/clang/test/Sema/pragma-pack-apple.c`
Small driver-level behavior test for `-fapple-pragma-pack`. `#pragma pack(show)` differs after `push`/`pack(2)`/`pack()` depending on Apple compatibility mode: default shows `8`, Apple mode shows `1`. This isolates a vendor-compatibility switch.

## `sources/llvm-project/clang/test/Sema/pragma-pack.c`
Main diagnostic suite for `#pragma pack`. It exercises `show`, invalid alignment values, named stack entries, `push`/`pop` semantics, `pop` on empty stack, and EOF diagnostics for unterminated pushes, plus a hint that `pack()` may have meant `pop`. Integration role is parser + pack-stack diagnostics.

## `sources/llvm-project/clang/test/Sema/pragma-pipeline.cpp`
Negative test for loop pipeline pragmas in C++11. It validates placement rules, integer/positive requirements for `pipeline_initiation_interval`, incompatibility with `pipeline(disable)`, and expectation that a loop immediately follows. This targets semantic validation of loop-hint pragmas.

## `sources/llvm-project/clang/test/Sema/pragma-section-invalid.c`
Mach-O-target validation for MS-style `#pragma data_seg` under `-fms-extensions`. It rejects a plain section name lacking `segment,section` while accepting a valid Mach-O pair. Integration point is section attribute target validation shared with pragma lowering.

## `sources/llvm-project/clang/test/Sema/pragma-section.c`
Large MSVC section-pragmas test for COFF. It covers `const_seg`, `data_seg`, `code_seg`, `bss_seg`, generic `section`, conflict detection against declarations and `__declspec(allocate)`, malformed syntax warnings, unsupported actions, and `.drectve` special warnings. This is a high-value file for section-kind compatibility rules and pragma parser behavior.

## `sources/llvm-project/clang/test/Sema/pragma-unused.c`
Exercises `#pragma unused` parsing and warning suppression. It covers proper variable marking, malformed argument lists, undeclared names, nested-scope use, interaction with `-Wunused-parameter`, and the follow-on warning when a marked variable is later used. Integration role is pragma-driven suppression state.

## `sources/llvm-project/clang/test/Sema/pragma-warning.cpp`
MSVC-style `#pragma warning` / `__pragma` behavior on Windows. It verifies push/pop scoping, disabling deprecated-warning 4996, handling of odd warning numbers, and macro expansion via `__pragma`. Study this for diagnostic-state stack integration.

## `sources/llvm-project/clang/test/Sema/pragma-weak.c`
Conflict test between `#pragma weak alias = target` and explicit `alias` attributes. It ensures the alias created by the pragma counts as a prior definition, so later alias declarations error as redefinitions. This guards symbol alias bookkeeping.

## `sources/llvm-project/clang/test/Sema/pre-c2x-compat.c`
Compatibility warnings for C23 features under `-Wpre-c2x-compat` in `-std=c2x`. The visible features are digit separators and `u8` character literals. Integration role is standards-version compatibility diagnostics, not parsing itself.

## `sources/llvm-project/clang/test/Sema/pre-c2x-restrict-qualifier.c`
Standards transition test for `restrict` on array typedefs across C17, C23, and C2x-compat modes. It distinguishes valid pointer-qualified cases, C23-extension array-of-pointer cases, and invalid function-pointer / non-pointer qualification. Good study material for typedef-based qualifier distribution.

## `sources/llvm-project/clang/test/Sema/predef.c`
Tests predefined function-name identifiers (`__func__`, `__FUNCTION__`, `__PRETTY_FUNCTION__`). It verifies in-function type/size behavior, rejects mutation, and warns when these identifiers are used at file scope. Integration role is predefined-expression contextual validity.

## `sources/llvm-project/clang/test/Sema/predefined-function.c`
C redeclaration/conflict test, despite the filename. It covers old-style declarations, prototype mismatches, local conflicting declarations (`eli`), and definition/redeclaration incompatibilities. Useful for studying C function type merging and diagnostic notes.

## `sources/llvm-project/clang/test/Sema/preserve-call-conv.c`
Semantic test for `preserve_most` and `preserve_all` calling conventions across x86_64/arm64 and Windows/non-Windows triples. It checks no-argument requirement, function-pointer compatibility, redeclaration mismatches, and invalid placement on structs. Integration is ABI-relevant type system enforcement.

## `sources/llvm-project/clang/test/Sema/preserve-none-call-conv.c`
Same pattern for `preserve_none`. It validates attribute arity, pointer-type compatibility, redeclaration rules, and warning text that this applies to functions/function pointers only. This is narrower but still ABI-sensitive.

## `sources/llvm-project/clang/test/Sema/private-extern.c`
C storage/linkage test around `__private_extern__`, `static`, and `extern`, both file scope and block scope. It checks conflicting declarations, block-scope linkage rules, initializer restrictions, and a few `FIXME` cases that still lack diagnostics. Integration role is linkage model correctness on Apple-flavored syntax.

## `sources/llvm-project/clang/test/Sema/prototype-redecls.c`
Classic C prototype-vs-K&R redeclaration coverage. It distinguishes hard conflicts from cases where default promotions make old-style definitions acceptable, and includes a builtin-redeclaration note check with `rintf`. Study this for function type compatibility rules.

## `sources/llvm-project/clang/test/Sema/ptrauth-atomic-ops.c`
Extensive pointer-authentication semantic test for C11, GNU `__atomic`, and legacy `__sync` atomics. It defines address-discriminated and non-address-discriminated `__ptrauth` pointers, rejects atomics on the former, and checks normal type errors on the latter across Apple and AArch64 Linux targets with `-fptrauth-intrinsics`. High-risk integration area: ptrauth qualifiers must constrain atomic builtins without breaking ordinary type-checking.

## `sources/llvm-project/clang/test/Sema/ptrauth-indirect-goto.c`
Tests `-fptrauth-indirect-gotos` restrictions on label-address arithmetic. It rejects subtraction and addition involving `&&label` expressions before indirect `goto`. This protects codegen/security assumptions for authenticated indirect gotos.

## `sources/llvm-project/clang/test/Sema/ptrauth-intptr-qualifier.c`
Validates that `__ptrauth` qualifiers only apply to pointers or pointer-sized integers. It rejects small and oversized integer types, allows `unsigned long long`/`size_t`-like cases, and forbids ptrauth-qualified parameter/return types. This is core qualifier-placement checking.

## `sources/llvm-project/clang/test/Sema/ptrauth-intrinsics-macro.c`
Positive smoke test for `<ptrauth.h>` macro wrappers, both with and without `-fptrauth-intrinsics`. It exercises strip/sign/auth/blend/type/string/sign_constant helpers and shows the header’s macros type-check cleanly. Integration role is public header usability.

## `sources/llvm-project/clang/test/Sema/ptrauth-qualifier.c`
Broad semantic suite for the `__ptrauth` type qualifier in C23 mode. It checks feature macros, valid/invalid qualifier forms, redeclaration mismatches, `_Generic` behavior, pointer-auth qualification propagation through typedefs and pointers-to-pointers, non-trivial-to-copy unions/structs, and bans on parameter/return qualification. This is the main front-end contract for ptrauth-qualified types.

## `sources/llvm-project/clang/test/Sema/ptrauth-struct-function-ptr-field.c`
Parser regression for a struct field declared as a ptrauth-qualified function pointer. The expected result is a parse error at field syntax, so this is guarding an edge case in declarator parsing rather than semantics.

## `sources/llvm-project/clang/test/Sema/ptrauth.c`
Main builtin semantic test for ptrauth intrinsics under `-fptrauth-intrinsics`. It covers builtin arity, valid key constants, pointer-vs-nonpointer operands, null-pointer warnings, result typing, and especially `__builtin_ptrauth_sign_constant` restrictions on globals/functions and discriminator forms. Integration role is builtin type checking plus target-specific key validation.

## `sources/llvm-project/clang/test/Sema/recover-expr-gh88008-nocrash.c`
Crash-recovery regression for designated initializer expressions referencing an incomplete type member (`t->y`). Purpose is not rich semantics but ensuring Clang emits the incomplete-type error without crashing during recovery.

## `sources/llvm-project/clang/test/Sema/recover-goto.c`
Minimal parser-recovery test for an undeclared label and missing closing brace. It ensures both diagnostics appear and brace matching remains stable after the `goto` error.

## `sources/llvm-project/clang/test/Sema/redefine_extname.c`
Tests that `#pragma redefine_extname` only applies to external C declarations. The visible case is a `static` function that should warn rather than be renamed, plus an unrelated `__int128_t` redefinition error that likely keeps parser state honest. Integration is pragma applicability checking.

## `sources/llvm-project/clang/test/Sema/redefine_extname.cpp`
Comprehensive C++ behavior test for `#pragma redefine_extname`, with LLVM IR `FileCheck`. It shows renaming works for `extern "C"` functions/variables, warns for ordinary C++ globals, suppresses warnings in namespaces/classes, preserves warnings in `extern "C++"` and global-scope friends, and confirms local variables/parameters are unaffected. This file ties semantic rename rules to emitted symbol names.

## `sources/llvm-project/clang/test/Sema/redefinition-same-header.c`
Driver + Sema regression for repeated inclusion of an unguarded header created in `RUN` lines. It expects the redefinition error plus notes pointing at multiple include sites and suggesting include guards or `#pragma once`. Integration role is include-stack diagnostic quality.

## `sources/llvm-project/clang/test/Sema/redefinition.c`
Basic C redefinition coverage: repeated function definition, implicit-int old-style parameter issue, and unsupported C99 redefinition of an `extern inline` function. This protects core function-definition conflict diagnostics.

## `sources/llvm-project/clang/test/Sema/reserved-identifier.c`
Large `-Wreserved-identifier` coverage suite. It differentiates system-header/macros from user code, warns on global `_foo`, `__foo`, labels/enums/structs/typedefs with reserved spellings, suppresses some locals, and avoids double-warning on redeclarations. Integration role is lexical naming diagnostics with declaration-context sensitivity.

## `sources/llvm-project/clang/test/Sema/restrict-qualifier.c`
Modern C2y/C23-style positive version of array `restrict` behavior. It uses `_Generic` and function-type comparisons to show how `restrict` distributes through array typedefs, then rejects invalid function-pointer and non-pointer applications. Study alongside the pre-C23 compatibility variant.

## `sources/llvm-project/clang/test/Sema/return-non-void.c`
Minimal warning/error test that `return;` in a non-void function is diagnosed in both C99 and C90 verification modes. This isolates one canonical return-type mismatch.

## `sources/llvm-project/clang/test/Sema/return-noreturn.c`
Tests `-Wmissing-noreturn` inference and contradictory `noreturn` definitions, including blocks and infinite loops. It distinguishes functions that could be marked `noreturn` from those incorrectly declared `noreturn` but able to return. Integration role is CFG-based termination analysis.

## `sources/llvm-project/clang/test/Sema/return-silent.c`
Confirms that disabling `-Wreturn-type` suppresses both “non-void returns no value” and “void returns a value” diagnostics. It is a negative-control file for warning-group gating.

## `sources/llvm-project/clang/test/Sema/return-type-mismatch.c`
Separates `-Wreturn-type` from `-Wreturn-mismatch`. It checks value-vs-void return statement mismatches and CFG “may fall off end” warnings under different warning enablements. Useful for understanding Clang’s split between statement-local and path-sensitive return diagnostics.

## `sources/llvm-project/clang/test/Sema/return.c`
Large return-analysis regression suite. It covers bare `return` mismatches, noreturn callees in expressions, short-circuit flow, switches, infinite loops, blocks, static inline analysis, ignored qualifiers on return types, enum-switch exhaustiveness, `__builtin_unreachable`/`__builtin_assume`, and statement-expression returns. This is a central CFG and diagnostic behavior file; changes here often reflect return-path analysis shifts.

## `sources/llvm-project/clang/test/Sema/riscv-asm.c`
RISC-V inline-asm/register-variable validation on 32/64-bit targets. It accepts GPR/FPR clobber names and rejects global register variables whose C type size mismatches the hardware register or that bind to unsuitable FP registers. Integration role is target register-name tables and global register variable constraints.

## `sources/llvm-project/clang/test/Sema/riscv-bad-intrinsic-pragma.c`
Warning-only parser test for `#pragma clang riscv intrinsic ...`. It rejects unknown forms, wrong first tokens, and extra trailing tokens, then `FileCheck`s that no spurious warnings remain. This is about pragma spelling validation, not intrinsic semantics.

## `sources/llvm-project/clang/test/Sema/riscv-fp16.c`
RISC-V ABI restriction test for `__fp16` in function parameters and return types. It rejects direct `__fp16` arguments/results but allows pointer forms, across declarations, function pointers, typedefs, and old-style definitions. Integration role is target ABI semantic constraints.

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-qci.c`
Tests RISC-V `interrupt` attribute support for Andes/QCI-style `"qci-nest"` and `"qci-nonest"` modes, including emitted LLVM attributes when `+xqciint` is enabled. Negative coverage checks string-literal requirements, invalid combinations, feature gating, and order dependence with `target("arch=+xqciint")`. This ties front-end validation to backend attribute strings.

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-rnmi.c`
Equivalent test for `"rnmi"` interrupt kind requiring `+smrnmi`. It verifies IR emission, feature gating, invalid combinations with machine/supervisor interrupts, and unsupported spelling warnings. Good for extension-gated attribute arguments.

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr-sifive.c`
Covers SiFive CLIC-specific interrupt attribute modes requiring `+experimental-xsfmclic`. It checks stack-swap/preemptible combinations, repeat forms, interaction with `"machine"`, emitted IR strings, invalid arity/type combinations, unsupported spellings, and `target("arch=+xsfmclic")` order sensitivity. This is a dense target-attribute composition test.

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr.c`
Base RISC-V `interrupt` attribute suite. It validates supported `"machine"`/`"supervisor"`/default modes, repeated attributes, function-only and `void`/no-parameter requirements, bad string/type arguments, invalid multi-kind combinations, and IR lowering. Integration role is default attribute normalization plus semantic checks.

## `sources/llvm-project/clang/test/Sema/riscv-interrupt-attr.cpp`
Small C++ attribute-syntax version using `[[gnu::interrupt]]`. It verifies duplicate warnings and default machine-mode IR emission. This ensures GNU-style C++ attributes hit the same RISC-V interrupt machinery.

## `sources/llvm-project/clang/test/Sema/riscv-intrinsic-pragma.c`
Positive acceptance test for `#pragma clang riscv intrinsic vector` with `+v`. It is intentionally minimal and serves as the non-error counterpart to the bad-pragma file.

## `sources/llvm-project/clang/test/Sema/riscv-rvv-explicit-casts-fixed-size.c`
Positive test that fixed-length RVV vector types created with `riscv_rvv_vector_bits(__riscv_v_fixed_vlen)` can be explicitly cast to/from various RVV scalable types when lane counts line up. It uses macro-generated cast functions across float/int 32/64-bit types. Integration role is explicit cast legality between VLS and VLA RVV representations.

## `sources/llvm-project/clang/test/Sema/riscv-rvv-lax-vector-conversions.c`
Checks how `-flax-vector-conversions={none,integer,all}` affects implicit conversions between RVV fixed-length, GNU vector, and scalable RVV types. The comments encode expected diagnostics per mode, especially distinguishing element-kind conversions from LMUL/shape mismatches that should always fail. Study this for conversion-policy boundaries.

## `sources/llvm-project/clang/test/Sema/riscv-rvv-vector-exp-ops.c`
Negative test for `__builtin_elementwise_exp` and `exp2` on a RVV type from `<riscv_vector.h>`. The expected error is that the builtin requires scalar/vector floating-point types, so this likely guards an implementation gap or deliberate exclusion for these RVV opaque vector types.

## `sources/llvm-project/clang/test/Sema/riscv-rvv-vector-log-ops.c`
Same pattern for `__builtin_elementwise_log`, `log10`, and `log2` with RVV vector operands. Integration role is builtin type classification against RVV vector types.

## `sources/llvm-project/clang/test/Sema/riscv-rvv-vector-trig-ops.c`
Same negative coverage for trig/hyperbolic elementwise builtins (`asin`, `acos`, `atan`, `atan2`, `sin`, `cos`, `tan`, `sinh`, `cosh`, `tanh`) on RVV vectors. Useful for mapping which generic math builtins currently exclude RVV vector types.

## `sources/llvm-project/clang/test/Sema/riscv-sve-vector-pow-ops.c`
Despite the filename, this is a RISC-V RVV test for `__builtin_elementwise_pow` on `vfloat32mf2_t`. It expects rejection on RVV vectors, again exercising builtin type acceptance boundaries.

## `sources/llvm-project/clang/test/Sema/riscv-types.c`
AST-print regression enumerating many built-in RVV type spellings, including integer/float/bool/tuple/bfloat16/float8 variants under several target features. It also checks typedef compatibility in a conditional expression. Integration role is exposed builtin type names and pretty-printing stability.

## `sources/llvm-project/clang/test/Sema/riscv-vector-float16-check.c`
Feature-gating test for RVV `vfloat16*` and tuple types when `zfh` is present but `zvfh/zvfhmin` is not. It expects every use site, declaration, and return to diagnose missing vector half-float support. This is target-feature enforcement for RVV typedefs.

## `sources/llvm-project/clang/test/Sema/riscv-vector-float32-check.c`
Equivalent gating for `vfloat32*` requiring `zve32f`. The target only has `zve32x`, so uses of `vfloat32m1_t` and `vfloat32m1x2_t` must fail everywhere.

## `sources/llvm-project/clang/test/Sema/riscv-vector-float64-check.c`
Equivalent gating for `vfloat64*` requiring `zve64d`. It ensures missing double-precision vector support is diagnosed at declaration, use, and return sites.

## `sources/llvm-project/clang/test/Sema/riscv-vector-int64-check.c`
Equivalent gating for `vint64*` requiring `zve64x`. This protects RVV integer-width feature predicates.

## `sources/llvm-project/clang/test/Sema/riscv-vector-types-support.c`
Single-case test that `riscv_rvv_vector_bits` is unavailable on targets missing `zve32x`. It exercises early attribute support diagnostics rather than specific vector operations.

## `sources/llvm-project/clang/test/Sema/riscv-vector-v-check.c`
Negative feature test for a large set of RVV arithmetic intrinsics when only `zve64x` is enabled and full `v` is missing. Each call from `<riscv_vector.h>` should diagnose “builtin requires … v”. This isolates builtin feature requirements from mere type availability.

## `sources/llvm-project/clang/test/Sema/riscv-vector-zve32x-check.c`
Checks that core RVV integer and mask builtins types themselves require `zve32x`. Every use of `__rvv_int{8,16,32}*` and `__rvv_bool*` is expected to fail without that extension. Integration role is builtin-type availability gating.

## `sources/llvm-project/clang/test/Sema/riscv-vector-zve64x-check.c`
Checks the next feature tier, where `zve32x` is present but `zve64x` is not. It rejects narrow-LMUL combinations and 64-bit element/mask types that need `zve64x`. Good study material for RVV ELEN/LMUL gating.

## `sources/llvm-project/clang/test/Sema/rounding-math.c`
Constant-folding behavior test with and without `-frounding-math`. It uses `_Static_assert`, typedef sizes, enum values, bitfields, and VLA/negative-size distinctions to show when `1.0/3.0` expressions are folded and when warnings differ. Integration role is semantic constant-evaluation policy under non-default FP environment assumptions.

## `sources/llvm-project/clang/test/Sema/rvv-andes-required-features-invalid.c`
Negative required-feature checks for Andes vector intrinsics from `<andes_vector.h>`. It combines missing type-feature diagnostics (`bfloat16`, `float16`) with missing intrinsic-extension diagnostics (`xandesvbfhcvt`, `xandesvpackfph`). This guards compound feature requirements.

## `sources/llvm-project/clang/test/Sema/rvv-required-features-invalid.c`
Negative required-feature checks for standard and SiFive RVV intrinsics. It covers 64-bit-only indexed load/store, missing SiFive extension intrinsics, missing `zvfbfmin` for bfloat16 types, and missing extension requirements like `zvfbfwma`/`xsfvfwmaccqqq`. Integration role is feature-gated intrinsic availability.

## `sources/llvm-project/clang/test/Sema/rvv-required-features.c`
Positive counterpart with all needed features enabled. It ensures representative standard RVV and SiFive intrinsics compile cleanly, acting as a smoke test for the same feature gates exercised negatively elsewhere.

## `sources/llvm-project/clang/test/Sema/scope-check.c`
Large control-flow legality suite for jumping across VLAs, cleanup variables, typedef’d VLAs, statement expressions, switch cases, indirect gotos, blocks, and `asm goto`. It validates “cannot jump … bypasses initialization” diagnostics and possible-target notes. This is a central semantic scope/CFG correctness file; fragile areas are label reachability and extension-specific control flow.

## `sources/llvm-project/clang/test/Sema/scoped-atomic-ops.c`
Semantic coverage for `__scoped_atomic_*` builtins across AMDGCN, x86_64, and SPIR/SPIR-V. It checks arity, valid memory scope enums, pointer/integer requirements, allowed operations on integer vs float types, compare-exchange/exchange forms, and return typing. Integration role is builtin signature validation plus scope-argument checking.

## `sources/llvm-project/clang/test/Sema/self-comparison.c`
Warning tests for tautological self-comparisons and constant array comparisons. It covers scalars, pointers, arrays, macro-expansion suppression, weak arrays, and unevaluated contexts like `sizeof`. Integration role is warning heuristics that must avoid noisy false positives.

## `sources/llvm-project/clang/test/Sema/sentinel-attribute-block.c`
Crash/regression test that applying `__sentinel__` to a block variable emits a warning rather than crashing. Very small, but it protects attribute handling on block types.

## `sources/llvm-project/clang/test/Sema/sentinel-attribute.c`
Main `sentinel` attribute suite. It checks invalid placement on variables, arity/type constraints for attribute arguments, variadic-only applicability, missing-sentinel call warnings, and parseable fix-it output that suggests appending `(void*)0` or `nullptr`. Integration role is attribute semantics plus diagnostic fix-it generation.

## `sources/llvm-project/clang/test/Sema/shift-bool.c`
C warning coverage for shifting boolean-valued comparison expressions under `-Wshift-bool`. It mostly relies on standard shift-count diagnostics, showing that comparison results are treated as integers in C. Study together with the C++ variant, where bool-specific right-shift warnings appear.

## `sources/llvm-project/clang/test/Sema/shift-bool.cpp`
C++ `-Wshift-bool` test focused on actual `bool` operands. Left shifts are allowed silently here, while right shifts warn about implicit `bool`-to-`int` conversion; negative counts also warn. Integration role is language-specific shift diagnostics.

## `sources/llvm-project/clang/test/Sema/shift-count-negative.c`
Constant-expression diagnostics for negative shift counts in enum initializers, across C and C++. C permits GNU folding with a warning; C++ rejects non-constant expressions and notes the negative count. This file isolates constexpr-vs-extension behavior.

## `sources/llvm-project/clang/test/Sema/shift-count-overflow.c`
Same structure for shift counts greater than or equal to type width (`1<<32`). It differentiates GNU-folding warnings in C from hard constant-expression errors in C++.

## `sources/llvm-project/clang/test/Sema/shift-negative-value.c`
Same structure for left-shifting a negative value (`-1<<29`). It guards UB diagnostics in constant-expression contexts across C and C++ modes.

## `sources/llvm-project/clang/test/Sema/shift.c`
Broad shift diagnostic regression suite. It covers negative and oversized counts, sign-bit-setting, shifting negative signed values, implicit conversion effects, unreachable-code suppression, vector shifts and vector-size mismatches, all under `-Wshift-sign-overflow`. This is a central file for both scalar and vector shift warnings/errors.

## `sources/llvm-project/clang/test/Sema/short-enums.c`
Very small ABI/config test for `-fshort-enums`. It asserts that `enum x` becomes size 1 under the Itanium ABI triple when the flag is enabled. Integration role is enum layout option handling.

## `sources/llvm-project/clang/test/Sema/sifive-xsfmm.c`
Argument-constraint validation for SiFive matrix/misc vector intrinsics from `<sifive_vector.h>`. It checks range and multiple-of-N requirements on immediate-like parameters for `__riscv_sf_mm_*` and `__riscv_sf_vtzero_*`. This is semantic checking for intrinsic immediates, which is ABI/codegen relevant.

## `sources/llvm-project/clang/test/Sema/sifive_sf_vset_invalid.c`
Negative immediate-range test for SiFive `vset*` intrinsics. It verifies precise valid ranges for `tn/tm/tk`-style parameters under `+xsfmmbase`. Useful for quick reference on frontend immediate validation.

## `sources/llvm-project/clang/test/Sema/sign-compare-enum.c`
`-Wsign-compare` behavior for enums with only nonnegative values vs enums containing negatives, across Linux/Windows and C/C++. The target-dependent nuance is that Windows C treats positive enums as `int`, so some unsigned comparisons warn there. Integration role is enum signedness modeling.

## `sources/llvm-project/clang/test/Sema/sign-conversion.c`
Small `-Wsign-conversion` test ensuring direct initialization and conditional-operator conversions that change signedness warn, while left shift of literal `1` remains specially accepted. It targets warning classification rather than core semantics.

## `sources/llvm-project/clang/test/Sema/sizeless-1.c`
Large AArch64 SVE sizeless-type semantics suite. It rejects non-local sizeless objects, `sizeof`/`alignof`, arrays/fields/atomics/alignment attributes, pointer arithmetic, scalar control-flow use, casts, overload mismatches, and many initializer forms, while allowing local variables, passing/returning, varargs, and `_Generic` matching where appropriate. This is a core contract file for sizeless SVE type restrictions.

## `sources/llvm-project/clang/test/Sema/source_location.c`
Positive test for `__builtin_FILE`, `__builtin_FILE_NAME`, `__builtin_FUNCTION`, `__builtin_FUNCSIG`, `__builtin_LINE`, and `__builtin_COLUMN`. It checks constant-expression usability, interaction with `#line`, empty function-name behavior at file scope, and const-string mode differences. Integration role is source-location builtin lowering and literal typing.

## `sources/llvm-project/clang/test/Sema/spirv-address-space.c`
SPIR-V address-space conversion diagnostics. It defines several address-space-qualified pointer macros and verifies which returns are accepted implicitly and which require explicit casts due to address-space changes, including OpenCL spelling. This is ABI/codegen-adjacent pointer type safety for SPIR-V.

## `sources/llvm-project/clang/test/Sema/stack_protector_ignore.c`
Attribute applicability test for `stack_protector_ignore`. It warns on globals, functions, and local statics, accepts ordinary local variables, and rejects bogus arguments. Integration role is local-variable-only attribute enforcement.

## `sources/llvm-project/clang/test/Sema/statements.c`
Mixed statement-expression and control-flow regression suite. It covers GNU statement expressions as return values and array bounds, returning label addresses, nested switches, enum-switch warnings, local label use inside statement expressions, and result-type rules for empty trailing statements. This file is useful when tracing GCC-extension semantics and recovery behavior.

## `sources/llvm-project/clang/test/Sema/static-array.c`
Semantic tests for C array parameters with `static` and qualifiers in declarators. It checks non-null/size warnings at call sites, illegal uses outside function prototypes or in non-outermost array derivations, and odd interactions with blocks/functions. Integration role is parameter contract diagnostics and declarator legality.

## `sources/llvm-project/clang/test/Sema/static-assert.c`
Comprehensive `_Static_assert` / `static_assert` diagnostics across C11, C99 extension, MS compatibility, and C++. It covers constant-expression folding, failed assertions, message requirements, use inside functions/structs/macros, unevaluated string-literal escape handling, and pedantic extension warnings. This is a central file for assertion parsing and constant-evaluation diagnostics.

## `sources/llvm-project/clang/test/Sema/static-init.c`
Tests what counts as a compile-time constant for static initialization. It rejects initializers based on another non-const static, certain pointer-to-integer casts in aggregate initializers, and accepts some self-address integer initializations. Integration role is C constant-expression rules for globals/statics.

## `sources/llvm-project/clang/test/Sema/stdcall-fastcall-x64.c`
Calling-convention attribute behavior on x86_64 Linux, where `stdcall`/`fastcall` are unsupported. It warns on non-function placement and on unsupported CCs across several attribute combinations, rather than producing i386-style compatibility errors. This is target-specific ABI diagnostics.

## `sources/llvm-project/clang/test/Sema/stdcall-fastcall.c`
i386 version where `stdcall` and `fastcall` are meaningful and incompatible. It checks non-function placement warnings, prototype restrictions, prior-declaration conflicts, and incompatibility with `cdecl`/`regparm`. Integration role is x86 CC type-system enforcement.

## `sources/llvm-project/clang/test/Sema/stmt-expr-in-default-arg.cpp`
C++20 test that GNU statement expressions cannot appear in default function arguments or default non-type template arguments. It exercises ordinary functions, lambdas, template lambdas, templates, and some intentionally malformed nested statement-expression syntax. Integration role is C++ language-rule rejection of GNU extensions in default arguments.

## `sources/llvm-project/clang/test/Sema/stmtexpr-init.c`
Statement-expression initialization rules. It rejects statement expressions at file scope, allows them for automatic locals, and rejects them for static local initializers because those require compile-time constants. This is a clean scope/constant-init distinction test.

## `sources/llvm-project/clang/test/Sema/stmtexprs.c`
Small warning-behavior test for `__builtin_assume` containing GNU statement expressions. Pure statement expressions are accepted without side-effect warnings; a nested call inside a conditional statement expression causes the assumption to be ignored. Integration role is side-effect analysis for assumptions.
