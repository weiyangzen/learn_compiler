# Chunk Research: chunk_466d4e212882_0002

Source: `sources/valgrind/VEX/priv/guest_arm_toIR.c` lines 7298-14599.

This chunk covers the tail of the ARMv7-and-below NEON data-processing decoder, NEON structure load/store helpers and dispatch, the complete ARM/Thumb v6 media decoder, the beginning and most of the ARMv8 decoder, the shared ARM/Thumb LDM/STM IR helper, and the first VFP CP10/CP11 decoder cases. The line range starts inside an already-open NEON two-register miscellaneous switch and ends inside `decode_CP10_CP11_instruction`, immediately after the first `fmrx/fmxr` test falls through.

## APIs and Entry Points

- `ppNeonImm`, `ppNeonImmType`, and `DIPimm` format NEON modified immediates for debug output. They are trace-only helpers that use `vex_printf` behind `vex_traceflags & VEX_TRACE_FE`.
- `dis_neon_data_1reg_and_imm(UInt theInstr, IRTemp condT)` decodes Advanced SIMD one-register-and-immediate forms: `VMOV`, `VMVN`, `VORR`, and `VBIC` immediate.
- `dis_neon_data_processing(UInt theInstr, IRTemp condT)` is the local NEON data-processing router. It delegates to `dis_neon_data_3same`, `dis_neon_data_1reg_and_imm`, `dis_neon_data_2reg_and_shift`, `dis_neon_data_3diff`, `dis_neon_data_2reg_and_scalar`, `dis_neon_vext`, `dis_neon_data_2reg_misc`, `dis_neon_vtb`, and `dis_neon_vdup`.
- `mk_neon_elem_load_to_one_lane` and `mk_neon_elem_store_from_one_lane` generate lane load/store IR for VLDn/VSTn single-lane forms after callers have already handled conditionalization.
- `math_DEINTERLEAVE_2`, `math_INTERLEAVE_2`, `math_PERM_8x8x3`, `math_DEINTERLEAVE_3`, `math_INTERLEAVE_3`, `math_DEINTERLEAVE_4`, and `math_INTERLEAVE_4` are IR construction helpers for VLD2/VST2, VLD3/VST3, and VLD4/VST4 structure layout conversions. They produce or consume 64-bit D-register fragments using VEX lane permutation/interleave operations.
- `dis_neon_load_or_store(UInt theInstr, Bool isT, IRTemp condT)` decodes NEON structure load/store instructions for both ARM and Thumb encodings after top-level reformatting.
- `decode_NEON_instruction_ARMv7_and_below(DisResult* dres, UInt insn32, IRTemp condT, Bool isT)` is the NEON top-level dispatcher for ARMv7 and below. It distinguishes data-processing versus load/store encodings and rewrites Thumb bit layouts to ARM-shaped encodings before delegating.
- `decode_V6MEDIA_instruction(DisResult* dres, UInt insnv6m, IRTemp condT, ARMCondcode conq, Bool isT)` is a large linear recognizer for ARMv6 media/DSP instructions in both ARM and Thumb encodings.
- `breakupV128to32s(IRTemp t128, IRTemp* t3, IRTemp* t2, IRTemp* t1, IRTemp* t0)` splits a V128 temporary into four I32 temporaries for dirty helper call ABI use.
- `decode_V8_instruction(DisResult* dres, UInt insnv8, IRTemp condT, Bool isT, IRTemp old_itstate, IRTemp new_itstate)` decodes selected ARMv8 instructions: crypto/SHA/PMULL-style NEON, acquire/release and exclusive memory operations, VSEL, VRINT, VCVT, and numeric min/max variants.
- `mk_ldm_stm(Bool arm, UInt rN, UInt bINC, UInt bBEFORE, UInt bW, UInt bL, UInt regList)` emits IR for ARM and Thumb32 integer LDM/STM forms once validation and conditional side exits have already been done by the caller.
- `decode_CP10_CP11_instruction(DisResult* dres, UInt insn28, IRTemp condT, ARMCondcode conq, Bool isT)` begins in this chunk and decodes VFP coprocessor instructions. Visible cases include `FLDMX/FSTMX`, `FLDMD/FSTMD`, and the first part of `FMRX/FMXR`.

