## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizerHelper.cpp`

**Purpose:** This chunk implements many `LegalizerHelper` transformations for LLVM GlobalISel. The visible code rewrites illegal or unsupported generic MIR operations into narrower scalar pieces, simpler generic operations, stack-memory sequences, or target-supported equivalents.

**Important Symbols And Behavior:**

- Narrowing helpers:
  - `narrowScalarMul`, `narrowScalarBasic`, `narrowScalarSelect`, `narrowScalarExt`
  - `narrowScalarExtract`, `narrowScalarInsert`
  - `narrowScalarCTLZ`, `narrowScalarCTTZ`, `narrowScalarCTLS`, `narrowScalarCTPOP`
  - These split wide values with `extractParts`, operate on smaller pieces, and reassemble with `insertParts`, `buildMergeLikeInstr`, or copies.
- Bit count lowering:
  - `lowerBitCount` handles `G_CTLZ`, `G_CTTZ`, `G_CTPOP`, `G_CTLS`.
  - Uses supported-operation checks through `LI.getAction`.
  - Falls back to Hacker’s Delight-style bit tricks for count-leading/trailing/popcount.
- Shift and rotate lowering:
  - `lowerFunnelShift`, `lowerFunnelShiftWithInverse`, `lowerFunnelShiftAsShifts`
  - `lowerRotate`, `lowerRotateWithReverseRotate`
  - Prefer reverse rotates/funnel shifts when legal, otherwise lower to shifts, masks, and ORs.
- Integer/FP conversion lowering:
  - `lowerUITOFP`, `lowerSITOFP`, `lowerFPTOUI`, `lowerFPTOSI`, `lowerFPTOINT_SAT`
  - Includes special paths for `i64 -> f16/f32/f64`, `i1 -> fp`, `f32 -> i64`, and saturated conversions.
  - Uses `APFloat`, `APInt`, target float semantics, and explicit NaN/bounds handling.
- FP truncation and extension:
  - `lowerFPExtAndTruncMem` uses stack temporaries with truncating/extending loads/stores.
  - `lowerFPTRUNC_F64_TO_F16` manually implements f64-to-f16 round-to-nearest-even.
  - `lowerFPTRUNC_F32_TO_BF16` implements bf16 rounding and NaN quieting.
- FP math/min/max:
  - `lowerFPOWI`, `lowerFMODF`, `lowerFMinNumMaxNum`, `lowerFMinimumMaximum`, `lowerFMad`
  - Handles NaN propagation, signed zero rules, canonicalization, and fast-math flags.
- Vector and aggregate operations:
  - `lowerMergeValues`, `lowerUnmergeValues`
  - `lowerExtractInsertVectorElt`
  - `lowerShuffleVector`
  - `lowerVECTOR_COMPRESS`
  - These use scalarization, stack temporaries, element extraction, and vector rebuilding.
- Stack/register intrinsics:
  - `lowerDynStackAlloc`, `getDynStackAllocTargetPtr`
  - `lowerStackSave`, `lowerStackRestore`
  - `lowerReadWriteRegister`
- Arithmetic lowering:
  - `lowerSADDO_SSUBO`, `lowerSADDE`, `lowerSSUBE`
  - `lowerAddSubSatToMinMax`, `lowerAddSubSatToAddoSubo`, `lowerShlSat`
  - `lowerSMULH_UMULH`, `lowerMulfix`
  - `lowerAbsToAddXor`, `lowerAbsToMaxNeg`, `lowerAbsToCNeg`
  - `lowerAbsDiffToSelect`, `lowerAbsDiffToMinMax`
- Bit manipulation:
  - `lowerBswap`
  - `lowerBitreverse`
  - helper `SwapN`
  - `lowerISFPCLASS`
  - `lowerSelect`
- Memory intrinsic lowering:
  - `lowerMemset`, `lowerMemcpyInline`, `lowerMemcpy`, `lowerMemmove`, `lowerMemCpyFamily`
  - helper `findGISelOptimalMemOpLowering`
  - helper `getMemsetValue`
  - Uses target lowering hooks to choose memory operation widths and store limits.

**Dependencies And Integration Points:**

- Heavy use of `MachineIRBuilder` through `MIRBuilder` for creating generic MIR instructions.
- Uses `MachineRegisterInfo` (`MRI`) for register types and virtual register creation.
- Uses legality information via `LI`, target hooks via `TLI`, and memory/layout data through `MachineFunction`, `DataLayout`, `MachineFrameInfo`, and `MachineMemOperand`.
- Uses LLVM utility types and APIs: `LLT`, `APInt`, `APFloat`, `Align`, `TypeSize`, `SmallVector`, `DenseMap`, `CmpInst::Predicate`.
- Integrates with observer notifications when mutating existing instructions in place, e.g. `Observer.changingInstr(MI)` / `Observer.changedInstr(MI)`.
- Most successful lowerings end by erasing the original instruction with `MI.eraseFromParent()` and returning `Legalized`; unsupported cases return `UnableToLegalize`.

**Risks And Edge Cases:**

- Several paths explicitly reject unsupported forms, especially vectors, scalable vectors, non-power-of-two sizes, non-byte-sized elements, non-integral pointers, and irregular scalar widths.
- Some operations assume exact type relationships, such as source size being exactly `2 * NarrowSize`.
- Stack-temporary lowerings for FP/vector/memory operations depend on correct alignment and memory operand metadata.
- NaN, signed zero, saturation bounds, and quiet/signaling NaN behavior are handled carefully but are easy regression areas.
- Memory lowering uses target heuristics and may change stack object alignment; this interacts with stack realignment constraints.
- `lowerExtractInsertVectorElt` has a visible constant-index check `IdxVal <= NumElts`; since vector indices are zero-based, this boundary is worth studying carefully in context.
- Several comments mark incomplete parity with SelectionDAG or TODO/FIXME gaps, especially for vector legalization, dynamic inline memcpy, memmove overlap behavior, and alternative conversion strategies.

**Study Notes:**

- This chunk is a catalog of GlobalISel legalization strategies: split, widen, lower to simpler ops, use stack memory, or defer when target legality does not support the transform.
- `LLT` type manipulation is central: most transforms preserve element counts while changing scalar size, or scalarize vectors into element registers.
- The legality layer is not just a validator; it directly influences which expansion is chosen.
- Many lowerings are deliberately target-neutral but still query target preferences for memory widths, boolean contents, stack behavior, and operation legality.
- For compiler study, useful themes are:
  - how generic MIR encodes multi-result operations,
  - how legalization preserves semantics across type changes,
  - how floating-point edge cases are represented with integer bit operations,
  - how memory intrinsics become typed load/store sequences,
  - how GlobalISel mirrors or partially ports SelectionDAG lowering logic.
