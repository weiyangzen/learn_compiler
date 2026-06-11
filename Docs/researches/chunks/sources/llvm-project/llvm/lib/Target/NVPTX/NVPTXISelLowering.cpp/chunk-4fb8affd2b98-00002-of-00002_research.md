## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`

Partial chunk covering NVPTX SelectionDAG combines, custom legalization, atomics policy, object-file hooks, and target known-bits/demanded-bits handling.

**Purpose:** Implements NVPTX-specific lowering refinements after generic SelectionDAG formation. The code recognizes target-friendly idioms, rewrites generic DAG nodes into NVPTXISD nodes, handles custom result legalization for unsupported types/intrinsics, and encodes target ABI behavior for atomics and PTX data movement instructions.

**Important symbols and behavior:**

- `PerformSELECTShiftCombine` recognizes guarded logical shifts such as `shift_amt > bitwidth-1 ? 0 : shift` and converts them to `NVPTXISD::SRL_CLAMP` / `SHL_CLAMP`, matching PTX shift semantics.
- `PerformVSELECTCombine` special-cases `v4i8` `VSELECT` by scalarizing lanes and doing select work in `i32`, avoiding extra i8/i16 conversions.
- `PerformBUILD_VECTORCombine` optimizes packed 2-element 16-bit vectors into a `PRMT` byte permutation when operands are truncations from `i32`, optionally folding `srl x, 16`.
- `combineADDRSPACECAST` removes inverse addrspace casts.
- `getPRMTSelector`, `computePRMT`, `combinePRMT` implement PRMT selector normalization and constant folding for `NVPTXISD::PRMT`.
- `sinkProxyReg` / `combineProxyReg` push simple operations through `NVPTXISD::ProxyReg` so the proxy wraps loads directly, improving later combines around call-return materialization.
- `combineF16AddWithNeg` rewrites NVVM saturated f16/v2f16 add-with-neg into target subtract nodes using `getF16SubOpc`.
- `NVPTXTargetLowering::PerformDAGCombine` is the central dispatch for visible combines: arithmetic, loads/stores, shifts, min/max, PRMT, ProxyReg, SETCC, SELECT/VSELECT, and intrinsic-without-chain handling.
- `ReplaceBITCAST` custom-lowers bitcast-to-`v2i8` via `i16` unpacking rather than stack-based promotion.
- `ReplaceINTRINSIC_W_CHAIN` custom-lowers NVVM LDU/LDG vector and i8 forms, plus many `tcgen05` load and load-reduction intrinsics through helper calls visible only by name.
- `ReplaceCopyFromReg_128`, `replaceAtomicSwap128`, and `replaceProxyReg` handle custom result legalization for `i128`, proxy register typing, and 128-bit atomics.
- `shouldExpandAtomicRMWInIR`, `shouldInsertFencesForAtomic`, `atomicOperationOrderAfterFenceSplit`, `emitLeadingFence`, and `emitTrailingFence` encode NVPTX atomic expansion/fence policy based on type width, operation, PTX version, SM version, and memory ordering.
- `getPreferredFPToIntOpcode` prefers unsigned FP-to-int conversion unless unsigned is not legal and signed is legal.
- `NVPTXTargetObjectFile::SelectSectionForGlobal` routes globals to the data section.
- `computeKnownBitsForPRMT`, `computeKnownBitsForLoadV`, `computeKnownBitsForTargetNode`, and `SimplifyDemandedBitsForTargetNode` provide target-aware known-bits and demanded-bits simplification, especially for `PRMT`.

**Dependencies and integration points:**

Uses LLVM SelectionDAG APIs (`SDNode`, `SDValue`, `SelectionDAG`, `DAGCombinerInfo`, `TargetLoweringOpt`), LLVM IR atomic classes, `KnownBits`, `APInt`, NVPTX target nodes (`NVPTXISD::*`), NVVM intrinsic IDs, and subtarget feature queries through `STI`. It depends on helper functions/types not shown here, including `getPRMT`, `lowerTcgen05Ld`, `lowerTcgen05LdRed`, `replaceLoadVector`, `combineLOAD`, `combineSTORE`, and several arithmetic combine helpers.

**Risks and correctness sensitivities:**

- PRMT logic is byte-selector-sensitive; selector normalization, sign-extension bit handling, and demanded-bits mapping must stay aligned with PTX ISA semantics.
- `PerformBUILD_VECTORCombine` avoids multi-use truncates to reduce register-pressure regressions; changing this could trade instruction count for worse occupancy/register use.
- Atomic expansion depends tightly on PTX/SM feature gates. Incorrect `STI` checks could emit unsupported atomics or unnecessarily expand native ones.
- Fence splitting is ABI-sensitive for `seq_cst` and CAS-loop emulation; changes risk memory-ordering bugs.
- Custom legalization paths assume specific result layouts and operand conventions, especially for `i128`, vector LDU/LDG, and `tcgen05` intrinsics.

**Study notes:**

This chunk is best read as the late target-specific cleanup layer for NVPTX lowering. The main themes are avoiding inefficient generic legalization, exposing PTX-native operations such as PRMT and clamped shifts, and preserving ABI-correct behavior for calls and atomics. For deeper study, trace each `NVPTXISD::*` node from creation here to instruction selection patterns and PTX emission.