## NEON Data Processing

The chunk begins mid-case in `dis_neon_data_2reg_misc`, completing `VTRN` for non-Q 32-bit lanes and then covering `VUZP`, `VZIP`, `VMOVN`, `VQMOVN/VQMOVUN`, `VSHLL`, half/single `VCVT`, reciprocal estimate instructions, reciprocal square-root estimate instructions, and FP/integer `VCVT`.

The control pattern is table-driven by bit fields already extracted before this chunk: `B`, `size`, `Q`, `F`, `dreg`, and `mreg`. Most valid decodes choose a VEX `IROp`, allocate one or more `IRTemp`s, build the value with `assign`, then commit with `putQReg` or `putDRegI64` under `condT`. Unsupported encodings return `False`; impossible internal states call `vassert(0)`.

The narrowing cases update architectural Q state. `VQMOVN/VQMOVUN` computes both saturating and plain narrowing results, compares them through `setFlag_QC`, writes the saturated D result, and prints the selected mnemonic. `VSHLL` rejects Q-form and odd destination D-register encodings, widens a D register to Q and shifts by the element width. The half/single `VCVT` block currently contains an unconditional `vassert(0); // ATC`, so it is intentionally unreachable despite having implementation below it.

`dis_neon_data_1reg_and_imm` expands ARM modified immediates according to `cmode` and `op_bit`, supports scalar replication and FP immediate encoding, then emits 64-bit or 128-bit immediate expressions. It handles move/not immediate directly; ORR/BIC first reads the old destination into a temporary and combines it with the immediate. Its immediate expansion and debug formatting use parallel but separate logic, which is a maintenance risk if one changes without the other.

`dis_neon_data_processing` is a pure router. It performs no IR generation itself except by delegated functions. Its main state is the bit-classification of `A`, `B`, `C`, and `U`, and the routing order matters because overlapping NEON encoding classes are resolved by the first satisfied predicate.

## NEON Loads and Stores

The NEON memory section is explicitly designed to sidestep conditional memory exceptions. In Thumb mode, `condT` must be valid; in ARM mode it must be invalid because ARM NEON instructions are unconditional. For Thumb NEON memory operations, `dis_neon_load_or_store` calls `mk_skip_over_T32_if_cond_is_false(condT)` before generating ordinary unguarded memory IR.

The element lane helpers use `loadLE`/`storeLE` and VEX `SetElem*`/`GetElem*` operations for 8-, 16-, and 32-bit lanes. They iterate from the base D register through `N` additional structure elements using `inc`, and compute byte offsets from the lane size. These helpers assume the caller has already validated lane index, register span, and conditionalization.

The deinterleave/interleave helpers implement memory layout conversion for structure loads/stores:

- VLD2/VST2 use direct VEX interleave/cat primitives for 8-, 16-, and 32-bit lanes.
- VLD3/VST3 use direct expressions for 16/32-bit lanes and `math_PERM_8x8x3` descriptor tables for byte lanes.
- VLD4/VST4 decompose the transformation into staged interleaves at progressively larger lane widths.

All of these helpers assume little-endian guest memory layout. They encode that assumption in comments and in the choice/order of VEX lane operations. The generated IR is tightly dependent on VEX vector lane ordering.

`dis_neon_load_or_store` recognizes three classes: lane load/store, duplicate-to-all-lanes load, and multiple-structure load/store. It computes `N`, `size`, `inc`, `regs`, and register span constraints from `fB`, `bA`, and instruction bits. For multiple-structure forms, it loads/stores raw D registers for VLD1/VST1 and uses the math helpers for VLD2/VST2, VLD3/VST3, and VLD4/VST4. Writeback uses either fixed transfer size when `rM == 13` or `initialRm` otherwise, and writes via `putIRegT` or `putIRegA` depending on mode.

