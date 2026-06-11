## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp`

**Purpose:** This chunk implements SelectionDAG type legalization paths for vector widening. It rewrites illegal vector result or operand types into target-legal widened vectors, preserving original semantics through masks, subvector extraction/insertion, scalar unrolling, VP operations, masked memory ops, and chain replacement for side-effecting nodes.

**Important symbols and behavior:**
- `WidenVecRes_*`: widen vector results for scalar ops, selects, shuffles, reverses, `SETCC`, strict floating compares, active lane masks, and related nodes.
- `WidenVectorOperand`: dispatcher for widening illegal vector operands. It delegates by opcode and replaces the original node result unless the helper handles replacement directly.
- `WidenVecOp_*`: operand-widening implementations for casts, compares, stores, masked/VP stores, gathers/scatters, reductions, `VSELECT`, `IS_FPCLASS`, vector element operations, and conversions.
- `convertMask` and `WidenVSELECTMask`: special-case mask legalization to avoid scalarizing common `VSELECT` masks built from `SETCC` or logical combinations of `SETCC`.
- `ModifyToType`: utility to widen or narrow vectors with matching element types, optionally zero-filling inactive lanes.
- `findMemType`, `GenWidenVectorLoads`, `GenWidenVectorExtLoads`, `GenWidenVectorStores`: memory decomposition utilities for legalizing odd-width vector loads/stores using legal scalar/vector chunks.

**Dependencies visible in the chunk:**
- LLVM SelectionDAG APIs: `SelectionDAG`, `SDNode`, `SDValue`, `SDLoc`, `EVT`, `MVT`, `ElementCount`, `TypeSize`.
- Target lowering policy: `TargetLowering`, `TLI.getTypeToTransformTo`, `TLI.getTypeAction`, `TLI.isTypeLegal`, `TLI.isOperationLegalOrCustom`.
- Memory modeling: `LoadSDNode`, `StoreSDNode`, `MaskedStoreSDNode`, `MaskedGatherSDNode`, `MaskedScatterSDNode`, VP store/scatter nodes, `MachineMemOperand`, `MachinePointerInfo`, `AAMDNodes`, `Align`.
- DAG opcodes from `ISD`, including vector, VP, strict FP, masked memory, reduction, compare, and conversion operations.

**Integration role:** This code sits in LLVM’s backend legalization pipeline. It bridges target-independent vector IR/DAG shapes and target-supported machine-legal types. It is especially important for targets that support only power-of-two vectors, have different legal mask element widths, or need VP/masked operations to preserve lane activity when widening.

**Risks and sharp edges:**
- Several paths assume fixed vectors; scalable vectors are rejected or handled by special GCD/subvector logic.
- `convertMask` is intentionally restrictive and asserts that inputs are `SETCC`, converted `SETCC`, or simple logical combinations.
- Some fallback paths scalarize or build vectors element-by-element, which is correct but may be expensive.
- Strict FP operations must preserve chain ordering; helpers explicitly replace chain results with `TokenFactor` or new chain values.
- Widened compare operands may use garbage lanes; comments note possible denormal-float performance concerns.
- Memory widening is alignment-sensitive. Wider loads are allowed only when simple and sufficiently aligned to avoid faults.
- Several cases call `report_fatal_error` when the legalizer encounters an unsupported widening shape.

**Study notes:**
- Track two separate problems: widening the data vector and widening the associated mask/index/vector-length metadata.
- For VP and masked operations, inactive widened lanes are usually controlled with widened masks or explicit EVL.
- For reductions, neutral elements are inserted into extra lanes unless a VP reduction can express the original active element count.
- For stores, the code prefers VP stores, then decomposed legal stores, then masked stores as fallback.
- For load/store decomposition, `findMemType` chooses legal scalar/vector memory types that divide the widened vector width cleanly.
- Chain replacement is a recurring correctness requirement for strict FP and memory nodes with multiple results.
