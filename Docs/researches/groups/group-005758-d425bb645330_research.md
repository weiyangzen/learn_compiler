## `sources/llvm-project/clang/test/CodeGen/builtins-mips-msa.c`
- Purpose: broad CodeGen coverage for MIPS MSA builtins, checking that C intrinsics from `<msa.h>` lower to the expected `@llvm.mips.*` IR intrinsics.
- Important setup: lit requires `mips-registered-target`; run line enables `-target-feature +msa +fp64` and `-mfloat-abi hard`. Local `v8f16` typedef fills the half-precision vector gap beside MSA’s integer/float vector typedefs.
- Important symbols: one large `test()` function initializes signed/unsigned integer vectors plus `v8f16`/`v4f32`/`v2f64`, then exercises families such as `add*`, saturating ops, bit ops, compares, load/store, dot products, lane insert/extract, shifts/shuffles, and FP math.
- Dependencies/integration: depends on Clang’s MSA builtin definitions, `<msa.h>` signatures, and LLVM MIPS backend intrinsic naming/typing. This is effectively a front-end to backend ABI/lowering contract test.
- Risks/study notes: highly repetitive and intentionally exhaustive, so omissions or wrong `CHECK` types are the main maintenance risk. Several generic vector builtins (`and_v`, `or_v`, `xor_v`) are expected to bitcast through `<16 x i8>`, which is worth remembering when tracing apparent type mismatches.

## `sources/llvm-project/clang/test/CodeGen/builtins-mips.c`
- Purpose: CodeGen test for classic MIPS DSP/DSPR2 builtins, verifying lowering to `@llvm.mips.*` intrinsics rather than testing runtime semantics.
- Important setup: requires `mips-registered-target`; run line uses `-target-feature +dspr2`. The file defines small packed vector aliases (`v4i8`, `v2q15`, `v4q7`) and scalar DSP-style types (`q31`, `a64`).
- Important symbols: `foo()` covers DSP Rev 1 and Rev 2 builtin families: saturating add/sub, multiply-accumulate, pack/unpack, shifts, compares, extract/insert DSP register state, loads, and replication/pick helpers. `test_eh_return_data_regno()` separately checks target-specific EH register numbers.
- Dependencies/integration: exercises Clang builtin parsing, target feature gating, vector type handling, and LLVM MIPS DSP intrinsic selection.
- Risks/study notes: constants are chosen to trigger signed/unsigned and saturation-sensitive paths, but the file only asserts intrinsic selection. Good reference when mapping legacy MIPS DSP builtin names to LLVM intrinsic names.

## `sources/llvm-project/clang/test/CodeGen/builtins-ms.c`
- Purpose: verifies MS-style stack allocation builtins on 32-bit Windows targets.
- Important setup: compiled with `-fms-extensions -triple i686-pc-win32`. `capture(void *)` forces the allocated pointer to be materialized and used.
- Important symbols: `test_alloca()` checks `_alloca(n)` lowers to LLVM `alloca` with 16-byte alignment; `test_alloca_with_align()` checks `__builtin_alloca_with_align(n, 64)` becomes an `alloca` aligned to 8 bytes.
- Dependencies/integration: covers Clang’s Microsoft-compat builtin handling and alignment interpretation in CodeGen.
- Risks/study notes: the alignment argument to `__builtin_alloca_with_align` is in bits, so the observed IR alignment is bytes. This file is small but useful for understanding Clang’s MS extension lowering rules.

