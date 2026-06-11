## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver2.td`
Purpose: TableGen machine model for AMD Zen 2 used by the X86 backend’s scheduler and instruction-cost heuristics. It defines core pipeline resources, register files, load-use latencies, and large `WriteRes`/`InstRW` mappings from X86 scheduling classes and instruction regexes to Zen 2 execution behavior.

Important symbols/configuration: `Znver2Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 224`, `LoadLatency = 4`, `MispredictPenalty = 17`, and notably `CompleteModel = 0`. Resources are split into `Zn2ALU*`, `Zn2AGU*`, `Zn2FPU*`, plus grouped schedulers (`Zn2ALU`, `Zn2AGU`, `Zn2FPU`), PRFs (`Zn2IntegerPRF`, `Zn2FpuPRF`), and `Zn2RCU`. The helper multiclasses `Zn2WriteResPair` and `Zn2WriteResFpuPair` centralize register-vs-folded-load scheduling. `ReadAdvance` entries encode integer and vector load-use timing and integer/FPU crossing.

Dependencies/integration: relies on LLVM TableGen scheduling primitives (`SchedMachineModel`, `ProcResource`, `WriteRes`, `InstRW`, `SchedAlias`, `ReadAdvance`) and on X86-defined scheduling classes such as `WriteALU`, `WriteVecALU`, `WriteFAdd`, etc. This file is consumed by the X86 backend when targeting `znver2`.

Risks: the model explicitly declares itself incomplete, so uncovered instructions fall back to less precise heuristics. Many instructions are bucketed as `WriteMicrocoded` with synthetic latency 100, and AVX-512/ZMM classes are mostly marked unsupported. Regex-based `InstRW` overrides are dense and easy to desynchronize from opcode naming.

Study notes: the file has three layers worth tracking separately: hardware resources, reusable folded-load helpers, and instruction-specific mappings. The zero/dependency-breaking tables at the end are important because they affect both scheduling and dependency analysis, not just latency tables.

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver3.td`
Purpose: full Zen 3 scheduling model for LLVM X86, covering integer, floating-point, and load-store pipelines with more explicit structure than the Zen 2 file.

Important symbols/configuration: `Znver3Model` raises dispatch to `IssueWidth = 6`, sets `MicroOpBufferSize = 256`, `LoopMicroOpBufferSize = 96`, `LoadLatency = 4`, `VecLoadLatency = 7`, `StoreLatency = 1`, `MispredictPenalty = 13`, and `CompleteModel = 1`. The model separates integer resources (`Zn3ALU*`, `Zn3BRU*`, `Zn3AGU*`), FP resources (`Zn3FP*`, `Zn3FP45`), and LSU resources (`Zn3LSU`, `Zn3Load`, `Zn3Store`). Helper multiclasses `__zn3WriteRes*` and `Zn3WriteRes*Pair` standardize resource accounting, including folded loads via `Zn3Load`/`Zn3FPLd01`. PRFs (`Zn3IntegerPRF`, `Zn3FpPRF`) model move elimination limits. `IsOptimizableRegisterMove` and zero-idiom `SchedWriteVariant`s encode zero-cycle moves/dependency breaking.

Dependencies/integration: depends on the same X86 scheduling class universe as Zen 2, but also on more advanced scheduler predicates such as `MCSchedPredicate`, `ZeroIdiomPredicate`, `CheckSameRegOperand`, and LEA-shape predicates. It is the backend’s scheduling source for `znver3`.

Risks: several entries are still marked `FIXME` or documented as not measured by `llvm-exegesis`; scheduler groupings collapse hardware schedulers into larger `ProcResGroup`s, which is practical but not perfectly structural. AVX-512/ZMM write classes are still mostly unsupported here, so this file is clearly pre-Zen4 in vector-width coverage.

Study notes: compared to Zen 2, the important architectural shift is explicit modeling of LSU queues and move-elimination behavior. The zero-cycle move and zero-idiom sections are especially relevant when studying why some register copies disappear from the scheduler’s view.

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver4.td`
Purpose: Zen 4 scheduling model, extending the Zen 3 structure to larger queues/register files and AVX-512/ZMM/opmask coverage.

Important symbols/configuration: `Znver4Model` keeps `IssueWidth = 6` but increases `MicroOpBufferSize = 320`, `LoopMicroOpBufferSize = 108`, `HighLatency = 13`, and `CompleteModel = 1`. `Zn4RCU` retires up to 9 macro-ops/cycle. Integer-side resources mirror Zen 3 with larger `Zn4IntegerPRF = 224`; FP-side resources add a 512-bit vector PRF (`Zn4FpPRF` over `VR64/128/256/512`) and ZMM-aware helper classes (`Zn4WriteResZMM`, `Zn4WriteResZMMPair`). New groups such as `Zn4FPOpMask01`/`Zn4FPOpMask4` and many regex-based `InstRW` blocks cover AVX-512 families like opmask moves, `VFIXUPIMM`, `VRANGE`, `SCALE/REDUCE`, BF16 dot-product, conflict/test/permute instructions, and ZMM zero idioms.

