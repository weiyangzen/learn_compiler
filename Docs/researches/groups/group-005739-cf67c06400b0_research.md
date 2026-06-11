## `sources/llvm-project/clang/test/CodeGen/arm-bf16-convert-intrinsics.c`
Purpose: validates NEON bf16<->f32 conversion intrinsics across AArch64 and ARM hardfp/softfp ABIs. Key symbols are `vcvt_f32_bf16`, `vcvtq_{low,high}_f32_bf16`, `vcvt{,q_low,q_high}_bf16_f32`, `vcvth_bf16_f32`, and `vcvtah_f32_bf16`; checks show A64 often lowers to shifts/`fptrunc`, while A32 uses `llvm.arm.neon.vcvtfp2bf*` and softfp adds heavy integer/vector coercions. Dependencies are `<arm_neon.h>` plus `opt` cleanup passes; the main risk is brittle ABI-sensitive check patterns, especially around softfp packing and inactive/high-half lane assembly.

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-dotprod-intrinsics.c`
Purpose: covers bf16 dot-product and matrix-multiply intrinsics lowering. Important symbols are `vbfdot*`, `vbfmmlaq_f32`, `vbfmlalbq_f32`, `vbfmlaltq_f32`, and their `lane`/`laneq` forms; the expected IR calls `llvm.arm.neon.bfdot`, `bfmmla`, `bfmlalb`, and `bfmlalt`, with lane forms expanded via `extractelement`, `shufflevector`, and replicated bf16 vectors. Integration is through `<arm_neon.h>` and ARM NEON intrinsics; risk is mostly in constant-lane replication and keeping wrapper lowering stable across ABI modes.

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-params-returns.c`
Purpose: checks how bf16 scalars and bf16x4 vectors are passed and returned under AAPCS hardfp, softfp, AArch64, and a no-NEON AArch64 variant. Key coverage is that `__bf16` stays `bfloat`, but `bfloat16x4_t` is coerced to `<2 x i32>` on ARM softfp and remains `<4 x bfloat>` where the ABI permits it. This is an ABI contract test tied to `<arm_neon.h>` and target feature gating; risk is frontend/backend disagreement on legal IR types versus calling convention coercions.

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-reinterpret-intrinsics.c`
Purpose: exhaustively verifies bf16 reinterpret intrinsics on AArch32 NEON+bf16. The file checks that `vreinterpret{,q}_*_*` wrappers lower to plain `bitcast`s between bf16 vectors and integer/float/poly vector types, with a commented `poly128_t` TODO showing missing AArch32 support. Integration is entirely through `<arm_neon.h>` plus `instcombine`; risk is that this test is intentionally sensitive to canonicalized IR shapes, including cases where the result is returned directly from the incoming SSA value.

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-softfloat.c`
Purpose: negative/positive diagnostic coverage for `__bf16` availability on ARM. It proves bf16 is rejected for `-mfloat-abi=soft`, `-mfpu=none`, and `+nofp` combinations even if `+bf16` is present, but accepted once `+fp` is enabled. The only symbol is `extern __bf16 var;`; risk is target-feature gating regressions or error text changes.

## `sources/llvm-project/clang/test/CodeGen/arm-bitfield-alignment.c`
Purpose: validates bitfield layout and load width differences for ARM32 versus AArch64. The struct `T` has mixed-width bitfields, and checks cover both dumped layout metadata (`CGBitFieldInfo`) and emitted IR, including ARM32 using `{ i32, i8 }` storage while AArch64 packs into `i64`. Integration role is ABI/layout correctness; risk is silent record-layout drift that would break interop even if source semantics still compile.

## `sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-1.c`
Purpose: tests function-level `target("branch-protection=...")` overrides. Important cases are `none`, `standard`, `bti`, `pac-ret`, `pac-ret+b-key`, and `pac-ret+leaf`, with checks on emitted function attributes like `"branch-target-enforcement"` and `"sign-return-address"="all|non-leaf"`. Integration is with Clang’s target-attribute parser and IR attribute emission; risk is canonicalization/order bugs when per-function attributes interact with global branch-protection flags.

