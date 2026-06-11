## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_2x8x2.c`
Purpose: CodeGen coverage for non-overloaded SiFive `__riscv_sf_vqmaccus_2x8x2_i32m*_tu` wrappers on RV64 with `+v` and `+xsfvqmaccdod`. The key symbols are the four typed entrypoints and the expected `@llvm.riscv.sf.vqmaccus.2x8x2.*` intrinsics; the final `i64 2` in checks is the policy/immediacy being preserved. Dependency is entirely `sifive_vector.h` plus Clang/LLVM lowering; integration-wise this validates that unsigned `vs1`, signed `vs2`, LMUL scaling, and `_tu` policy survive into IR. Risk/study note: this only checks direct lowering shape, not semantic correctness of the arithmetic or masked variants.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_4x8x4.c`
Purpose: Same pattern as above, but for `4x8x4` forms gated by `+xsfvqmaccqoq`. Important symbols are `__riscv_sf_vqmaccus_4x8x4_i32m*_tu` and `@llvm.riscv.sf.vqmaccus.4x8x4.*`, with the type ladder proving the expected `vs2` LMUL contraction/expansion across `mf2`..`m4`. Integration role is to pin the non-overloaded API spelling to exact intrinsic names and vector shapes. Risk/study note: the test is structurally repetitive, so regressions in unsupported type combinations outside these four cases would not be caught here.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: Exhaustive overloaded API coverage for signed floating-to-integer narrowing clip `__riscv_sf_vfnrclip_x_f_qf_*` defaults. Important configuration is `+xsfvfnrclipxfqf`; important symbols are the `tu`, `tum`, `tumu`, and `mu` families and the checked intrinsics `llvm.riscv.sf.vfnrclip.x.f.qf` / `.mask`. Integration role: prove overload resolution from destination type and mask type, and verify policy encoding through the trailing immediates (`7` default rounding mode, then `2/0/1` for mask/tail policy). Risk/study note: this depends on header overload declarations being correct; the file does not test bad overload resolution or source-language diagnostics.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: Variant of the previous test that supplies an explicit rounding-mode argument `2` to the overloaded API. Important symbols are identical wrapper families, but the check changes from default `i64 7` to explicit `i64 2`, isolating RM forwarding. Integration role is narrow but important: it distinguishes the overload set with explicit RM from the default-RM overloads. Risk/study note: policy bits are still only checked in IR call operands, so backend instruction selection differences are out of scope.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: Unsigned destination coverage for overloaded `__riscv_sf_vfnrclip_xu_f_qf_*` with default RM. Key symbols are the `u8mf8`..`u8m2` entrypoints and `llvm.riscv.sf.vfnrclip.xu.f.qf` / `.mask` intrinsics; the destination type flip is the main distinction from the signed file. Integration role is to confirm that unsigned output types route to the `xu` intrinsic family while keeping the same mask-policy conventions. Risk/study note: signed/unsigned mix-ups in header prototypes would be caught here only for these destination widths.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: Explicit-RM version of the unsigned narrowing-clip tests. Important checks pin RM operand `2` for both masked and unmasked overloads while preserving the same policy immediates. Integration role is to ensure the overloaded unsigned API with explicit RM lowers to `llvm.riscv.sf.vfnrclip.xu.f.qf*` rather than the default-RM forms. Risk/study note: like the signed RM file, it is a pure lowering contract test, not an execution test.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vfwmacc_4x4x4.c`
Purpose: Tests overloaded widening fused multiply-accumulate for BF16 inputs under `+zvfbfmin` and `+xsfvfwmaccqqq`. Important symbols are `__riscv_sf_vfwmacc_4x4x4_tu` and the `llvm.riscv.sf.vfwmacc.4x4x4.*` intrinsics returning widened `f32` vectors from BF16 sources. Integration role: verify both SiFive extension gating and cross-type widening behavior through overload resolution. Risk/study note: only `_tu` is covered, and only BF16-to-F32 widening paths visible here.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_2x8x2.c`
Purpose: Overloaded signed-signed vector quad multiply-accumulate coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmacc_2x8x2_tu` and `llvm.riscv.sf.vqmacc.2x8x2.*`; type progression across `m1`..`m8` checks LMUL-sensitive overload selection. Integration role is to bind the overloaded C API to the right intrinsic family for signed operands. Risk/study note: this does not compare behavior against the `u`, `su`, or `us` families, only the selected lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmacc_4x8x4.c`
Purpose: Same as above for `4x8x4` and `+xsfvqmaccqoq`. Important symbols are the overloaded wrappers and `llvm.riscv.sf.vqmacc.4x8x4.*` calls with progressively larger destination vectors. Integration role is to cover the alternate operand packing ratio and ensure correct intrinsic suffixing. Risk/study note: there is no masked or explicit-policy matrix here, only `_tu`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: Tests signed-then-unsigned operand ordering for `__riscv_sf_vqmaccsu_2x8x2_tu`. Important symbols are the `su` API family and `llvm.riscv.sf.vqmaccsu.2x8x2.*` intrinsics, especially the swapped signedness of `vs1`/`vs2` compared with neighboring tests. Integration role is to ensure overload resolution and intrinsic naming preserve operand signedness order, not just element widths. Risk/study note: because IR types are all `i8`, only the chosen intrinsic name proves the signedness contract.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: `4x8x4` counterpart for the `su` family. Important symbols are `__riscv_sf_vqmaccsu_4x8x4_tu` and `llvm.riscv.sf.vqmaccsu.4x8x4.*`; the `vs2` LMUL ladder matches the alternate packing scheme. Integration role is identical to the previous file but across the `qoq` extension path. Risk/study note: failure modes are mostly header/backend naming mismatches rather than IR type mismatches.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_2x8x2.c`
Purpose: Unsigned-unsigned `vqmaccu` coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmaccu_2x8x2_tu` and `llvm.riscv.sf.vqmaccu.2x8x2.*`; all inputs are unsigned while the accumulator/result stays signed `i32`. Integration role is to validate the `u` family in the overloaded header matrix. Risk/study note: arithmetic saturation/overflow semantics are not observable here.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccu_4x8x4.c`
Purpose: `4x8x4` version of overloaded `vqmaccu`. Important symbols mirror the prior file but target `llvm.riscv.sf.vqmaccu.4x8x4.*` under `+xsfvqmaccqoq`. Integration role is to ensure the `u` family is implemented consistently across both shape variants. Risk/study note: only RV64 IR is checked; no RV32 coverage is present.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_2x8x2.c`
Purpose: Overloaded unsigned-then-signed `vqmaccus` coverage for `2x8x2`. Important symbols are `__riscv_sf_vqmaccus_2x8x2_tu` and `llvm.riscv.sf.vqmaccus.2x8x2.*`, with operand signedness opposite the `su` file. Integration role is to ensure the overloaded API routes to the correct mixed-signedness intrinsic family. Risk/study note: since all IR vectors are integer vectors, intrinsic name checking is the core proof.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/overloaded/sf_vqmaccus_4x8x4.c`
Purpose: `4x8x4` overloaded mixed-signedness `us` coverage. Important symbols are the four wrappers and `llvm.riscv.sf.vqmaccus.4x8x4.*` calls. Integration role is to complete the matrix of signedness variants for the `qoq` shape. Risk/study note: the test is intentionally narrow and repetitive; bugs in unsupported LMULs or mask forms would need separate coverage.