Dependencies/integration: structurally follows the Zen 3 file, so it plugs into the same X86 scheduling infrastructure. The added ZMM write classes and opmask-specific `InstRW` rules are the main integration difference for EVEX/AVX-512-capable subtargets.

Risks: the file is much more regex-heavy, so instruction-name drift is a maintenance hazard. There is at least one visible wiring risk: `Zn4WriteVZeroIdiomALUZ` is defined, but the following `InstRW` uses `Zn4WriteVZeroIdiomALUY`, which looks like a likely ZMM scheduling typo. Some ZMM moves also reuse non-ZMM helper classes, which reduces width-specific clarity even if behavior is intentionally zero-latency.

Study notes: read this as “Zen 3 plus AVX-512.” The most useful anchors are the new ZMM helper classes, opmask resource groups, and the AVX-512 regex blocks near the bottom; those are where Zen 4 diverges most from Zen 3.

## `sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.cpp`
Purpose: X86-specific `SelectionDAGTargetInfo` implementation, mainly for custom node naming/verification and custom lowering of `memset`/`memcpy` to `REP STOS`/`REP MOVS`.

Important symbols/configuration: hidden flag `x86-use-fsrm-for-memcpy` can force FSRM-based `REP MOVSB` lowering when the subtarget supports it. `getTargetNodeName` and `isTargetMemoryOpcode` manually cover X86ISD nodes not generated from `.td` files. `verifyTargetNode` whitelists a handful of known shape mismatches before delegating to generic verification. The lowering helpers are:
- `getOptimalRepType`: picks `i8/i16/i32/i64` from alignment and mode.
- `emitRepstos` / `emitRepmovs`: materialize copies to `AX/CX/DI` or `CX/DI/SI` and create `X86ISD::REP_STOS` / `X86ISD::REP_MOVS`.
- `emitConstantSizeRepstos` / `emitConstantSizeRepmov`: choose inline REP lowering or bail out to generic lowering based on size, alignment, `hasMinSize`, ERMSB/FSRM, and tail-byte leftovers.

Dependencies/integration: uses `X86Subtarget`, `X86RegisterInfo`, `MachineFrameInfo`, `SelectionDAG`, `TargetLowering`, and generated `X86GenSDNodeInfo`. These hooks are called during SelectionDAG lowering of memory intrinsics.

Risks: custom lowering is intentionally conservative. Non-constant sizes generally fall back, except the FSRM fast path. Segment-relative address spaces (`>= 256`), reserved `EDI` on 32-bit targets, or possible base-register conflicts all disable REP-based lowering. The fallback logic is correct-looking but easy to miss when studying performance changes because many cases silently return empty `SDValue()`.

Study notes: the key decision points are alignment, inline-size threshold, and subtarget features (`hasERMSB`, `hasFSRM`). The code also shows how SelectionDAG chains/glue are used to model physical-register setup for REP instructions.

## `sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.h`
Purpose: declares X86-specific SelectionDAG target hooks and the X86-specific SDNode opcode range.

Important symbols/configuration: `X86ISD::NodeType` extends the generated opcode set with nodes such as `POP_FROM_X87_REG`, `GlobalBaseReg`, `PCMPISTR`, `PCMPESTR`, `LCMPXCHG16_SAVE_RBX_DAG`, `MGATHER`, `MSCATTER`, and Key Locker nodes. `FIRST_MEMORY_OPCODE`/`LAST_MEMORY_OPCODE` delimit the opcodes that should be treated as target memory operations. `X86SelectionDAGInfo` overrides `getTargetNodeName`, `isTargetMemoryOpcode`, `verifyTargetNode`, `EmitTargetCodeForMemset`, and `EmitTargetCodeForMemcpy`.

Dependencies/integration: includes `SelectionDAGTargetInfo.h` and generated `X86GenSDNodeInfo.inc`. The enum and hooks are the interface consumed by the `.cpp` implementation and the broader X86 SelectionDAG pipeline.

Risks: the manually maintained opcode range and manual-name list must stay synchronized with the implementation. Adding new custom X86ISD nodes requires touching both the enum and the `.cpp` switch/range logic.

Study notes: this header is small but semantically important because it defines which X86-specific DAG nodes exist outside generated `.td` coverage, and which ones participate in memory-opcode handling.