## `sources/llvm-project/clang/test/CodeGen/builtins-msp430.c`
- Purpose: target-specific sanity test for `__builtin_flt_rounds()` on MSP430.
- Important setup: requires `msp430-registered-target`; run line emits LLVM IR for `msp430-unknown-unknown`.
- Important symbols: `test_builtin_flt_rounds()` expects `__builtin_flt_rounds()` to become `@llvm.get.rounding()`, then truncate to `i16` before return.
- Dependencies/integration: ties generic floating-rounding builtin lowering to MSP430 ABI return width expectations.
- Risks/study notes: the function returns `int`, but the check explicitly expects a truncated `i16` return path, so this is really testing MSP430 integer ABI shaping as much as builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/builtins-multiprecision.c`
- Purpose: validates Clang’s multiprecision add-with-carry and sub-with-borrow builtins across integer widths and target ABIs.
- Important setup: run on `i686`, `x86_64`, and `x86_64-mingw32` at `-O3`; `unsigned long` width is intentionally target-dependent.
- Important symbols: `test_addcb/addcs/addc/addcl/addcll` and `test_subcb/subcs/subc/subcl/subcll` check lowering to pairs of `llvm.uadd.with.overflow.*` or `llvm.usub.with.overflow.*`, combining the two overflow flags with `or` and storing carry-out through the pointer argument.
- Dependencies/integration: depends on LLVM overflow intrinsics, ABI-specific integer widths, and Clang builtin signatures for carry/borrow style arithmetic.
- Risks/study notes: these builtins return the arithmetic result and separately write carry/borrow, so the check pattern matters: first overflowed add/sub, second carry-in add/sub, then `or` of flags. `unsigned long` polymorphism is the main portability point.

## `sources/llvm-project/clang/test/CodeGen/builtins-nondeterministic-value.c`
- Purpose: checks lowering of `__builtin_nondeterministic_value` to frozen poison for scalars and vectors.
- Important setup: uses scalar types plus `ext_vector_type` aliases `float4` and `bool4`.
- Important symbols: `clang_nondet_i/f/d/b` return `freeze <type> poison`; boolean handling shows `_Bool` storage normalization through `zext` to `i8`. `clang_nondet_fv` and `clang_nondet_bv` check vector cases, including boolean-vector packing via `shufflevector` and bitcast.
- Dependencies/integration: targets Clang’s IR generation for nondeterministic values and LLVM’s `freeze` semantics, not target-specific lowering.
- Risks/study notes: the builtin intentionally ignores the input value except for type deduction and storage shape. The bool-vector case is the subtle one because IR has `<N x i1>` but memory uses packed bytes.

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-mma.py`
- Purpose: generator script for the much larger NVPTX WMMA builtin test source; it enumerates valid builtin variants and emits both positive `FileCheck` cases and negative feature-gating checks.
- Important symbols/configuration: `MMAFrag` and `MMAOp` model fragment/type/geometry combinations; `make_mma_ops`, `make_ldst_ops`, `get_mma_ops`, and `get_ldst_ops` build the supported space. Feature logic lives in `is_geom_supported`, `is_type_supported`, `is_mma_variant_supported`, and `is_ldst_variant_supported`.
- Dependencies: Python stdlib only (`argparse`, `defaultdict`, `product`, `Template`). Global `ptx_version` and `gpu_arch` from CLI flags drive availability decisions.
- Integration role: encodes Clang/NVVM builtin naming rules (`get_builtin_prefix`, `get_ldst_builtin_name`, `get_mma_builtin_name`) and required PTX/SM thresholds, then prints a complete lit test source with conditional blocks and check prefixes.
- Risks/study notes: this file is the real specification for WMMA builtin coverage. Naming rules are irregular, especially TF32 load/store cases and layout encoding via `get_ilayout`; any target feature update must keep generator logic and emitted checks in sync.

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type-native.c`
- Purpose: CodeGen test for NVPTX native half-type builtins when `__fp16` is used directly, without `-fnative-half-type` feature-matrix complications.
- Important setup: requires NVPTX target; compiled for `sm_86` with `+ptx72` and `-fcuda-is-device`. Defines `__device__` and `__fp16v2`.
- Important symbols: `nvvm_native_half_types()` exercises scalar and vector half builtins for approximate exponentiation, FMA variants, min/max variants, `ldg`, and `ldu`, with checks against `llvm.nvvm.*f16*` and `*f16x2*` intrinsics.
- Dependencies/integration: validates builtin signatures that accept raw `__fp16` / `<2 x __fp16>` values and confirms global-load lowering (`!invariant.load`) versus `ldu` intrinsic calls.
- Risks/study notes: this is mostly a dense API-surface test. Distinguish `ldg` lowering as invariant loads from `ldu` lowering as explicit NVVM intrinsics; that difference is central in NVPTX builtin behavior.

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type.c`
- Purpose: feature-gated native-half builtin coverage across multiple PTX/SM combinations with `-fnative-half-type`.
- Important setup: many run lines vary `sm_53`, `sm_75`, `sm_80`, `sm_86`, PTX 65/70/72, and both `nvptx`/`nvptx64`. Checks are split by prefixes like `CHECK_PTX70_SM80`.
- Important symbols: small device functions group builtin families by availability: `nvvm_ex2_sm75`, min/max on SM80 and SM86, FMA families on SM53/SM80, `fabs`, plus `nvvm_ldg_native_half_types` and `nvvm_ldu_native_half_types`.
- Dependencies/integration: directly tests Clang feature gating for NVVM half builtins and correct lowering to PTX-version-specific intrinsics.
- Risks/study notes: availability is architecture-sensitive, so the `#if __CUDA_ARCH__` guards are part of the test contract. This file is a good quick map from half builtin family to minimum SM/PTX level.

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx.c`
- Purpose: large umbrella CodeGen test for NVPTX builtins spanning special registers, sync/vote/shuffle, atomics, async copy, mbarriers, loads, and many numeric conversion intrinsics.
- Important setup: extensive run matrix across PTX 62/63/70/72/78/81/86/87/88 and SM 53 through 120a, with both `nvptx` and `nvptx64`; `ERROR_CHECK` runs verify diagnostic gating on unsupported architectures.
- Important symbols: sections are organized by behavior: special-register readers (`read_tid`, `read_ids`, etc.), math/synchronization helpers, `nvvm_atom` for generic and scoped atomics, `nvvm_ldg`/`nvvm_ldu` for invariant and uniform loads, warp shuffle/vote, `nvvm_nanosleep`, `nvvm_mbarrier`, `nvvm_async_copy`, and many PTX-versioned conversion helpers for `bf16`, `f16`, `tf32`, and newer low-precision formats.
- Dependencies/integration: this file sits at the Clang builtin-to-NVVM boundary. It depends on correct builtin definitions, address-space typing, pointer-width differences (`LP32`/`LP64`), and target-feature diagnostics.
- Risks/study notes: it doubles as availability documentation. The most failure-prone areas are scoped atomics, address-space-specific async/mbarrier builtins, and the newer format-conversion families whose names encode rounding, relu, satfinite, and architecture feature subsets.

## `sources/llvm-project/clang/test/CodeGen/builtins-overflow.c`
- Purpose: validates lowering of generic and typed overflow-checking builtins for add/sub/mul, including mixed signedness and `_BitInt` cases.
- Important setup: run on i686, x86_64, and mingw x86_64 with `LONG_TYPE`/`LONG_MAX` check substitutions to account for ABI differences.
- Important symbols: many `test_*overflow*` functions check `__builtin_*_overflow` and typed variants (`uadd`, `sadd`, etc.). The checks cover direct lowering to `llvm.{s,u}{add,sub,mul}.with.overflow.*`, truncation/extension when the destination type differs, and extra overflow tests for mixed-sign or narrowed results.
- Dependencies/integration: depends on LLVM overflow intrinsics plus Clang’s higher-level overflow semantics when operand/result widths or signedness do not match exactly.
- Risks/study notes: the mixed-sign multiplication cases are the most instructive and subtle; Clang sometimes rewrites through unsigned multiply on absolute values and synthesizes extra range/underflow checks. `_BitInt(31/127/128)` coverage shows that arbitrary-width integers should map directly to matching-width overflow intrinsics.

## `sources/llvm-project/clang/test/CodeGen/builtins-reduction-math.c`
- Purpose: tests vector reduction builtins over fixed-width vectors, address-space-qualified vectors, half vectors, and scalable SVE vectors.
- Important setup: one generic x86_64 run and one AArch64 SVE run with `-target-feature +sve`; `vf1_as_one` is a global in address space 1.
- Important symbols: functions cover `__builtin_reduce_{max,min,add,mul,xor,or,and}`, floating-point `maximum/minimum`, and associative vs in-order floating reductions via `__builtin_reduce_assoc_fadd` and `__builtin_reduce_in_order_fadd`. The SVE block repeats the core integer/fp reductions on `sv*` types.
- Dependencies/integration: checks lowering to `llvm.vector.reduce.*` intrinsics, including signed/unsigned/max/min distinctions, floating `fmax/fmin` versus `fmaximum/fminimum`, and scalable `nxv` forms for SVE.
- Risks/study notes: floating reductions deliberately distinguish reassociative from ordered semantics via the `reassoc` flag and start value handling. The address-space load cases show that vector reductions should preserve source address space before reducing.

## `sources/llvm-project/clang/test/CodeGen/builtins-riscv.c`
- Purpose: minimal target-specific EH builtin mapping test for RISC-V.
- Important setup: run on both `riscv32` and `riscv64`, then piped through `opt -passes=mem2reg` for stable IR.
- Important symbols: `test_eh_return_data_regno()` checks that `__builtin_eh_return_data_regno(0/1)` becomes volatile stores of register numbers `10` and `11`.
- Dependencies/integration: verifies Clang’s target hook for EH return data registers on RISC-V, independent of ISA width.
- Risks/study notes: tiny file, but useful as a canonical ABI mapping check. The volatile store prevents the constants from disappearing after optimization.

## `sources/llvm-project/clang/test/CodeGen/builtins-sparc.c`
- Purpose: SPARC/SPARC64 target builtin test covering EH register numbers and return-address extraction adjustment.
- Important setup: requires `sparc-registered-target`; separate runs for `sparc` and `sparc64`, with `CHECK-V9` for 64-bit expectations.
- Important symbols: `test_eh_return_data_regno()` checks registers `24` and `25`; `test_extract_return_address()` and `test_extract_struct_return_address()` verify `__builtin_extract_return_addr(__builtin_return_address(0))` adds the proper SPARC-specific byte offset.
- Dependencies/integration: exercises target ABI hooks for EH data registers and return-address normalization, including a struct-return path.
- Risks/study notes: the offset differs by case: plain return-address extraction is checked at `+8`, while the struct-return case distinguishes 32-bit (`+12`) from V9 (`+8`). That asymmetry is the key target-specific detail here.