## `sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-2.c`
Purpose: validates `-mbranch-protection=` driver/frontend plumbing on Armv8.1-M. It checks both per-function attributes on `foo` and module flags such as `!"branch-target-enforcement"` and `!"sign-return-address-all"`, distinguishing `none`, `pac-ret`, `pac-ret+leaf`, and `bti`. Study note: this file is about consistency between function attrs and module metadata, so it is useful for tracking bugs where one is emitted without the other.

## `sources/llvm-project/clang/test/CodeGen/arm-build-attributes.c`
Purpose: tiny assembly test ensuring `-mcpu=cortex-a5 -mfpu=vfpv4-d16` emits `.fpu vfpv4-d16`. There are no interesting source symbols beyond `foo`; the integration point is driver-to-assembler attribute emission. Risk is narrow but important for downstream assemblers and object attribute consumers.

## `sources/llvm-project/clang/test/CodeGen/arm-byval-align.c`
Purpose: checks byval ABI lowering for a struct with an `long long` member and bitfield. The key expectation is a parameter attribute `byval(%struct.foo) align 8`, proving Clang preserves the stronger alignment on the copied argument object. Integration role is ARM ABI correctness; risk is under-aligned byval copies causing runtime faults or ABI mismatches.

## `sources/llvm-project/clang/test/CodeGen/arm-cc.c`
Purpose: exercises default calling convention selection across Darwin/Linux, APCS/AAPCS, and bare-metal AAPCS-VFP. The only code path is `f()` calling `g()`, but checks distinguish `arm_apcscc`, `arm_aapcscc`, and default CC depending on target triple and ABI. Risk is target-specific CC defaults drifting, which would break binary compatibility at call boundaries.

## `sources/llvm-project/clang/test/CodeGen/arm-cde-gpr.c`
Purpose: tests Arm CDE general-purpose-register intrinsics from `<arm_cde.h>`. Important symbols are `__arm_cx{1,2,3}{,a,d,da}`; 64-bit forms lower through `{ i32, i32 }` LLVM intrinsic returns that are manually reassembled with shifts/or, while accumulator forms split incoming `uint64_t` into low/high halves. Integration is with `llvm.arm.cde.cx*`; risk is operand ordering mistakes or bad 64-bit pack/unpack logic.

## `sources/llvm-project/clang/test/CodeGen/arm-cde-reinterpret.c`
Purpose: verifies `__arm_vreinterpretq_*_*` behavior for CDE/MVE vectors. Little-endian cases become direct `bitcast`s, while big-endian cases call `llvm.arm.mve.vreinterpretq.*`, so the file is explicitly endianness-sensitive. Study note: this is a good reference for when MVE reinterpretation is semantic no-op versus when byte order forces a target intrinsic.

## `sources/llvm-project/clang/test/CodeGen/arm-cde-vec.c`
Purpose: covers vector CDE intrinsics and their predicated `_m` variants. Key symbols are `__arm_vcx{1,2,3}q{,a}` and masked forms; most wrappers bitcast typed vectors through `<16 x i8>` carriers, while predicates go through `llvm.arm.mve.pred.i2v.*` before reaching `llvm.arm.cde.vcx*q*.predicated.*`. Risks are lane-width/predicate mismatches and mistakes in typed-vector-to-byte-vector coercions.

## `sources/llvm-project/clang/test/CodeGen/arm-cde-vfp.c`
Purpose: tests scalar floating-point CDE intrinsics using integer-typed wrapper APIs. Functions like `__arm_vcx{1,2,3}{,a}_u32` and `__arm_vcx{1,2,3}{,a}d_u64` bitcast integers to `float`/`double`, call `llvm.arm.cde.vcx*.f32/f64`, then bitcast results back. Integration role is frontend builtin lowering; risk is that the integer API surface could accidentally lose its bitwise reinterpret semantics.

