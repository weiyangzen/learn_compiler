## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp`

Partial view of X86 `TargetTransformInfo` cost modeling. This chunk implements many `X86TTIImpl` hooks that LLVM vectorizers, inliner, constant hoisting, loop strength reduction, and intrinsic expansion use to decide whether transformations are profitable or ABI-safe for X86 subtargets.

Purpose:
- Models scalarization, shuffle, memory, masked memory, gather/scatter, reduction, interleaved access, immediate materialization, address computation, and branch costs.
- Encodes many X86 feature-dependent choices via `ST` subtarget predicates such as `hasAVX512()`, `hasAVX2()`, `hasSSE41()`, `hasBWI()`, `hasVBMI()`, `hasBMI()`, `hasEGPR()`, `preferGather()`, and `preferScatter()`.
- Provides legality/profitability hooks for masked loads/stores, nontemporal memory ops, gather/scatter, alternate add/sub instructions, vectorized addressing, interleaved vectorization, and reduction expansion.

Important symbols and behavior:
- `getScalarizationOverhead()` refines generic scalarization costs, especially for 128-bit lanes, insert/extract subvector costs, `vXi1` extraction via `MOVMSK`, and SLP poison-source insertion heuristics.
- `getReplicationShuffleCost()` has AVX-512-specific promotion logic for narrow element replication shuffles, including promotion from `i1/i8/i16` to legal shuffle widths and cast costs.
- `getMemoryOpCost()` estimates load/store throughput by legalizing vector types, splitting memory ops, accounting for subvector insert/extract, scalarization for tiny ops, uniform loads, constant stores, and slow unaligned 32-byte accesses.
- `getMaskedMemoryOpCost()` routes illegal masked memory through scalarized mask/value extraction plus branches and scalar memops; legal cases account for promotion, mask expansion, AVX-512 vs pre-AVX512 maskmov costs, and scalar APX masked ops.
- `getGatherScatterOpCost()` and `getGSVectorCost()` model legal gather/scatter with split factors, index-width reduction for AVX-512 `VF >= 16`, and high fallback overheads when gather/scatter is not profitable.
- `getArithmeticReductionCost()` and `getMinMaxReductionCost()` contain ISA-specific cost tables for SSE2/SSE4.1/AVX/AVX2/AVX512/SLM and fall back to generic reductions for unsupported shapes.
- Immediate-cost hooks, `getIntImmCost*()`, guide constant hoisting and treat many instruction operands as free when X86 can encode them directly or later lowering rewrites them.
- ABI/inlining hooks, `areInlineCompatible()` and `areTypesABICompatible()`, require callee features to be a subset of caller features and guard vector/aggregate calls when AVX-512 register availability differs.
- Interleaved memory cost hooks use AVX-512 formulas/tables and large SSE/AVX2 lookup tables for deinterleave/interleave shuffle sequences.

Dependencies visible in the chunk:
- LLVM IR types and instructions: `Type`, `VectorType`, `FixedVectorType`, `Instruction`, `StoreInst`, `GetElementPtrInst`, `CallBase`, `Function`, `IntrinsicInst`.
- LLVM codegen/value types: `EVT`, `MVT`, `ISD`, `TargetLoweringBase::AddrMode`.
- Cost model APIs: `InstructionCost`, `TargetTransformInfo`, `MemIntrinsicCostAttributes`, `IntrinsicCostAttributes`, `CostTblEntry`, `CostTableLookup`.
- Data/layout and analysis helpers: `DL`, `TLI`, `ScalarEvolution`, `SCEV`, `APInt`, `APIntOps::ScaleBitMask`, `KnownBits`, `computeKnownBits`.
- X86 subtarget feature model via `X86Subtarget *ST`.

Integration role:
- This file is the X86 backend’s target-specific answer to generic LLVM optimization questions: “is this legal?”, “how much does it cost?”, and “should this transformation happen?”
- Vectorizers depend on these hooks for scalarization, reductions, interleaving, gather/scatter, address computation, and masked memory decisions.
- Inlining depends on the ABI compatibility checks to avoid unsafe feature-crossing inlines.
- Constant hoisting depends on immediate-cost decisions to avoid obscuring immediates that X86 encodes cheaply.
- Memcmp expansion and intrinsic expansion use these hooks to choose load sizes and scalar/vector expansion strategies.

Risks and caveats:
- Many costs are heuristic or table-driven; comments explicitly mention IACA-derived throughput, rough Intel-provided gather/scatter overheads, and approximate discounted interleaved costs.
- Some paths assume fixed vectors and assert on legalization invariants; scalable vectors are mostly not handled in this visible chunk.
- Several `FIXME`/`TODO` notes indicate known gaps: AVX512 predicate mask handling, exact insertion padding behavior, recent `fdiv` speculation assumptions, memcmp three-way vector compare performance, and incomplete interleaved data-type/stride coverage.
- Cost values may become stale as lowering changes; several tables are tied to “instruction sequences that codegen currently generates.”
- ABI checks for vectors/aggregates are conservative and contain FIXME notes about vector size and aggregate element inspection.

Study notes:
- Read this as policy code for LLVM optimizers, not lowering code: most functions estimate or approve transformations rather than emit instructions.
- Track three recurring inputs: legalized type from `getTypeLegalizationCost()`, subtarget feature predicates from `ST`, and generic fallback behavior from `BaseT`.
- For vector memory costs, pay attention to the distinction between original IR vector shape, legalized vector shape, 128-bit XMM lanes, and final split memory operations.
- For reductions and interleaved accesses, the cost tables are central ABI/performance knowledge: opcode/factor plus `MVT` selects a hand-modeled sequence cost.
- Conservative fallbacks to `BaseT` are common when the type is unsupported, non-simple, scalarized, masked in unsupported ways, or outside the modeled ISA envelope.