`decode_NEON_instruction_ARMv7_and_below` makes the ARM/Thumb split explicit. ARM data processing and memory patterns are passed through directly. Thumb data processing and memory patterns are reformatted into the ARM bit layout before delegation. It does not use `dres` in the visible code, but keeps it in the signature for top-level decode uniformity and potential callees.

## V6 Media Decoder

`decode_V6MEDIA_instruction` is a long sequence of independent decode blocks. Each block extracts candidate registers and subfields into sentinel values, sets `gate` only when the ARM or Thumb bit pattern and register constraints are valid, generates IR when `gate` is true, prints the mnemonic, returns `True`, and otherwise falls through to the next block. At the end it returns `False` if nothing matched.

Visible instruction families include:

- Halfword multiply and multiply-accumulate forms: `SMULBB/BT/TB/TT`, `SMULWB/WT`, `SMLABB/BT/TB/TT`, `SMLALBB/BT/TB/TT`, `SMLAWB/WT`, `SMUAD/SMUADX`, `SMSAD/SMSADX`, `SMLAD/SMLADX`, `SMLSD/SMLSDX`, `SMLALD/SMLALDX`, `SMLSLD/SMLSLDX`, and `SMMLS/SMMLSR`.
- Packing, extension, selection, and sum-of-absolute-difference forms: `PKHBT/PKHTB`, `UXTAB16`, `SXTAB16`, `SEL`, `USAD8`, and `USADA8`.
- Saturating scalar and halfword forms: `USAT`, `SSAT`, `USAT16`, `SSAT16`, `QADD`, `QDADD`, `QSUB`, `QDSUB`, and many signed/unsigned parallel saturating variants.
- Parallel add/subtract families on 8- and 16-bit lanes: `UADD`, `SADD`, `USUB`, `SSUB`, `QADD`, `QSUB`, `UQADD`, `UQSUB`, `UHADD`, `SHADD`, `UHSUB`, `SHSUB`, and cross-lane `SASX`, `UASX`, `SSAX`, `USAX`, plus halving and saturating variants.

State writes are mostly integer register writes via `putIRegT`/`putIRegA`. Q flag updates use `or_into_QFLAG32` with helper expressions such as `signed_overflow_after_Add32`, `signed_overflow_after_Sub32`, `armSignedSatQ`, and `armUnsignedSatQ`. GE flags are set through `set_GE_32_10_from_bits_31_15`, `set_GE_3_2_1_0_from_bits_31_23_15_7`, `put_GEFLAG32`, and read by `SEL` through `get_GEFLAG32`.

The function depends heavily on correct ARM-vs-Thumb register exclusion. Thumb uses `isBadRegT` to reject r13/r15 in many blocks. ARM generally rejects r15 but often allows r13. Some multi-register instructions also reject aliasing, such as distinct high/low accumulator registers. Debug output uses `nCC(conq)` for ARM condition suffixes and suppresses Thumb conditions by requiring `conq == ARMCondAL`.

## ARMv8 Decoder

`breakupV128to32s` supports the dirty helper ABI by extracting V128 into high/low 64-bit halves and then four I32 words. It asserts that all output pointer slots begin as `IRTemp_INVALID`.

`decode_V8_instruction` asserts mode-specific ITSTATE arguments. For ARM, it derives `conq` from instruction bits and asserts that NV/AL encodings are unconditional while other condition codes must have a valid `condT`. For Thumb, it expects valid old/new ITSTATE temps and uses `gen_SIGILL_T_if_in_ITBlock` for instructions documented as illegal in IT blocks.

