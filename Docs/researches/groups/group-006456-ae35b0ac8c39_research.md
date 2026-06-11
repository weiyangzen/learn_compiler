## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.h`
Defines `llvm::SITargetLowering`, the AMDGPU Southern Islands/GCN-specific `TargetLowering` implementation for SelectionDAG lowering. This header is the central declaration point for AMDGPU DAG legalization, custom lowering, calling convention handling, address-space behavior, post-isel fixups, known-bits/alignment reasoning, and atomic expansion hooks.

Important symbols and configuration:
- `SITargetLowering final : public AMDGPUTargetLowering` is the main target hook surface.
- Private lowering helpers cover kernel args and implicit args (`lowerKernArgParameterPtr`, `loadImplicitKernelArgument`, `getImplicitArgPtr`), memory/image/buffer intrinsics (`lowerImage`, `lowerSBuffer`, `splitBufferOffsets`, `setBufferOffsets`, `bufferRsrcPtrToVector`), FP ops (`LowerFDIV*`, `lowerFSQRT*`, `lowerFP_ROUND`, `lowerFLDEXP`, `lowerFCOPYSIGN`), vector ops (`lowerINSERT_VECTOR_ELT`, `lowerEXTRACT_VECTOR_ELT`, `lowerVECTOR_SHUFFLE`, `split*VectorOp`), traps/asm, and many DAG combine entry points (`perform*Combine`).
- Calling-convention and ABI-facing APIs include `getRegisterTypeForCallingConv`, `LowerFormalArguments`, `LowerReturn`, `LowerCall`, `LowerCallResult`, SGPR/VGPR allocation helpers, and pointer type overrides for unusual AMDGPU address spaces.
- Wait/ISA-sensitive behavior is exposed via hooks like `EmitInstrWithCustomInserter`, `PostISelFolding`, `AdjustInstrPostInstrSelection`, `finalizeLowering`, atomic IR expansion methods, and relocation decisions (`shouldEmitFixup`, `shouldEmitGOTReloc`, `shouldEmitPCReloc`, `shouldUseLDSConstAddress`).

Dependencies and integration role:
- Depends directly on AMDGPU target internals such as `GCNSubtarget`, `SIMachineFunctionInfo`, `SIRegisterInfo`, `SIDefines.h`, and base lowering in `AMDGPUISelLowering.h`.
- Integrates with both SelectionDAG and MachineInstr/GISel layers: it exposes DAG lowering/custom combine hooks and later-stage value-tracking hooks (`computeKnownBitsForTargetInstr`, `computeKnownAlignForTargetInstr`).
- This header is effectively the contract between generic LLVM codegen and AMDGPU-specific legalization/ABI machinery.

Risks:
- Very large surface area with many subtarget- and address-space-specific branches; correctness depends on consistent implementation across declaration/definition sites.
- Several comments describe intentional representational hacks, especially addrspace(8) pointer handling via `i128`/`v4i32`; these are ABI-fragile.
- Atomic expansion, tail-call eligibility, and special SGPR/VGPR allocation paths are all correctness-sensitive and likely to regress across ISA generations.