## `sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.cpp`
Purpose: decodes IR constant-pool vectors into shuffle masks for X86 shuffle/permute instructions when the mask is stored as a constant rather than an immediate.

Important symbols/configuration: `extractConstantMask` is the core utility. It accepts vector constants whose element type does not match the desired mask element width, repacks bits with `APInt`, tracks per-element undef via `UndefElts`, and returns raw mask elements. The decode entry points are:
- `DecodePSHUFBMask`: byte-wise decode; high bit means zero, low nibble selects within a 16-byte lane.
- `DecodeVPERMILPMask`: per-lane 32/64-bit element decode.
- `DecodeVPERMIL2PMask`: decodes selector bits, cross-source choice, and `M2Z` zeroing behavior.
- `DecodeVPPERMMask`: only accepts “plain source byte” and zero-fill forms; other VPPERM operations clear the mask to signal unsupported semantics.

Dependencies/integration: depends on `APInt`, LLVM IR `Constant`/`ConstantInt`/`UndefValue`, `FixedVectorType`, and sentinel values from `MCTargetDesc/X86ShuffleDecode.h`. These helpers are used by X86 shuffle analysis and matching code that wants semantic shuffle masks from constant-pool data.

Risks: failure is signaled implicitly by returning early or clearing `ShuffleMask`, so callers must treat an empty/unchanged mask as “decode failed.” `getZExtValue()` assumes decoded elements fit in 64 bits, which is consistent with the currently decoded mask element widths but is a hard boundary.

Study notes: the most useful thing to understand is lane locality. `DecodePSHUFBMask` and `DecodeVPERMIL*` do not decode absolute indices globally; they preserve instruction-specific lane semantics, which is exactly what later shuffle-combining code needs.

## `sources/llvm-project/llvm/lib/Target/X86/X86ShuffleDecodeConstantPool.h`
Purpose: local header declaring constant-pool shuffle decoding helpers for the X86 target.

Important symbols/configuration: declares `DecodePSHUFBMask`, `DecodeVPERMILPMask`, `DecodeVPERMIL2PMask`, and `DecodeVPPERMMask`, all writing decoded indices/sentinels into `SmallVectorImpl<int> &ShuffleMask`.

Dependencies/integration: only forward-declares `Constant` and `SmallVectorImpl`, keeping the interface lightweight. It pairs directly with `X86ShuffleDecodeConstantPool.cpp`.

Risks: the API contract is minimal; there is no explicit status return, so decode failure behavior is by convention through the output vector contents. Callers need to know that from the implementation.

Study notes: this header is effectively an internal utility surface for shuffle recognition from constant-pool masks, not a general-purpose IR shuffle API.

## `sources/llvm-project/llvm/lib/Target/X86/X86SpeculativeExecutionSideEffectSuppression.cpp`
Purpose: machine-function pass implementing X86 speculative-execution side-effect suppression by inserting `LFENCE` instructions before sensitive memory operations and/or branch terminator groups.

Important symbols/configuration: hidden flags control behavior:
- `x86-seses-enable-without-lvi-cfi`
- `x86-seses-one-lfence-per-bb`
- `x86-seses-only-lfence-non-const`
- `x86-seses-omit-branch-lfences`
`hasConstantAddressingMode` treats any used register other than `RIP` as non-constant, which intentionally makes JCCs non-constant because they use `EFLAGS`. `runX86SpeculativeExecutionSideEffectSuppression` enables the pass if explicitly requested, if LVI load hardening is active at `-O0`, or if the subtarget feature is enabled. It tracks `PrevInstIsLFENCE` to avoid duplicates and inserts before the first terminator in a branch group to preserve assumptions made by branch analysis. Both legacy and new-pass-manager wrappers are provided.

Dependencies/integration: uses `X86InstrInfo`, `X86Subtarget`, `MachineFunctionPass`, `MachineInstrBuilder`, pass registration macros, and target opt-level/subtarget feature queries. This is a backend mitigation pass, intended to complement `-mlvi-cfi`.

Risks: the pass is intentionally blunt. `mayLoadOrStore()` covers all non-terminator memory ops, so code-size/performance impact can be large. `OneLFENCEPerBasicBlock` is a strong tradeoff knob: once a fence is inserted for a memory op, later branch fencing in the same block may be skipped entirely. The branch “constant addressing” heuristic is register-use based, not semantic-address analysis.

Study notes: the algorithm is simple but subtle around terminators: it discovers the need for a fence while scanning later branches, but inserts before `FirstTerminator` to preserve the “terminators are grouped” invariant expected elsewhere in the X86 backend.