## `sources/llvm-project/clang/test/CodeGen/arm-clear.c`
Purpose: smoke-tests lowering of `__clear_cache(ptr, ptr2)` on ARM Darwin. The checks are intentionally minimal, verifying the builtin remains in IR with pointer loads visible rather than disappearing too early. Risk is mostly regression in builtin expansion or signature handling.

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-attr.c`
Purpose: checks CMSE security attributes on function pointers and entry functions, with and without `-mcmse`. Important symbols are `cmse_nonsecure_call` on callback typedefs and `cmse_nonsecure_entry` on `f3`/`f4`; when enabled, these become function/call-site IR attributes, and when disabled they should not appear. Integration is with attribute parsing and secure-firmware codegen; risk is silent attribute dropping or leaking CMSE attrs into non-CMSE builds.

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-call.c`
Purpose: validates `cmse_nonsecure_call` propagation through globals, typedefs, arrays, and indexed indirect calls. The important behavior is that only calls through qualified pointers receive the `"cmse_nonsecure_call"` attribute, regardless of how much type sugar or array indirection is involved. Study note: this file is mainly about preserving security qualifiers through type desugaring and lvalue-to-rvalue transformations.

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-nonsecure.c`
Purpose: exercises `<arm_cmse.h>` helper APIs in a non-secure build. `cmse_TT` and `cmse_TTT` are expected to lower to `llvm.arm.cmse.tt`/`ttt`, while `tta`/`ttat` must not appear; higher-level helpers like `cmse_check_address_range` and `cmse_check_pointed_object` reuse the same primitive set. Risk is mode confusion between secure and non-secure header expansions.

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-secure.c`
Purpose: secure-mode companion to the previous file. Under `-mcmse`, the code expects all four primitives (`tt`, `ttt`, `tta`, `ttat`) and accesses a wider set of `cmse_address_info_t.flags`, including secure/nonsecure and IDAU/SAU fields. Integration role is secure-header lowering; risk is incomplete secure-mode builtin coverage.

## `sources/llvm-project/clang/test/CodeGen/arm-cmse.c`
Purpose: direct builtin smoke test for `__builtin_arm_cmse_TT`, `TTT`, `TTA`, and `TTAT`. Each wrapper must map straight to the corresponding LLVM intrinsic. This is the narrowest frontend mapping test; risk is builtin name-to-intrinsic drift.

## `sources/llvm-project/clang/test/CodeGen/arm-cortex-cpus.c`
Purpose: checks that Cortex-M3 and Cortex-M4 do not imply hardware divide build attributes. There is no functional code; the entire point is absence of `.eabi_attribute 44` in assembly. Integration role is target CPU feature table validation; risk is backend attribute emission accidentally advertising unsupported hardware behavior.

## `sources/llvm-project/clang/test/CodeGen/arm-crc32.c`
Purpose: validates ARM CRC builtins both for feature gating and IR lowering. The file checks that `__builtin_arm_crc32b` errors without `+crc`, while the various `crc32*` and `crc32c*` builtins lower to the right LLVM intrinsics; 64-bit forms explicitly split the input into two 32-bit chunks and chain word CRC operations. Risk is inconsistent diagnostics or incorrect 64-bit decomposition.

## `sources/llvm-project/clang/test/CodeGen/arm-eabi.c`
Purpose: tests whether large struct copies call `__aeabi_memcpy4` or plain `memcpy` depending on triple and `-meabi`. The source operation is a struct assignment through a pointer cast, so the file is really checking libcall selection policy rather than language semantics. Risk is target-runtime mismatch in emitted helper names.

## `sources/llvm-project/clang/test/CodeGen/arm-empty-args.cpp`
Purpose: covers ABI treatment of empty and near-empty structs in C, C++, old Clang ABI compatibility mode, WatchOS AAPCS16, and variadic argument consumption. Important symbols are `Empty`, `SuperEmpty`, `SortOfEmpty`, plus the `va_arg` tests that prove whether the type consumes stack/register space. This is a fragile ABI-compat file; study it when debugging record-classification or varargs layout regressions.

## `sources/llvm-project/clang/test/CodeGen/arm-execute-only.c`
Purpose: driver `-###` test for `-mexecute-only` and GCC-compatible `-mpure-code` across several ARM subtargets. The only checked behavior is whether `"+execute-only"` appears in the feature list. Integration is command-line option plumbing; risk is alias flags or negated options not being forwarded consistently.

