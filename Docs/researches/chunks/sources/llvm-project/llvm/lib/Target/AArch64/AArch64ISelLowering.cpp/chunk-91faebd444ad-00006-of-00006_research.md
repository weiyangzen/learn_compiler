## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.cpp`

This chunk implements late SelectionDAG lowering and target hooks for AArch64, mostly around SVE/SVE2 fixed-length vector support, vector shuffles, complex arithmetic lowering, calling convention breakdown, and target-specific DAG simplifications.

**Purpose and role:**  
The code bridges generic LLVM DAG operations into AArch64-specific DAG nodes and intrinsics. It is part of instruction selection lowering, deciding when generic vector operations can become SVE/NEON/AArch64ISD operations, and when fixed-length vectors should be converted through scalable SVE containers.

**Important symbols and behavior:**

- `LowerPARTIAL_REDUCE_MLA` lowers partial dot-product-style multiply-accumulate reductions. Special-cases `v2i32/v16i8`, converts fixed vectors to scalable containers when SVE is preferred, and handles `i8 -> i32 -> i64` accumulation using `SADDWB/UADDWB` and `SADDWT/UADDWT` when SVE2 or streaming SVE is available.
- `LowerGET_ACTIVE_LANE_MASK` lowers fixed-length lane masks through scalable SVE `GET_ACTIVE_LANE_MASK`, then sign-extends and extracts the fixed subvector.
- `LowerFixedLengthFPToIntToSVE` lowers fixed-length vector FP-to-int conversions using SVE `FCVTZS_MERGE_PASSTHRU` or `FCVTZU_MERGE_PASSTHRU`, with separate paths for widening and truncating result types.
- `GenerateFixedLengthSVETBL` builds SVE `tbl`/`tbl2` lowering for fixed-length shuffles. It carefully accounts for minimum and maximum SVE vector sizes, element width, single-source vs two-source masks, runtime VL adjustment, and unsupported cases such as ambiguous 8-bit indexing with variable SVE length.
- `LowerFixedLengthVECTOR_SHUFFLEToSVE` recognizes common shuffle masks and maps them to cheaper SVE/AArch64 nodes before falling back to TBL: splats, `EXT` tail insert via `INSR`, `REV`, `ZIP`, `TRN`, `UZP`, vector reverse, and SVE2.1/SME2.1 `dup_laneq`.
- `getSVESafeBitCast` performs legal scalable vector bitcasts, using packed SVE vector types and special big-endian handling via integer bitcasts, byte swaps, and `AArch64ISD::NVCAST`.
- `SimplifyDemandedBitsForTargetNode` performs target-specific demanded-bit combines for `VSHL(VLSHR x, n), n`, `BICi`, and SVE count intrinsics.
- `canCreateUndefOrPoisonForTargetNode` blocks undef/poison creation for several target constant and shift nodes.
- `isTargetCanonicalConstantNode` marks AArch64 constant-like nodes as canonical, including several `MOVI/MVNI/DUP` forms and selected `FNEG`/`EXTRACT_SUBVECTOR` cases.
- `isComplexDeinterleavingSupported`, `isComplexDeinterleavingOperationSupported`, and `createComplexDeinterleavingIR` expose target support for complex operations and generate NEON/SVE intrinsics such as `fcmla`, `fcadd`, `cdot`, `vcmla`, and `vcadd`.
- Calling-convention hooks preserve ABI behavior for fixed-length SVE vectors by breaking wide vectors into NEON-sized register chunks rather than introducing a new ABI.
- Smaller hooks include `preferScalarizeSplat`, `getMinimumJumpTableEntries`, `hasInlineStackProbe`, `isTypeDesirableForOp`, `shouldPreservePtrArith`, and `LowerFCANONICALIZE`.

**Dependencies and configuration:**  
The logic depends heavily on `Subtarget` feature predicates: `hasSVE`, `hasSVE2`, `hasSVE2p1`, `hasSME2p1`, `isStreamingSVEAvailable`, `isSVEorStreamingSVEAvailable`, `isNeonAvailable`, `hasComplxNum`, `hasFullFP16`, `useSVEForFixedLengthVectors`, target endianness, target Windows status, CPA support, and min/max SVE vector sizes. It also relies on LLVM SelectionDAG APIs, `EVT/MVT`, `ElementCount`, `MachineMemOperand`, `Intrinsic::aarch64_*`, and many `AArch64ISD::*` target nodes.

**Integration role:**  
This code sits at the target-lowering boundary: generic IR/DAG vector operations are transformed into AArch64-specific DAG nodes or target intrinsics that later instruction selection can match to machine instructions. It also influences ABI lowering for function arguments/returns and mid-level optimization decisions through demanded-bits and canonical-constant hooks.

**Risks and edge cases:**  
The most delicate areas are fixed-length-to-scalable conversions, vector shuffle legality under unknown SVE vector length, big-endian scalable bitcasts, and ABI-preserving vector breakdown. Several paths intentionally bail out with empty `SDValue()` when legality is uncertain. Incorrect assumptions about SVE min/max size, element index width, or packed/unpacked scalable layout could silently produce wrong-lane results.

**Study notes:**  
Read this chunk as a collection of legality-preserving rewrites. Many transforms are only valid when indices are relative to the beginning of a fixed vector, or when the exact SVE register size is known. The recurring pattern is: convert fixed vector to scalable container, apply an SVE operation under a predicate or target intrinsic, then extract/convert back to the fixed-length type.
