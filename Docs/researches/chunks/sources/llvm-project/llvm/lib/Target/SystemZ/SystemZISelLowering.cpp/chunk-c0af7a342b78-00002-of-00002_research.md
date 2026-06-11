## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.cpp`

This chunk implements a large part of SystemZ SelectionDAG lowering, DAG combining, known-bits reasoning, and custom MachineInstr insertion. It translates generic LLVM IR/DAG operations into SystemZ-specific DAG nodes, pseudo-instruction expansions, and target intrinsics.

Purpose and integration role:
- Provides custom lowering via `SystemZTargetLowering::LowerOperation`, including vector element insert/extract, vector extends, shifts/rotates, `FSHL`/`FSHR`, addrspace casts, floating-point conversions, atomics, f16 loads/stores, `IS_FPCLASS`, rounding mode reads, cycle counter reads, and vector reductions.
- Provides result replacement for illegal types through `LowerOperationWrapper`, especially 128-bit atomics, `f128`/`i128` bitcasts, and `f16` conversions.
- Provides target DAG combines through `PerformDAGCombine`, optimizing loads/stores, byte swaps, vector shuffles, condition-code masks, vector multiply patterns, FP extend/round pairs, scalarized vector division, and memory intrinsics.
- Provides `EmitInstrWithCustomInserter` expansion for many SystemZ pseudos into MachineBasicBlock control flow and real instructions.

Important symbols and behavior:
- Vector lowering:
  - `lowerINSERT_VECTOR_ELT`, `lowerEXTRACT_VECTOR_ELT` use direct vector ops for legal constant indices, otherwise bitcast through integer vector forms and GPR extraction/insertion.
  - `lowerSIGN_EXTEND_VECTOR_INREG` recognizes shuffle forms that can become unpack operations.
  - `lowerZERO_EXTEND_VECTOR_INREG` lowers to a shuffle with a zero vector.
  - `lowerShift` recognizes splat shift amounts and emits `SystemZISD::*_BY_SCALAR`.
  - `lowerFSHL` / `lowerFSHR` optimize constant `i128` funnel shifts using byte vector shuffles and, when available, vector-enhancements-2 double-bit shifts.
- Floating-point and f16:
  - `lowerFP_EXTEND`, `lower_FP_TO_INT`, `lower_INT_TO_FP` route unsupported `f16` and `i128` conversions through wrapper lowering or libcalls.
  - `lowerLoadF16` and `lowerStoreF16` implement f16 memory operations as integer loads/stores when vector support is absent.
  - `lowerGET_ROUNDING` reads FPC via `EFPC` and maps SystemZ rounding bits to `FLT_ROUNDS` values.
- Atomics and 128-bit handling:
  - `LowerOperationWrapper` lowers 128-bit atomic load/store/cmpxchg through `SystemZISD::ATOMIC_*_128`.
  - `expandBitCastI128ToF128` / `expandBitCastF128ToI128` handle partwise moves when `i128` is not legal.
  - `emitAtomicLoadBinary`, `emitAtomicLoadMinMax`, and `emitAtomicCmpSwapW` expand subword atomic pseudos into compare-and-swap loops.
- DAG combines:
  - `combineLOAD` / `combineSTORE` handle ptr32 address casts, split some 128-bit moves into two 64-bit loads/stores, combine byte-swapped load/store forms, and optimize replicated stores.
  - `combineBSWAP` forms SystemZ byte-reversed loads/stores and pushes bswap through vector insert/shuffle when useful.
  - `combineSELECT_CCMASK`, `combineBR_CCMASK`, `combineGET_CCMASK`, `combineCCMask`, and helpers simplify nested condition-code uses.
  - `combineShiftToMulAddHigh` recognizes vector multiply-add-high forms.
  - `combineMUL` detects even/odd widening vector multiplies.
- Custom insertion:
  - `emitSelect` batches compatible select pseudos into one branch plus PHIs.
  - `emitCondStore` uses store-on-condition instructions when available or emits branch-around-store control flow.
  - `emitMemMemWrapper` expands MVC/CLC/NC/OC/XC and memset pseudos, including loops and EXRL handling.
  - `emitStringWrapper` expands CLST/MVST/SRST loops.
  - `emitTransactionBegin` finalizes transactional-execution instructions and register clobbers.
  - `emitProbedAlloca` emits stack probing loops based on `stack-probe-size`.

Dependencies visible in the chunk:
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDValue`, `SDNode`, `DAGCombinerInfo`, `KnownBits`, `LoadSDNode`, `StoreSDNode`, `AtomicSDNode`.
- SystemZ target definitions: `SystemZISD::*`, `SystemZ::*`, `SystemZMC::*`, register classes, subregisters, CC masks, instruction opcodes.
- Subtarget feature gates: `hasVector()`, `hasVectorEnhancements2()`, `hasVectorEnhancements3()`, `hasFPExtension()`, `hasLoadStoreOnCond()`, `isTargetELF()`.
- ABI/config checks: `EnableIntArgExtCheck`, `VerifyArgABICompliance`, `SYSTEMZAS::PTR32`, `stack-probe-size`.

Risks and sharp edges:
- Many transforms depend on exact opcode shapes, one-use checks, constant masks, and legal type assumptions; small upstream DAG-shape changes can silently disable optimizations.
- Condition-code combining is subtle: `combineCCMask` and `simplifyAssumingCCVal` reason about nested `SELECT_CCMASK`, `IPM`, `ICMP`, and `TM`; incorrect mask computation would miscompile branches/selects.
- 128-bit load/store splitting assumes simple normal memory operations and fixed high/low layout; endian/layout mistakes would be severe.
- Atomic pseudo expansion manually builds retry loops and live-in CC state; CFG or kill-flag mistakes can affect correctness after register allocation.
- f16 handling has separate vector and non-vector paths, with machine opcodes like `LEFR_16`/`LFER_16`; feature gating must stay aligned with instruction availability.
- `emitMemMemWrapper` has complex length/displacement handling and special memset behavior; off-by-one length adjustments are a key study point.

Study notes:
- Start with dispatch tables: `LowerOperation`, `PerformDAGCombine`, and `EmitInstrWithCustomInserter`; they map the visible helper functions to the compiler pipeline.
- Treat `SystemZISD` nodes as the bridge between target-independent DAG and final SystemZ instruction selection.
- Pay close attention to feature gates. Many optimizations are conditional on vector facilities or newer vector-enhancement levels.
- For ABI relevance, study `verifyNarrowIntegerArgs*`: ELF narrow integer args must carry `sext`, `zext`, or `noext` flags unless internal or checking is disabled.
- For backend correctness, the most sensitive regions are condition-code mask folding, atomic loop emission, 128-bit partwise moves, and memory-operation pseudo expansion.