The crypto/SHA/PMULL blocks decode AES (`AESE`, `AESD`, `AESMC`, `AESIMC`), SHA three-register forms, SHA two-register forms, `SHA1H`, and `VMULL.P64`. These are implemented with `unsafeIRDirty_1_N` calls to `armg_dirtyhelper_*` helpers after breaking vector operands into 32-bit arguments. Results are V128 and written back with `putQReg`. These paths intentionally create unconditional IR after SIGILL/IT handling because the instructions are unconditional in their accepted encodings.

The memory model blocks decode acquire/release loads/stores (`LDA`, `LDAB`, `LDAH`, `STL`, `STLB`, `STLH`) and exclusive acquire/release forms (`LDAEX*`, `STLEX*`). The non-exclusive acquire/release forms use `loadGuardedLE`/`storeGuardedLE` with unconditional fences. Comments state that unconditional fences may be over-conservative for conditional ARM cases but preserve correctness. The exclusive forms side-exit around failed conditions, then use `IRStmt_LLSC` for load-linked/store-conditional transactions, with `IRStmt_MBE(Imbe_Fence)` before or after as appropriate. Several comments mark little-endian assumptions.

The floating-point/vector ARMv8 blocks cover `VSEL`, multiple `VRINT` families, `VCVT{A,N,P,M}`, `VMAXNM/VMINNM`, and vector F32 forms for D/Q registers. Some forms can be conditional and use `putDReg`/`putFReg` with `condT`; other NV-space/Thumb-not-in-IT forms generate unconditional low-level register writes after IT checks. Rounding mode handling notes visible semantic compromises: nearest-away vs nearest-even is collapsed to `Irrm_NEAREST`, and `VRINTX` does not signal inexactness.

## Shared LDM/STM Helper

`mk_ldm_stm` emits IR for integer block transfers after decode-time validation. It first captures old `Rn`, uses the possibly misaligned value directly as the anchor, counts registers, and applies writeback before transfers for decrementing modes and after transfers for incrementing modes. The early decrement writeback is intentional to keep stack extension logic correct if a push faults.

The helper builds explicit arrays of transfer registers and offsets. When the base register is in the transfer list without writeback, it reorders the transfer so base loads happen last and base stores happen first. For `LDMIA sp!, {..., pc}` it marks the jump kind as `Ijk_Ret`. Loads use `putIRegA` for ARM, but Thumb loads use `llPutIReg` because `putIRegT` refuses writes to r15 and LDM can load the PC. Stores use old `Rn` if the base register itself is being stored.

## VFP Decoder Fragment

The visible beginning of `decode_CP10_CP11_instruction` asserts the low 28-bit caller contract and mode-specific condition-code convention. It then decodes VFP load/store multiple forms:

- `FLDMX/FSTMX`, `FLDMIAX/FSTMIAX`, and `FLDMDBX/FSTMDBX` use odd offsets, transfer D registers, and update `Rn` by `4 + 8 * nRegs` for IA/DB forms.
- `FLDMD/FSTMD`, `FLDMIAD/FSTMIAD`, and `FLDMDBD/FSTMDBD` use even offsets and update `Rn` by `8 * nRegs`.

Both families reject invalid writeback through r15, reject Thumb use of r15 as base, enforce nonzero register counts, reject D register ranges beyond D31, and side-exit on false conditions before memory operations. Base update ordering mirrors the stack-extension reasoning used elsewhere: decrementing writeback occurs before transfers, incrementing writeback after transfers. Loads/stores use F64 D-register accessors.

The chunk ends in the `fmrx/fmxr` recognition block. The visible successful `FMRX` case transfers FPSCR to an integer register, or when `rD == 15`, copies FPSCR[31:28] into the integer condition flag thunk via `setFlags_D1(ARMG_CC_OP_COPY, ...)` and prints `fmstat`. The actual `FMXR` handling and later VFP cases are outside this chunk.

## Control Flow and State Model

Most decoders use a uniform boolean-recognizer contract: return `True` after emitting IR for a recognized instruction; return `False` when the encoding does not belong to the function. For dense decoders, local labels such as `after_vfp_fldmx_fstmx` and `after_vfp_fldmd_fstmd` avoid treating rejected subforms as global failures.