## `sources/llvm-project/clang/test/CodeGen/arm-float-helpers.c`
Purpose: asserts Clang emits ordinary FP IR operations and conversions, not direct `__aeabi_*` calls, even on soft-float-sensitive ARM targets. It covers arithmetic, comparisons, and scalar casts for `float`/`double`, leaving helper-libcall insertion and required base-AAPCS calling convention to LLVM later. Risk is frontend hardcoding runtime helpers or emitting them with the wrong ABI.

## `sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics-header-warning.c`
Purpose: diagnostic test for legacy Microsoft-style ARM intrinsics used without the proper header. Calls such as `__dmb`, `__dsb`, `__yield`, and `__sev` must trigger implicit-declaration warnings plus notes recommending `<arm_acle.h>`. Integration role is developer-facing diagnostic quality; risk is warning text or header suggestion drift.

## `sources/llvm-project/clang/test/CodeGen/arm-former-microsoft-intrinsics.c`
Purpose: positive lowering test for those same former Microsoft spellings once `<arm_acle.h>` is included. The key mappings are to `llvm.arm.dmb/dsb/isb` and `llvm.arm.hint` with the correct hint immediates for `yield/wfe/wfi/sev/sevl`. Study note: this file documents the compatibility alias layer, not distinct hardware semantics.

## `sources/llvm-project/clang/test/CodeGen/arm-fp16-arguments.c`
Purpose: checks argument/return ABI for `__fp16` and `_Float16` under soft, hard, and `-fnative-half-arguments-and-returns`. All variants use IR type `half`, but hard-float functions get `arm_aapcs_vfpcc` while the others keep the normal calling convention. Risk is mixing up source type support with ABI transport rules.

## `sources/llvm-project/clang/test/CodeGen/arm-ha-alignstack.c`
Purpose: verifies passing homogeneous aggregates that carry larger source alignment than the normal VFP register ABI. Structures `S1`, `S2`, `D1`, and `D2` check that hard-float lowering may require `alignstack(8)` even when source alignment is 16 or 32, while soft-float versions are coerced to integer arrays. Risk is stack-slot alignment regressions for over-aligned HFAs.

## `sources/llvm-project/clang/test/CodeGen/arm-homogenous.c`
Purpose: broad HFA/HVA ABI classification test for structs, unions, arrays, vectors, variadics, and borderline register-fit cases on ARM and AArch64. Key symbols are the many aggregate typedefs plus calls/returns that prove whether values stay homogeneous, are coerced to integer arrays, or fall back to `sret`; the comments explicitly mark which unions should or should not count as homogeneous aggregates. This is high-value ABI study material because most risks are classification edge cases rather than simple type-size bugs.

## `sources/llvm-project/clang/test/CodeGen/arm-inline-asm.c`
Purpose: checks ARM inline-asm constraint lowering for `"=Q"`. The single `asm("str %1, %0" : "=Q"(f) : "r"(g));` should become LLVM asm with constraint string `"=*Q,r"`. Risk is constraint translation regressions that would miscompile inline asm despite valid C syntax.

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-attr.c`
Purpose: validates `interrupt` attribute variants and their IR encoding. On AAPCS targets the functions should use `arm_aapcscc` plus an `"interrupt"` attribute whose value matches `"IRQ"`, `"FIQ"`, `"SWI"`, `"ABORT"`, or `"UNDEF"`; the APCS GNU case keeps its normal CC but still carries the attribute. Risk is ABI-dependent CC selection getting decoupled from attribute emission.

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr-status-regs.c`
Purpose: assembly-level backend test for `interrupt_save_fp`. It proves Cortex-R saves/restores both `fpscr` and `fpexc`, while Cortex-M saves only `fpscr`, with correct push/pop sequencing in both ARM and Thumb modes. Integration is backend prologue/epilogue generation; risk is target-profile-specific state save omissions.