Study notes:
- Read this as an index of AMDGPU lowering responsibilities rather than an implementation file.
- The grouping of methods reveals subsystem boundaries: ABI/formal args, memory/image lowering, FP/vector legalization, DAG combines, machine post-processing, and atomic expansion.
- The comments around pointer types, buffer resource wrapping, and dynamic vector extract expansion are especially useful for understanding target-specific invariants.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertHardClauses.cpp`
Implements the AMDGPU machine pass that inserts explicit `s_clause` instructions on GPUs with hard-clause support. The pass does not schedule memory ops itself; it recognizes already-clustered runs of compatible instructions and marks them as clauses for hardware cache/coherency benefits.

Important symbols and configuration:
- Hidden CLI option `amdgpu-hard-clause-length-limit` caps per-clause length; function attribute `"amdgpu-hard-clause-length-limit"` is also honored.
- `enum HardClauseType` classifies instructions by hardware clause category, with different taxonomies for GFX10/GFX1250 vs GFX11+, plus internal/ignore/illegal sentinels.
- `SIInsertHardClauses::getHardClauseType` is the core classifier. It uses `SIInstrInfo` predicates, subtarget generation checks, and `AMDGPU::MIMGInfo` / `MIMGBaseOpcodeInfo` to distinguish VMEM/FLAT/MIMG/BVH/SMEM cases.
- `ClauseInfo` tracks the current candidate clause: `Type`, `First`, `Last`, `Length`, trailing internal instructions, and base operands for clustering checks.
- `emitClause` materializes `AMDGPU::S_CLAUSE` and uses `finalizeBundle` to bundle the clause range.

Dependencies and integration role:
- Depends on `GCNSubtarget`, `SIInstrInfo`, `TargetRegisterInfo`, memory operand introspection (`getMemOperandsWithOffsetWidth`), and clustering policy via `shouldClusterMemOps`.
- Runs as both legacy and new PM machine pass (`SIInsertHardClausesLegacy`, `SIInsertHardClausesPass`), preserving CFG.
- Sits after scheduling/register allocation logic that already grouped similar memory instructions; this pass only annotates those groups.

Risks:
- If base operands cannot be recovered, the pass silently degrades by treating the instruction as unclausable.
- Existing explicit `S_CLAUSE` instructions are respected to avoid nested clauses; this means earlier passes can constrain later clause formation.
- The pass intentionally allows `S_NOP` inside a clause but treats most other non-memory instructions as illegal boundaries; mistakes in classification would change hardware-visible bundling.
- Hard-clause legality differs by generation, especially for GFX10 NSA image instructions (`hasNSAClauseBug`), so subtarget checks are critical.

Study notes:
- The key control flow is: classify instruction, optionally gather base operands, decide whether to extend or flush current clause, then emit at block end.
- The distinction between “hard clauses” here and restartable/XNACK groups is explicit in the file comment and matters for understanding why some internal instructions are tolerated.
- Good entry points for deeper study are `getHardClauseType`, the `shouldClusterMemOps` gate, and `emitClause`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInsertWaitcnts.cpp`
Implements the AMDGPU machine pass that inserts and optimizes wait instructions (`s_waitcnt`, `s_wait_*cnt`, `s_waitcnt_depctr`, async-mark waits, related sequencing) so asynchronous memory/export/scheduler hazards are respected. This is a major correctness pass spanning pre-GFX12 and GFX12+ counter models.

Important symbols and configuration:
- Hidden flags and debug counters alter behavior: `amdgpu-waitcnt-forcezero`, `amdgpu-waitcnt-load-forcezero`, `amdgpu-expert-scheduling-mode`, plus debug counters for forcing EXP/LGKM/VM waits.
- `WaitEventType` models hazard-causing event classes beyond raw hardware counters, including VMEM subtypes, LDS/GDS, export locks, VGPR read/write classes, and async accesses.
- `WaitEventSet` is a compact bitset utility used heavily to reason about mixed pending events and out-of-order completion.
- `WaitcntGenerator` abstracts ISA-specific wait emission/editing. `WaitcntGeneratorPreGFX12` handles combined legacy waits; `WaitcntGeneratorGFX12Plus` handles split counters and optional expert scheduling depctr waits.
- `WaitcntBrackets` is the core analysis state: per-counter lower/upper score bounds, per-regunit scoreboards for VGPR/SGPR/SCC, VMEM type tracking, LDS DMA alias buckets, pending-event sets, and async mark history.
- `SIInsertWaitcnts` drives block traversal, merge/fixpoint propagation across CFG, loop-preheader flush heuristics, forced waits, VCCZ workaround logic, expert scheduling mode toggling, and end-of-wave cache/VGPR cleanup.

Dependencies and integration role:
- Depends on `AMDGPUWaitcntUtils`, `GCNSubtarget`, `SIMachineFunctionInfo`, `SIInstrInfo`, `SIRegisterInfo`, machine loop/postdom analyses, alias analysis, and AMDGPU ISA metadata (`HardwareLimits`, `InstCounterType`, `DepCtr` helpers).
- Integrates with both legacy and new PM pipelines and preserves CFG/AAManager where possible.
- Consumes machine-level instruction metadata and TSFlags predicates (`isVMEM`, `isDS`, `isSMRD`, `isVINTERP`, `usesASYNC_CNT`, etc.), so it is tightly coupled to TableGen-defined instruction properties.