Instruction conditionalization has three styles:

- Simple register/flag operations pass `condT` to conditional put helpers.
- Memory operations that could fault often emit a side exit (`mk_skip_over_T32_if_cond_is_false` or `mk_skip_over_A32_if_cond_is_false`) and then generate unconditional memory IR.
- Some ARMv8 acquire/release operations use guarded loads/stores but unconditional fences, a documented performance/correctness tradeoff.

Architectural state touched in this chunk includes integer registers, D/Q/F floating/vector registers, FPSCR, CC thunk fields, Q flag, GE flags, ITSTATE-derived SIGILL checks, memory effects, memory barriers, and load-linked/store-conditional reservation state.

## Dependencies

This chunk relies on earlier file helpers for IR construction and architectural access: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `unop`, `binop`, `triop`, `loadLE`, `storeLE`, `storeGuardedLE`, `loadGuardedLE`, `getIRegA/T`, `putIRegA/T`, `llGetIReg`, `llPutIReg`, `getDReg`, `putDReg`, `getDRegI64`, `putDRegI64`, `getQReg`, `putQReg`, `llGetFReg`, `llPutFReg`, `llGetFReg_up_to_64`, `llPutFReg_up_to_64`, `mk_get_IR_rounding_mode`, `align4if`, `mk_armg_calculate_condition`, and `nCC`.

It also depends on VEX IR operations and statements, ARM helper functions for saturation and flags, dirty helper functions for AES/SHA/PMULL, bit macros such as `BITSn` and `SLICE_UInt`, debug macro `DIP`, and side-exit/SIGILL helpers for ARM/Thumb conditional execution and IT block legality.

## Risks and Edge Cases

- The chunk starts inside `dis_neon_data_2reg_misc`, so variables and outer switch context are defined before line 7298.
- NEON and ARMv8 vector memory/layout code assumes little-endian ordering in several places. Porting or reusing this logic for big-endian guest state would be risky.
- Half/single NEON `VCVT` contains an unconditional assertion, so code beneath it is currently dead unless that assertion is removed.
- Many decoders manually duplicate ARM and Thumb bit-pattern recognition. Small encoding mistakes can create silent false negatives or wrong instruction selection.
- Several floating-point rounding implementations intentionally approximate architectural behavior, especially nearest-away/nearest-even and inexact signaling.
- Dirty helper calls depend on exact argument ordering after `breakupV128to32s`; any mismatch with helper ABI would produce wrong crypto/SHA results.
- Conditional memory handling is intentionally mixed between guarded memory operations and side exits. Fence conditionalization is documented as over-conservative in one ARMv8 path.
- The v6 media decoder is a long fall-through chain with many near-identical blocks, making copy/paste errors in opcode masks, register exclusions, Q/GE flag updates, or disassembly strings plausible.
- VFP multiple-transfer comments still include FIXME notes about alignment constraints.

## Unresolved Cross-Chunk References

- The opening NEON context, including the start of `dis_neon_data_2reg_misc` and definitions of `B`, `Q`, `F`, `size`, `dreg`, and `mreg`, is in the previous chunk.
- Delegated NEON decoders called by `dis_neon_data_processing` are outside this chunk unless their definitions appeared earlier.
- Main ARM/Thumb top-level decoders that call `decode_NEON_instruction_ARMv7_and_below`, `decode_V6MEDIA_instruction`, `decode_V8_instruction`, `mk_ldm_stm`, and `decode_CP10_CP11_instruction` are outside this chunk.
- The remainder of `decode_CP10_CP11_instruction` after line 14599 is unresolved, including `FMXR`, scalar VFP arithmetic/conversion, single-precision cases, and the `decode_success_vfp`/failure exits.
- Helper implementations for saturation, overflow detection, GE/Q flag manipulation, conditional side exits, SIGILL generation, and crypto/SHA dirty helpers are referenced but not defined in this chunk.
