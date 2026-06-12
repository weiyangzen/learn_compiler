# Chunk Research: chunk_763bbada658f_0002

Source path: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 7316-13857

## Scope

This chunk covers a large middle slice of the ARM64-to-VEX IR translator. It begins inside the tail of `dis_ARM64_load_store`, at the final ARMv8.1 LSE compare-and-swap handling, then includes the complete `dis_ARM64_branch_etc` decoder for control-flow, system-register, cache-maintenance, barrier, hint, and exception-like instructions.

The remainder of the range introduces the SIMD/FP helper layer and many AdvSIMD decoder functions. The helper layer builds reusable IR for lane interleaving, immediate expansion, table lookup, widening, narrowing, pairwise/fold reductions, saturating arithmetic, QC flag updates, floating pairwise rearrangement, and fixed-point conversion scaling. The decoder layer begins with EXT/TBL/TBX/ZIP/UZP/TRN/copy/immediate/scalar forms and continues through vector shift, three-different, three-same, FP16, and the start of two-register-misc instructions. The range ends mid-function in `dis_AdvSIMD_two_reg_misc`, immediately after the `CMLT ... #0` case returns.

## APIs And Functions Defined

- `dis_ARM64_branch_etc(dres, insn, archinfo, abiinfo, sigill_diag)` decodes non-load/store ARM64 instructions including branches, sysreg moves, barriers, cache maintenance, hints, traps, and CLREX.
- Lane rearrangement constructors `mk_CatEvenLanes*`, `mk_CatOddLanes*`, and `mk_Interleave*` wrap VEX vector interleave/cat IROps for 64x2, 32x4, 16x8, and 8x16 lane shapes.
- Immediate helpers `Replicate`, `Replicate32x2`, `Replicate16x4`, `Replicate8x8`, `VFPExpandImm`, and `AdvSIMDExpandImm` implement ARM FP/SIMD immediate expansion contracts.
- Decode-shape helpers `getLaneInfo_Q_SZ`, `getLaneInfo_IMMH_IMMB`, `handle_DUP_VEC_ELEM`, `math_DUP_VEC_ELEM`, and `math_VEC_DUP_IMM` map instruction fields to lane counts, types, vector constants, and duplicated lane values.
- SIMD math helpers include `math_FOLDV`, `math_TBL_TBX`, `math_BINARY_WIDENING_V128`, `math_ABD`, `math_WIDEN_LO_OR_HI_LANES`, `math_WIDEN_EVEN_OR_ODD_LANES`, `math_NARROW_LANES`, `math_SQABS`, `math_SQNEG`, `math_MULL_ACC`, `math_SQDMULL_ACC`, `math_MULLS`, `math_SQDMULH`, `math_SQRDMLAH`, `math_QSHL_IMM`, `math_RHADD`, `math_ADDLP`, and `math_REARRANGE_FOR_FLOATING_PAIRWISE`.
- State helpers `putLO64andZUorPutHI64`, `math_ZERO_ALL_EXCEPT_LOWEST_LANE`, `updateQCFLAGwithDifferenceZHI`, and `updateQCFLAGwithDifference` encapsulate destination-register merging/zeroing and sticky saturation status updates.
- Fixed-point conversion scale helpers `two_to_the_minus` and `two_to_the_plus` recursively compute powers of two for SCVTF/UCVTF and FCVTZS/FCVTZU immediate forms.
- AdvSIMD decoder functions visible in this chunk include `dis_AdvSIMD_EXT`, `dis_AdvSIMD_TBL_TBX`, `dis_AdvSIMD_ZIP_UZP_TRN`, `dis_AdvSIMD_across_lanes`, `dis_AdvSIMD_copy`, `dis_AdvSIMD_modified_immediate`, `dis_AdvSIMD_scalar_copy`, `dis_AdvSIMD_scalar_pairwise`, `dis_AdvSIMD_scalar_shift_by_imm`, `dis_AdvSIMD_scalar_three_different`, `dis_AdvSIMD_scalar_three_same`, `dis_AdvSIMD_scalar_three_same_extra`, `dis_AdvSIMD_scalar_two_reg_misc`, `dis_AdvSIMD_scalar_two_reg_misc_fp16`, `dis_AdvSIMD_scalar_x_indexed_element`, `dis_AdvSIMD_shift_by_immediate`, `dis_AdvSIMD_three_different`, `dis_AdvSIMD_three_same`, `dis_AdvSIMD_three_same_extra`, `dis_AdvSIMD_three_same_fp16`, and the beginning of `dis_AdvSIMD_two_reg_misc`.

