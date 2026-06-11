## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/TargetLowering.cpp`

Partial view of LLVM SelectionDAG target lowering utilities. This chunk implements generic expansion/legalization helpers used when a target does not directly support an operation or condition code.

Purpose:
- Expands vector splice, vector compress, count-trailing-true/active elements, partial reduction MLA, multi-result FP libcalls, condition-code legalization, vector op splitting, scalarized extracted vector loads, and callsite type metadata.
- Most functions construct replacement `SDValue` DAG nodes using `SelectionDAG` APIs while preserving chains, alignment, memory metadata, and target legality checks.

Important symbols:
- `TargetLowering::expandVectorSplice`: lowers `VECTOR_SPLICE_LEFT/RIGHT` through stack memory by storing two vectors, offsetting a pointer, then loading the result.
- `TargetLowering::expandVECTOR_COMPRESS`: lowers fixed-length `masked_compress` using stack writes, mask-driven output position tracking, and optional passthru preservation.
- `TargetLowering::expandCttzElts`: computes trailing element count via mask/step vectors and `VECREDUCE_UMAX`.
- `TargetLowering::expandPartialReduceMLA`: expands partial reduction multiply-accumulate ops by extending operands, multiplying if needed, extracting subvectors, and reducing with `ADD`/`FADD`.
- `canFoldStoreIntoLibCallOutputPointers`: checks whether stores of multi-result FP nodes can safely become libcall output pointers without cycles or nested call sequences.
- `TargetLowering::expandMultipleResultFPLibCall`: lowers a multi-result FP operation to a runtime libcall, optionally folding result stores into output pointer arguments.
- `TargetLowering::LegalizeSetCCCondCode`: legalizes or expands unsupported condition codes through swaps, inversion, boolean logic for `i1`, or compound ordered/unordered FP comparisons.
- `TargetLowering::expandVectorNaryOpBySplitting`: splits a vector n-ary op into legal low/high halves and concatenates them.
- `TargetLowering::scalarizeExtractedVectorLoad`: replaces vector-load-plus-extract with a scalar load when safe and profitable.
- `TargetLowering::setTypeIdForCallsiteInfo`: attaches callsite type info for indirect calls when call graph section or callsite info emission is enabled.

Dependencies and integration:
- Heavily depends on SelectionDAG primitives: `DAG.getNode`, `getLoad`, `getStore`, `getSetCC`, `getSetCCVP`, `CreateStackTemporary`, vector split/extract helpers, and memory ordering helpers.
- Uses LLVM codegen types and metadata: `EVT`, `MVT`, `SDNode`, `SDValue`, `LoadSDNode`, `StoreSDNode`, `MachineFunction`, `MachinePointerInfo`, `Align`, `RTLIB`, `CallLoweringInfo`.
- Integrates with target hooks such as `isOperationLegalOrCustom`, `getCondCodeAction`, `isCondCodeLegalOrCustom`, `allowsMemoryAccess`, `shouldReduceLoadWidth`, `getVectorIdxTy`, and libcall configuration.
- Memory-based expansions rely on fixed stack temporaries and stack pointer info, so they participate in normal DAG chain ordering and later instruction selection.

Risks:
- Stack-memory expansions are conservative but can be expensive and may inhibit optimization if not later cleaned up.
- `expandVECTOR_COMPRESS` explicitly rejects scalable vectors with `report_fatal_error`; scalable support must be target-provided.
- Store folding into libcalls is cycle-sensitive; incorrect predecessor analysis could create invalid DAG dependencies or nested call sequences.
- `scalarizeExtractedVectorLoad` must preserve memory ordering and alignment exactly; mistakes could affect volatile-like ordering semantics even for simple loads.
- Condition-code expansion has many legality-dependent paths; unsupported combinations intentionally hit `llvm_unreachable`.

Study notes:
- This code is a good map of LLVM’s “generic fallback” lowering style: check target legality first, then build equivalent SelectionDAG nodes with explicit chains and metadata.
- For vector lowering, note the recurring pattern: avoid scalable-vector generic expansion unless sizes are known, and preserve element counts through `EVT`/`ElementCount`.
- For memory transforms, track three things together: pointer calculation, `MachinePointerInfo`, and chain/result ordering.
- For FP condition expansion, ordered/unordered semantics are decomposed into simpler comparisons plus `AND`/`OR`, with VP variants handled separately through mask and EVL operands.