## `sources/llvm-project/clang/test/CodeGen/RISCV/tls-dialect.c`
Purpose: Verifies RISC-V TLS dialect codegen selection between TLSDESC and traditional TLS GD relocations. Important configuration is `-enable-tlsdesc` versus default PIC compilation; the symbol under test is `__thread int x` read by `use()`. Integration role is backend/MC-facing: it proves `%tlsdesc_hi` appears only with descriptor mode and `%tls_gd_pcrel_hi` otherwise. Risk/study note: this is assembly-pattern coverage only and does not test linker/runtime TLS behavior.

## `sources/llvm-project/clang/test/CodeGen/RISCV/vector-bits-vscale-range.c`
Purpose: Checks how Clang annotates functions with `vscale_range` from RISC-V vector feature sets and explicit `-mvscale-min/-mvscale-max`. Important configuration is the matrix of `+v`, `+zve64x`, `+zvl512b`, and bounded/unbounded `mvscale`; the only symbol is `func()`. Integration role is front-end attribute emission rather than intrinsic lowering, especially ABI-visible function attributes consumed by later LLVM passes. Risk/study note: the file proves attribute presence/absence, not whether later optimization stages honor those bounds.

## `sources/llvm-project/clang/test/CodeGen/Sparc/inline-asm-gcc-regs.c`
Purpose: Minimal SPARC inline-asm clobber lowering test. Important symbols are `icc()` and `fcc()`, and the checks verify that GCC-style `"icc"` and `"fcc0"..."fcc3"` clobbers map to LLVM asm clobber lists. Integration role is parser-to-IR plumbing for target-specific register names. Risk/study note: only clobber strings are tested; operand constraints and codegen side effects are not.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparc-arguments.c`
Purpose: Confirms byval alignment propagation in SPARC calls when C-level alignment exceeds what LLVM IR type layout alone would imply. Important symbols are `struct s1` with `aligned(8)`, global `x1`, and call/declaration of `f1_helper`. Integration role is ABI correctness at the Clang-to-LLVM boundary, especially for byval arguments. Risk/study note: this is a narrow alignment regression test and does not cover multiple arguments or return paths.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparc-vaarg.c`
Purpose: Verifies SPARC `va_arg` lowering for scalars, structs, and enums. Important symbols are `get_int`, `get_struct`, `get_enum`, plus globals `dest` and `enum_dest`; the checks distinguish direct integer extraction from pointer-based struct retrieval followed by memcpy. Integration role is ABI-sensitive varargs lowering. Risk/study note: only a few representative types are covered, so corner cases like larger aggregates or floating-point varargs are outside this file.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv8-abi.c`
Purpose: ABI conformance test for SPARC V8 handling of complex types and long double. Important symbols are `p/q/r/s/t`, whose signatures check byval passing, `sret` lowering, and `inreg` use for `_Complex long double`. Integration role is to lock down frontend ABI decisions visible in LLVM IR function signatures. Risk/study note: bodies are trivial, so only calling convention shape is exercised.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv8-inline-asm.c`
Purpose: Exercises SPARC V8 inline asm register constraints and register-variable name remapping. Important symbols are `fabsf` plus `test_gcc_registers`, showing `"=e"`/`"f"` constraints and mapping aliases like `o6`/`sp` to canonical `r14`, plus floating register aliases. Integration role is target-specific constraint lowering and register-name normalization. Risk/study note: this does not validate machine-code correctness, only IR asm strings and constraints.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-abi.c`
Purpose: Broad SPARC V9 ABI regression suite covering integer extension, empty structs, aligned aggregates, varargs, and return conventions. Important symbols include `f_empty*`, `f_small`, `f_medium*`, `f_large*`, `f_tiny`, `call_tiny`, and `f_variable`; the checks focus on coercions, `sret`, `inreg`, padding placement, and `va_arg` pointer advancement/alignment. Integration role is foundational ABI coverage across many frontend lowering paths. Risk/study note: because it encodes many ABI rules in one file, it is valuable for study but harder to localize when a single check fails.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-class-return.cpp`
Purpose: C++ ABI test for class/empty-base returns on SPARC V9. Important symbols are `Empty`, `Long`, and `foo1/foo2/foo3`; the checks show empty-class coercion to `i64`, whole-class return as `%class.Long`, and member extraction for scalar return. Integration role is Itanium C++ ABI lowering on top of SPARC V9 aggregate rules. Risk/study note: inheritance is minimal here, so more complex class layouts are not represented.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-dwarf.c`
Purpose: Verifies target builtins for DWARF register metadata on SPARC V9. Important symbols are `dwarf_reg_size_table` and `test()`, with checks expecting a fully materialized register-size table and stack-pointer column return `14`. Integration role is builtin expansion for debugger/unwinder support. Risk/study note: this is data-initialization oriented and sensitive to register numbering conventions.

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv9-inline-asm.c`
Purpose: SPARC V9 counterpart to the V8 register remapping test, with different FP register usage (`f40`). Important symbols are `test_gcc_registers` and the checked asm constraints `{r14}`, `{r30}`, `{f20}`, `{f40}`. Integration role is target-specific canonicalization for 64-bit SPARC register names. Risk/study note: like the V8 file, it validates IR-side naming, not actual instruction semantics.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/Float16.c`
Purpose: Checks how `_Float16` expressions on SystemZ are promoted/truncated under `-ffloat16-excess-precision={standard,none,fast}`. Important symbol is `f`, and the key behavior is whether operations occur in `half` or are promoted to `float` with truncation at return. Integration role is frontend semantic/codegen policy rather than target instruction selection. Risk/study note: the file isolates one expression form (`a*b + c*d`), so it is a useful pattern but not a complete precision-policy test matrix.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz-02.c`
Purpose: Tests ABI-dependent vector alignment/layout differences on SystemZ with and without the vector feature. Important symbols are `vec_sint`, globals `GlobVsi`/`GlobS`, and `fun()`, with checks for both IR layout and emitted assembly alignment/load-store strategy. Integration role is to prove that enabling vectors changes struct padding, global alignment, and codegen path. Risk/study note: this is a strong ABI/layout regression guard because both IR and asm expectations are pinned.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz.c`
Purpose: Verifies default and explicit global alignment rules for SystemZ, including incomplete types and `__int128`. Important symbols are globals `c`, `s`, `ec`, `es`, `VarNoAl`, `VarExplAl*`, `Obj_I128`, `GlobI128`, and the packed/aligned `struct arg` used in `test()`. Integration role is ABI-driven global/object layout and coerced-argument load alignment. Risk/study note: the file checks frontend-emitted alignments only; downstream linker/assembler behavior is not covered.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_fp_load_store.c`
Purpose: Ensures atomic floating-point loads/stores remain typed as FP atomics in IR instead of being cast through integers. Important symbols are `_Atomic` globals/pointers over `float`, `double`, and `long double`, with parallel volatile and non-volatile variants across `fun0`..`fun11_vol`. Integration role is correctness of C11 atomic lowering for FP types, which is ABI- and optimization-visible. Risk/study note: the checks are shape-based and do not test lock-free lowering or runtime atomic guarantees.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/atomic_is_lock_free.c`
Purpose: Tests folding and builtin lowering for `__atomic_is_lock_free`, `__atomic_always_lock_free`, and C11 lock-free queries on SystemZ. Important symbols are aligned and unaligned 128-bit globals, `AtomicStruct`, and `Atomic_fp128`; key checks distinguish compile-time `true/false` from library calls. Integration role is front-end knowledge of target lock-free capabilities plus correct alignment-sensitive decisions. Risk/study note: this is highly ABI/target-feature specific and valuable when atomic lowering changes.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtin-setjmp-logjmp.c`
Purpose: Simple builtin expansion test for `__builtin_setjmp` and `__builtin_longjmp` on SystemZ. Important symbols are `buf`, `foo`, and `foo1`; checks require `llvm.eh.sjlj.setjmp` and `llvm.eh.sjlj.longjmp` intrinsics plus `unreachable` after longjmp. Integration role is exception/runtime support lowering. Risk/study note: only builtin expansion is covered, not interaction with real control flow.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-bitop.c`
Purpose: Verifies new z17 bit-operation builtins lower to the right LLVM intrinsics. Important symbols are `test_bdepg`, `test_bextg`, and the expected `llvm.s390.bdepg` / `llvm.s390.bextg` calls, tested in both C and C++. Integration role is builtin declaration/semantic wiring for target CPU gated features. Risk/study note: argument legality and fallback behavior are not tested here.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error.c`
Purpose: Diagnostic test for invalid `__builtin_tabort` immediate values. Important configuration is `-fsyntax-only -verify` on zEC12; the only symbol is `test1`. Integration role is semantic checking of immediate-range constraints before codegen. Risk/study note: since there is no IR output, this file only guards parser/sema diagnostics.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-error2.c`
Purpose: Feature-gating diagnostic test for SystemZ builtins requiring transactional execution or vector support. Important symbol is `f0`, whose body intentionally triggers errors for `__builtin_tbegin` and `__builtin_s390_vaq`. Integration role is enforcement of target-feature requirements in sema/codegen entrypoints. Risk/study note: useful for understanding which builtins are not universally available even on the same triple.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-i128.c`
Purpose: Tests z/Vector `<-> i128` lowering through `vecintrin.h` APIs under `-fzvector`. Important symbols are the volatile vector globals and `test()`, which exercises wide add/sub/carry, sum, GF multiply, multiply-sum, and bit-permute operations; many checks hinge on bitcasting `<16 x i8>` to `i128` and calling `llvm.s390.*q/*g` intrinsics. Integration role is C vector builtins routing to either generic integer ops or SystemZ-specific intrinsics with correct TBAA on volatile accesses. Risk/study note: this is dense but valuable for studying how zvector APIs bridge between vector types and scalar `i128`.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-constrained.c`
Purpose: Strict-FP variant for selected SystemZ vector FP builtins on z13. Important symbols are `test_float`, the builtin family around comparisons, tests, sqrt, FMA, fabs/nabs, and rounding, and the expected `llvm.experimental.constrained.*` intrinsics. Integration role is to prove strict exception behavior suppresses unconstrained math lowering while still using target-specific compare/test intrinsics where appropriate. Risk/study note: constrained lowering is subtle; this file is a good reference for which builtins stay target-specific versus becoming generic constrained ops.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-error.c`
Purpose: Large sema-only negative test for SystemZ vector builtins with immediate operands. Important symbols are the grouped `test_core`, `test_integer`, `test_string`, and `test_float` functions, each asserting out-of-range or non-constant immediate diagnostics. Integration role is protecting builtin argument validation across many APIs. Risk/study note: it has no codegen value directly, but it documents valid immediate domains for study.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector.c`
Purpose: Main positive codegen matrix for z13 vector builtins. Important symbols are the many volatile vector globals and grouped test functions; checks cover data movement, packing/unpacking, arithmetic, comparisons, string/search operations, 128-bit integer helpers, and FP operations, mapping each builtin to a specific `llvm.s390.*` or generic LLVM vector intrinsic. Integration role is broad builtin-to-IR contract coverage for SystemZ vector support. Risk/study note: because it is encyclopedic, it is best studied by builtin family rather than linearly.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-constrained.c`
Purpose: Strict-FP coverage for z14-added vector FP builtins such as min/max, negative FMA forms, sqrt, fabs variants, and float rounding controls. Important symbols are `vd/vf` globals and `test_float`, with expected lowering to constrained minnum/maxnum, constrained FMA/sqrt, and constrained rounding intrinsics. Integration role is the constrained counterpart to the unconstrained z14 builtin coverage. Risk/study note: some immediates still select target intrinsics (`vfidb`/`vfisb` special case), which is easy to miss.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2-error.c`
Purpose: Negative diagnostic coverage for z14 vector2 builtins with immediate ranges, including `vmslg`, max/min controls, and FP test/round controls. Important symbols are `test_integer` and `test_float`; each verifies constant-range enforcement. Integration role is sema validation for the newer builtin set. Risk/study note: this pairs naturally with the positive z14 files when studying legal operand domains.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector2.c`
Purpose: Positive z14 vector2 codegen suite. Important symbols are grouped test functions covering `vbperm`, `vlrl/vstrl`, `vmslg`, double/float max-min, extra compare/test builtins, sqrt/FMA, fabs/nabs, and FP rounding controls, with checks against either generic LLVM FP intrinsics or `llvm.s390.*` intrinsics depending on the immediate. Integration role is feature-increment coverage beyond the base z13 vector set. Risk/study note: studying the `imm=4` versus other immediates is important because it changes lowering from target-specific to generic minnum/maxnum operations.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3-error.c`
Purpose: Negative test for z15 vector3 immediate ranges on `vsld` and `vsrd`. Important symbol is `test_integer`, and the immediate domain is visibly `0..7`. Integration role is narrow semantic validation for new z15 builtins. Risk/study note: small file, but it documents the byte-shift range contract cleanly.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector3.c`
Purpose: Positive z15 vector3 codegen coverage. Important symbols are `test_integer` for `vsld/vsrd` and `test_string` for the new `vstrs*` string-search builtins returning `{vector, cc}` bundles. Integration role is extending the builtin matrix to z15 features. Risk/study note: result structs containing both vector and condition code are a recurring SystemZ pattern worth recognizing.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4-error.c`
Purpose: Negative sema coverage for z16 NNP-assist/vector4 builtins. Important symbols are `test_nnp_assist` and the immediate-controlled builtins `vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`. Integration role is to enforce their constant-range requirements before IR generation. Risk/study note: it documents that these controls share a `0..15` style immediate space.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector4.c`
Purpose: Positive z16 builtin coverage for NNP-assist/vector4 operations. Important symbols are the same builtin families as the error file, with checks mapping them to `llvm.s390.vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, and `vcnf`. Integration role is to prove frontend exposure of these z16 features and their LLVM intrinsic linkage. Risk/study note: the printed checks for `vcfn`/`vcnf` are sparse and mainly validate call presence, not deeper semantics.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5-error.c`
Purpose: Negative sema test for z17 `veval` immediate range checking. Important symbol is `test_integer`, which verifies both out-of-range and non-constant errors. Integration role is minimal but keeps the newest builtin family honest. Risk/study note: this file exists because `veval` takes a wider `0..255` immediate than some earlier families.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector5.c`
Purpose: Positive z17 builtin coverage for new gather/expand and 128-bit vector arithmetic helpers. Important symbols are `test_core` and `test_integer`, with checks for `vgem*`, `vuphg/vuplg`, 128-bit averages, `veval`, high/low multiply-accumulate variants, and 128-bit compare builtins returning `{i128, cc}`. Integration role is extending the vector builtin surface into 128-bit lane and z17-specific operations. Risk/study note: many APIs cross between vector lane types and scalar `i128`, so representation changes are a common regression area.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector-constrained.c`
Purpose: Strict-FP codegen and asm coverage for high-level `vecintrin.h` zvector APIs on z13. Important symbols are grouped `test_core`, `test_compare`, and `test_float`; checks mix generic vector IR ops, constrained FP intrinsics, target-specific compare/test intrinsics, and assembly mnemonics. Integration role is important because it validates the public zvector interface rather than raw `__builtin_s390_*` entrypoints. Risk/study note: many operations are emulated rather than direct single instructions, so this file is especially useful for understanding API-to-IR expansion patterns under strict FP.