## Control Flow

`dis_ARM64_branch_etc` is a linear pattern-matching decoder. Each block tests bit fields with `INSN`, builds IR, sets `dres` when the instruction terminates the current IRSB, emits `DIP`, and returns `True`. If no case matches it optionally prints a SIGILL diagnostic and returns `False`.

Branch cases update PC and `DisResult` precisely:

- Conditional `B.cond`, `CBZ/CBNZ`, and `TBZ/TBNZ` emit `IRStmt_Exit` to the taken target, set the fall-through PC to `guest_PC_curr_instr + 4`, and stop with boring jump kind.
- Immediate and register branches set PC directly. `BL`/`BLR` also write link register X30 and use `Ijk_Call`; `RET` uses `Ijk_Ret`; plain `B` and `BR` use boring stop kinds.
- `SVC #0`, `BRK`, `YIELD`, cache-maintenance exits, and illegal DC ZVA each stop the block with special jump kinds such as syscall, trap, yield, instruction-cache invalidation, data-cache flush, or SIGILL.

System-register decoding is also linear. Recognized `MRS` and `MSR` forms either call dirty helpers, use faked constants, or read/write guest-state offsets such as `OFFB_TPIDR_EL0`, `OFFB_FPCR`, `OFFB_QCFLAG`, and flag thunks for NZCV. Cache maintenance uses `archinfo` line-size fields to align ranges and writes `OFFB_CMSTART`/`OFFB_CMLEN` before requesting frontend/backend cache actions.

The SIMD helpers generate IR expression trees rather than dispatching instructions directly. Many allocate temporaries, assign intermediate vector expressions, and return an `IRTemp` to decoder callers. Saturating helpers usually compute both saturated and unsaturated results so the caller can update `QCFLAG`.

The AdvSIMD decoder functions follow a common shape: validate the top-level encoding, extract fields, test sub-opcodes, reject architecturally invalid shapes with `return False`, generate VEX IR, write vector/scalar register state, print disassembly, and return `True`. There is no table-driven dispatch in this chunk; the master caller that orders these decoder functions is outside the range.

## State And Data Effects

- Integer state changes include general register writes via `putIReg*`, PC writes via `putPC`, and flag-state changes via `setFlags_COPY`.
- Vector/FP state changes use `putQReg128`, `putQRegLO`, `putQRegLane`, and `putLO64andZUorPutHI64`. Many 64-bit vector forms explicitly zero the upper half with `math_MAYBE_ZERO_HI64`, `Iop_ZeroHI64ofV128`, or lane writes.
- System state touched in this range includes `OFFB_TPIDR_EL0`, `OFFB_FPCR`, `OFFB_QCFLAG`, `OFFB_CMSTART`, `OFFB_CMLEN`, and LLSC reservation state through `OFFB_LLSC_SIZE` or `Imbe_CancelReservation`.
- Memory effects include LSE CAS/CASP IR statements at the beginning of the chunk and `DC ZVA` stores that zero a cache block-sized range. Cache maintenance instructions do not directly model data mutation except for DC ZVA; they request exits with invalidate/flush jump kinds.
- Memory-ordering effects are modeled with `IRStmt_MBE(Imbe_Fence)` for acquire/release LSE cases, barriers, cache maintenance, and conservative ordering around maintenance exits.
- Dirty helpers are used for host or environment-dependent values: MIDR_EL1, ID_AA64PFR0_EL1, ID_AA64ISAR0/1_EL1, ID_AA64MMFR0/1_EL1, CNTVCT_EL0, CNTFRQ_EL0, and 64-bit polynomial multiply (`arm64g_dirtyhelper_PMULLQ`).
- `QCFLAG` is sticky: helper update functions OR a detected saturated-vs-unsaturated difference into the existing V128 QC state rather than replacing it with a boolean scalar.

## Dependencies