## `sources/llvm-project/clang/test/CodeGen/arm-interrupt-save-fp-attr.c`
Purpose: IR-level companion to the previous file. The functions must carry both interrupt metadata and `"save-fp"`, with the same AAPCS-versus-APCS calling convention split as plain `interrupt`. Study note: this file proves attribute propagation, while `arm-interrupt-save-fp-attr-status-regs.c` proves backend realization.

## `sources/llvm-project/clang/test/CodeGen/arm-long-calls.c`
Purpose: checks that `+long-calls` is reflected in emitted function `target-features` when enabled. The source body is trivial; the real subject is feature-attribute plumbing on a Thumbv7 iOS target. Risk is option loss between frontend parsing and IR attribute generation.

## `sources/llvm-project/clang/test/CodeGen/arm-mangle-bf16.cpp`
Purpose: single-purpose C++ ABI test for `__bf16` mangling. `void foo(__bf16)` must mangle as `_Z3foou6__bf16`, independent of whether `+bf16` is enabled for the target. Risk is tying name mangling to target legality instead of source-level type identity.

## `sources/llvm-project/clang/test/CodeGen/arm-metadata.c`
Purpose: checks ARM-specific module metadata emitted by Clang. The interesting flags are `!"min_enum_size"` and optionally `!"wchar_size"` under `-fshort-enums` or custom wchar settings. Integration role is LTO/toolchain metadata stability; risk is silent metadata omission that only shows up in later pipeline stages.

## `sources/llvm-project/clang/test/CodeGen/arm-mfp8.c`
Purpose: tests frontend IR representation for `mfloat8` vector/scalar types and `__mfp8`, even when the target feature list explicitly disables `fp8`. Key coverage includes ABI shape for `mfloat8x8_t`/`mfloat8x16_t` returns, scalar array storage as `<1 x i8>`, and element extract/insert expressed as integer vector ops, with separate C and C++ name checks. Risk is that evolving FP8 support could change placeholder IR/storage conventions or mangling.

## `sources/llvm-project/clang/test/CodeGen/arm-mfpu-none.c`
Purpose: assembly smoke test for `-mfpu=none` on Cortex-M4. Even though the function computes on `float`, the generated assembly must avoid `s` registers entirely. Integration role is backend instruction-selection restraint; risk is accidental VFP use on soft-float-only configurations.

## `sources/llvm-project/clang/test/CodeGen/arm-microsoft-intrinsics.c`
Purpose: verifies MSVC-style ARM builtin names are recognized only on the Windows/MS-compatibility target surface. `__ldrexd` and `_Move{To,From}Coprocessor{,2}` lower to LLVM intrinsics on `thumbv7-windows`, while the ARM EABI build is expected to error on undeclared functions. Risk is accidental exposure of Windows-only builtin names to non-Windows ARM environments.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/absneg.c`
Purpose: large MVE lowering suite for `vabsq`, `vnegq`, `vmvnq`, `vqabsq`, and `vqnegq`, including typed, polymorphic, masked `_m`, and masked-undef `_x` forms. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.pred.i2v.*`, and predicated LLVM intrinsics for abs/neg/mvn/qabs/qneg; the checks also encode saturating edge cases like negating the minimum signed value. Major risk is predicate-width correctness and preserving the distinction between merge-with-inactive versus undef-on-false lanes.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/admin.c`
Purpose: covers administrative MVE helpers rather than arithmetic. `vcreateq_*` packs two `uint64_t` values into typed vectors, using direct `bitcast` on little-endian but `llvm.arm.mve.vreinterpretq.*` on big-endian, while `vuninitializedq*` and polymorphic `vuninitializedq(...)` must return `undef`. Study note: this file is mainly about representation and endianness, not execution semantics.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/bitwise-imm.c`
Purpose: tests immediate-form MVE bitwise intrinsics `vbicq_n_*`, `vorrq_n_*`, and `vmvnq_n_*`, plus masked `_m` and `_x` variants and polymorphic overload spellings. The important IR pattern is constant canonicalization into splat masks combined with predicate materialization and either merge-select from the original/inactive value or select-from-`undef` for `_x`. Risk is immediate encoding/canonicalization drift and confusing masked-merge semantics with masked-undef semantics.