Risks:
- This file encodes many architecture-specific hazard rules and counter semantics; regressions are easy when adding new opcodes or subtarget features.
- Mixed-event/out-of-order logic is conservative by design. Comments note missed precision, especially when multiple event types share a counter timeline.
- CFG merge logic in `WaitcntBrackets::merge` and async-mark truncation are correctness-critical and nontrivial.
- Preheader flush heuristics and expert scheduling mode are performance-sensitive; incorrect waits can either miscompile or over-serialize kernels.
- Several hardware workarounds are embedded here, notably VCCZ recomputation and barrier/exception safety behavior.

Study notes:
- The architecture is easier to follow in layers: event classification, scoreboard state (`WaitcntBrackets`), wait instruction generation (`WaitcntGenerator*`), per-block insertion, then whole-function fixpoint propagation.
- `generateWaitcntInstBefore`, `updateEventWaitcntAfter`, and `WaitcntBrackets::updateByEvent` are the core “consume before use / produce after issue” trio.
- GFX12+ support significantly changes the model: extended counters, combined load/ds or store/ds waits, optional expert scheduling, and depctr handling.
- The end of `run()` also performs adjacent responsibilities: scalar-store cache flush insertion, scheduling-mode toggles, and VGPR deallocation before `S_ENDPGM`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIInstrFormats.td`
TableGen source defining AMDGPU SI-era instruction format metadata, encoding containers, and shared instruction-class bitfields. This file is foundational ABI/tooling input because it determines opcode flags, encoding layouts, and generated predicates used throughout machine codegen passes.

Important symbols and configuration:
- `class InstSI` extends `AMDGPUInst` and declares a large set of per-instruction format/behavior bits: SALU/VALU families, memory formats (`MUBUF`, `MIMG`, `FLAT`, `DS`, etc.), wait-counter relevance (`VM_CNT`, `EXP_CNT`, `LGKM_CNT`, `TENSOR_CNT`, `ASYNC_CNT`), atomic traits, clamp flags, flat segment bits, uniformity flags, and more.
- These bits are packed into `TSFlags{0..63}` and explicitly documented as needing to stay in sync with the C++ `SIInstrFlags` enum. Multiple passes in this subset rely on those flags.
- Default instruction properties are also set here: `SchedRW = [Write32Bit]`, default asm variant, and `hasExtraSrcRegAllocReq` for constant-bus-aware register allocation constraints.
- Pseudo-instruction bases are defined via `PseudoInstSI`, `SPseudoInstSI`, `VPseudoInstSI`, `CFPseudoInstSI`.
- Encoding container classes `Enc32`, `Enc64`, `Enc96`, `Enc128` provide fixed-width `Inst` fields and `Size`.
- Concrete encoding skeletons include `VINTRPe`, pre-GFX11 and GFX10/GFX11 MIMG encodings, `VSAMPLEe`, `VIMAGEe`, `EXPe`, and export encoding variants (`EXPe_ComprVM`, `EXPe_Row`).
- `VINTRPCommon` marks interpolation instructions as VALU-like but `readnone`/side-effect-free despite reading parameter values from special LDS-backed storage.

Dependencies and integration role:
- Feeds TableGen-generated opcode/operand/decoder/encoder metadata used by instruction selection, assembly/disassembly, scheduling, hazard passes, and waitcnt logic.
- `SIInsertWaitcnts.cpp` and `SIInsertHardClauses.cpp` both depend indirectly on these TSFlags through `SIInstrInfo` predicates and opcode properties such as `maybeAtomic`, `ScalarStore`, `ASYNC_CNT`, `FlatGlobal`, `FlatScratch`, `IsAtomicRet`, `GWS`, and format-family bits.
- Encoding classes define binary layout relevant to assembler/disassembler and backend emission.

Risks:
- TSFlag bit positions are manual and brittle; any drift from the corresponding C++ enum would silently corrupt target predicates.
- Many later passes assume semantic correctness of flags like `VM_CNT`, `LGKM_CNT`, `ScalarStore`, `TiedSourceNotRead`, `IsAtomicNoRet`, and segment bits.
- Encoding classes hardcode bit placements for multiple generations; mistakes here affect binary compatibility directly.

Study notes:
- Treat `InstSI` as the semantic schema for AMDGPU machine instructions.
- The TSFlags block is especially important because it is the metadata bridge between TableGen and C++ passes.
- The encoding classes are partial layouts, not full instruction definitions; they become useful when read alongside actual opcode definitions that instantiate them.