- The chunk depends heavily on VEX IR constructors and statement builders: `newTemp`, `newTempV128`, `assign`, `stmt`, `mkexpr`, `mkU*`, `binop`, `unop`, `triop`, `IRStmt_Exit`, `IRStmt_CAS`, `IRStmt_Dirty`, `IRStmt_MBE`, and `unsafeIRDirty_1_N`.
- Register access, naming, and guest-state offsets are provided by surrounding file helpers outside this range: `getIReg*`, `putIReg*`, `getQReg*`, `putQReg*`, `nameIReg*`, `nameQReg*`, `nameArr_Q_SZ`, `math_MAYBE_ZERO_HI64`, `math_DUP_TO_V128`, `math_DUP_TO_64`, `mk_get_IR_rounding_mode`, and many `mkVec*` operator selectors.
- Branch behavior depends on globals and offsets defined elsewhere in the translator, especially `guest_PC_curr_instr` and `OFFB_PC`.
- Architecture and ABI inputs influence decoding: `VexArchInfo` supplies cache line sizes, DC ZVA prohibition, FP16 hwcaps, and cache block size; `VexAbiInfo` selects fallback LLSC handling for `CLREX`.
- Sysreg and PMULLQ behavior depends on helper symbols declared elsewhere: `arm64g_dirtyhelper_MRS_*`, `arm64g_dirtyhelper_PMULLQ`, and the VEX dirty-call ABI.
- FP16 decode functions are gated on `VEX_HWCAPS_ARM64_FP16`; without that hwcap they return `False` even if the bit pattern matches.

## Risks And Invariants

- This chunk is boundary-fragmented. Lines 7316-7387 are the end of `dis_ARM64_load_store`, and line 13857 is inside `dis_AdvSIMD_two_reg_misc`; standalone parsing of only this range is incomplete.
- Decoder ordering is an invariant controlled outside the chunk. Several bit patterns overlap at broad-mask level and rely on trying these functions in the correct surrounding order.
- Invalid instruction forms are commonly represented by `return False` rather than explicit SIGILL IR. The caller must distinguish unsupported/invalid cases and continue trying other decoders or raise SIGILL.
- Many helpers assert lane sizes and field ranges with `vassert`. If a caller passes an unchecked size or an invalid op selector, the translator can assert rather than gracefully reject the instruction.
- FP and SIMD approximations are explicitly noted in comments: FMAXNM/FMINNM are marked kludged, FMULX is treated as FMUL, FCVTXN uses nearest instead of round-to-odd, and FMLA/FMLS mention double rounding rather than fused operations.
- Saturating arithmetic correctness depends on comparing appropriately masked saturated and unsaturated results. Several scalar and Q=0 vector paths zero unused lanes to prevent non-participating lanes from polluting QC updates.
- Cache and sysreg emulation intentionally fakes or degrades architectural feature registers. This is a compatibility contract with Valgrind's emulation environment, not a complete reflection of host hardware.
- Immediate expansion helpers rely on exact ARM encoding details. `VFPExpandImm` contains a spec correction comment for exponent width, and `AdvSIMDExpandImm` has intentional overflow-before-widen behavior for some shifted immediates.
- `DC ZVA` computes the clear size from `archinfo->arm64_cache_block_size + 2`; the validity of that field is assumed from earlier architecture setup.
- The chunk contains many repeated zero-upper-lane patterns. Omitting one can leak stale high vector lanes into later instructions, especially in scalar or 64-bit vector forms.

## Unresolved Cross-Chunk References

- The beginning of `dis_ARM64_load_store`, including the full single-register CAS case that starts before line 7316, is outside this chunk.
- The rest of `dis_AdvSIMD_two_reg_misc` after line 13857 is outside this chunk, so the complete two-register-misc instruction surface and function epilogue are unresolved here.
- The top-level ARM64 dispatcher that calls `dis_ARM64_branch_etc` and the AdvSIMD decoder functions is outside this chunk; exact decoder precedence cannot be proven locally.
- Definitions of register accessor helpers, vector operator selector helpers, IR utility helpers, dirty helper declarations, guest-state offset constants, and `ARM64VecESize` enum values are outside this range.
- Some helper functions defined here are likely consumed by decoder functions later in the same source file but outside this chunk, especially generic SIMD widening/narrowing, QC update, table lookup, and pairwise rearrangement helpers.
- Correctness of faked system register values depends on comments and external kernel/emulation expectations not visible in this slice.
