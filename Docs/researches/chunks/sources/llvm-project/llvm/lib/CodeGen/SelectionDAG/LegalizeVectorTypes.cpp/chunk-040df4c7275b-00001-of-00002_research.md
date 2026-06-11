## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp`

**Purpose:** Implements SelectionDAG vector type legalization for illegal vector types. This chunk covers scalarizing one-element vectors, splitting oversized vectors, and the beginning of widening undersized vectors. It rewrites `SDNode`s into legal scalar/vector pieces while preserving chains, memory operands, masks, EVLs, flags, and target lowering hooks.

**Important symbols/configuration:**
- Core entry points:
  - `DAGTypeLegalizer::ScalarizeVectorResult`
  - `DAGTypeLegalizer::ScalarizeVectorOperand`
  - `DAGTypeLegalizer::SplitVectorResult`
  - `DAGTypeLegalizer::SplitVectorOperand`
  - `DAGTypeLegalizer::WidenVectorResult`
- Helper families are named by legalization mode and role, e.g. `ScalarizeVecRes_*`, `ScalarizeVecOp_*`, `SplitVecRes_*`, `SplitVecOp_*`, `WidenVecRes_*`.
- Uses `TargetLowering::LegalizeTypeAction` via `getTypeAction()` to decide whether operands/results are already scalarized, split, widened, legal, promoted, expanded, etc.
- VP/vector-predicated operations receive special handling for masks and explicit vector length through `SplitMask`, `DAG.SplitEVL`, and `GetWidenedMask`.
- Strict FP nodes require explicit chain result replacement, usually with `TokenFactor` after splitting/unrolling.
- Memory nodes preserve `MachineMemOperand`, `MachinePointerInfo`, alignment, AA metadata, address space, indexed/unindexed assertions, and scalable-vector offsets.

**Dependencies:**
- Local legalizer infrastructure from `LegalizeTypes.h`.
- SelectionDAG APIs: `DAG.getNode`, `getLoad`, `getStore`, `getMaskedLoad`, `getLoadVP`, `SplitVector`, `ExtractVectorElements`, `CreateStackTemporary`, `getVectorShuffle`, etc.
- Target hooks through `TLI`, including custom lowering, boolean contents, vector memory address calculation, scalarized vector load/store, VP legality, and memory address incrementing.
- LLVM support/ADT utilities: `SmallVector`, `SmallBitVector`, `MapVector`, `SetVector`, `TypeSize`, `Align`, `APInt`, `std::gcd`.

**Integration role:**
- This file is a central lowering bridge between target-independent DAG construction and target-legal machine DAGs.
- Scalarization converts `<1 x T>` operations into scalar `T` forms and rewraps only when needed by legal result types.
- Splitting decomposes vector operations into low/high halves, often using `CONCAT_VECTORS` to rebuild legal results for operand legalization.
- Widening pads illegal narrow vectors to target-preferred legal vector types, commonly with poison lanes, widened masks, or VP operations to keep inactive lanes non-trapping.
- It cooperates with target custom legalization via `CustomLowerNode` and `CustomWidenLowerNode` before generic rewrites.

**Risks and edge cases:**
- Boolean representation is target-sensitive. Several paths explicitly adjust vector boolean contents versus scalar boolean contents using `TLI.getBooleanContents()` and extension/truncation.
- Chain handling is high risk: strict FP, loads, stores, atomics, gathers/scatters, and VP loads/stores must replace old chain results correctly or introduce ordering bugs.
- Memory splitting/widening is sensitive to byte-sized element assumptions; non-byte-sized vectors often fall back to scalarized load/store paths.
- Scalable vectors have many special paths and explicit fatal errors for unsupported scalarization/extraction cases.
- Stack spill/load fallbacks are used for hard cases like cross-boundary insert/extract, VP splice/reverse, and some scalable subvector extraction; these preserve correctness but may be expensive.
- Trap safety is explicitly handled in `WidenVecRes_BinaryCanTrap`; widening trapping ops over poison/undef lanes is avoided unless VP masking can make inactive lanes safe.
- Endianness affects bitcast splitting/widening and integer joining/splitting.
- Some paths assert fixed vector constraints, e.g. shuffle construction, build-vector fallback, and power-of-two assumptions in truncate helpers.

**Study notes:**
- Start with the dispatcher functions; each switch maps `ISD::*` opcodes to a small legalization recipe.
- For scalarization, look for whether an operand is already scalarized or must be lane-0 extracted from an otherwise legal vector.
- For splitting, track `Lo`/`Hi` plus any side-result registration through `SetSplitVector` or `ReplaceValueWith`.
- For widening, note the default pattern: widen operands, create a wider op, and fill extra lanes with poison or mask them off.
- Memory legalization is best read separately from pure arithmetic legalization because it must update chains and pointer metadata.
- This chunk ends partway through `WidenVecRes_VP_GATHER`; behavior after that point is not visible here.
