## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk is a dense part of LLVM SelectionDAG combining. It implements target-aware canonicalization and strength reduction for compares, boolean logic, bit operations, shifts, rotates/funnel shifts, byte swaps, load/store merging, absolute difference, select lowering, and masked memory operations.

Important symbols and roles:

- `foldAndOrOfSETCC()` folds `and/or` of comparisons into min/max compares, ABS-based compares, or compact bit-test style expressions when target hooks allow it.
- `visitAND()`, `visitOR()`, `visitXOR()` are the main bitwise combine visitors. They handle constants, vectors, reassociation, reductions, demanded bits, masked merge patterns, carry diamonds, byte-swap idioms, rotate idioms, and target-specific profitability checks.
- `visitSHL()`, `visitSRA()`, `visitSRL()`, `visitRotate()`, `visitFunnelShift()` combine shift/rotate forms, including exact-shift cancellation, shift-pair masking, rotate/funnel recognition, CTZ/CTLZ-related transforms, multiply-high recognition, and average idioms.
- `MatchRotate()` and helpers such as `extractShiftForRotate()`, `matchRotateSub()`, `MatchRotatePosNeg()`, and `MatchFunnelPosNeg()` recognize rotate/funnel-shift idioms from `shl/srl/or/add` patterns.
- `MatchBSwapHWordLow()`, `MatchBSwapHWord()`, `isBSwapHWordElement()`, and related helpers recognize halfword byte-swap patterns and rewrite them to `BSWAP`, `ROTL`, `ROTR`, or shift/or fallbacks.
- `calculateByteProvider()`, `MatchLoadCombine()`, and `mergeTruncStores()` reconstruct multi-byte scalar values from narrow loads/stores and combine them into wider memory operations, optionally with `BSWAP` or rotate.
- `isAndLoadExtLoad()`, `isLegalNarrowLdSt()`, `SearchForAndLoads()`, and `BackwardsPropagateMask()` push masks toward loads so loads can be narrowed or converted to zero-extending loads.
- `foldABSToABD()`, `visitABS()`, `visitABS_MIN_POISON()`, and `foldSelectToABD()` convert absolute-difference idioms to `ABDS`/`ABDU`.
- `foldSelectOfConstants()`, `foldBoolSelectToLogic()`, `foldVSelectToSignBitSplatMask()`, and `visitSELECT()` lower select patterns into arithmetic, logic, min/max, ABD, UMIN, `SELECT_CC`, or boolean masks.
- `visitVPSCATTER()`, `visitMSCATTER()`, and visible start of `visitMSTORE()` simplify masked/VP memory ops, including zero-mask elimination and refinement of gather/scatter base/index forms.

Key dependencies visible in the chunk:

- SelectionDAG APIs: `DAG.getNode`, `getSetCC`, `getLoad`, `getExtLoad`, `getStore`, `getMaskedGather`, `getMaskedScatter`, `getScatterVP`, `FoldConstantArithmetic`, `MaskedValueIsZero`, `computeKnownBits`, `ComputeNumSignBits`, worklist and replacement helpers.
- Target hooks from `TargetLowering`: legality/profitability checks for operations, load/store legality, boolean contents, rotate/funnel support, `hasAndNot`, bit-test support, shuffle legality, memory access allowance, and indexed gather/scatter cleanup.
- Core LLVM types and utilities: `SDValue`, `SDNode`, `EVT`, `MVT`, `APInt`, `KnownBits`, `SDNodeFlags`, `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedGatherSDNode`, `MaskedScatterSDNode`, `VPScatterSDNode`, `BaseIndexOffset`.
- Pattern helpers: `sd_match`, `m_And`, `m_Or`, `m_Xor`, `m_Shl`, `m_Srl`, `m_Sra`, `m_SetCC`, `m_OneUse`, constants/splats, `isBitwiseNot`, and opcode predicates.

Integration role:

This code sits in the SelectionDAG optimization pipeline and rewrites DAG nodes before or after legalization depending on `LegalOperations`, `LegalTypes`, and target hooks. Many transforms are intentionally conditional on legality/profitability so the same generic combine logic can serve many backends without forcing unsupported operations. It also interacts with DAG memory ordering when replacing several loads/stores with a single wider operation.

Risks and correctness constraints:

- Floating-point min/max folding is guarded by NaN and signaling-NaN reasoning; `FMINNUM`, `FMAXNUM`, and IEEE variants are not interchangeable without flags or proof.
- Many folds require `hasOneUse()` to avoid increasing instruction count or changing shared subexpressions.
- Load/store combines reject volatile, atomic, indexed, unsupported, non-round, or unsafe-width memory accesses.
- Endianness is explicitly modeled in load/store and byte-swap combines; some vector/funnel load folds are little-endian only in this chunk.
- Shift transforms carefully guard against overshifts, poison-sensitive cases, exact flags, no-wrap flags, and differing shift amount types.
- Select-to-math transforms depend on boolean representation and are often restricted before legalization to avoid conflicting with backend lowering preferences.

Study notes:

Focus first on `visitAND`, `visitOR`, `visitXOR`, and the shift visitors because they are the main dispatch points. Then trace helper families by pattern class: compare folding, rotate/bswap recognition, memory-width combining, and select lowering. Most combines follow the same structure: prove a semantic identity, check one-use/profitability, ask `TargetLowering` about legality, build replacement DAG nodes, and preserve or intentionally set flags.
