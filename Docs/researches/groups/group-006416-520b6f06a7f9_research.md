## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV1.td`
Purpose: defines the complete LLVM `SchedMachineModel` for Arm Neoverse V1 in the AArch64 backend. It encodes issue width, ROB/load/mispredict parameters, execution resources, forwarding rules, and per-instruction scheduling bindings via `InstRW`, `SchedAlias`, `SchedWriteRes`, and `SchedReadAdvance`.

Important symbols/configuration:
- `NeoverseV1Model`: `IssueWidth = 8`, `MicroOpBufferSize = 256`, `LoadLatency = 4`, `MispredictPenalty = 11`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`.
- `UnsupportedFeatures`: concatenates `SVE2Unsupported.F`, `SMEUnsupported.F`, and feature predicates such as `HasMTE`, `HasCPA`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource graph: branch (`V1UnitB`), integer single-cycle/multicycle (`V1UnitS`, `V1UnitM0`, `V1UnitM1`), load/store (`V1UnitL01`, `V1UnitL2`, `V1UnitD`), FP/ASIMD (`V1UnitV0..V1UnitV3`), flags (`V1UnitFlg`), plus grouped resources like `V1UnitI`, `V1UnitL`, `V1UnitV01`, `V1UnitV02`, `V1UnitV13`.
- Large library of generic write types (`V1Write_*`) parameterized by latency, uop count, and sometimes `ReleaseAtCycles`; these are reused across scalar, ASIMD, crypto, and SVE instruction families.
- Forwarding-specific defs such as `V1Wr_IM`, `V1Wr_FMA`, `V1Wr_VDOT`, `V1Wr_ZFMA`, `V1Wr_ZBFMMA` and matching `V1Rd_*` read advances model producer-consumer shortcuts.

Dependencies:
- Relies on LLVM TableGen scheduling infrastructure: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `ReadAdvance`, `WriteRes`, `SchedWriteRes`, `SchedWriteVariant`, `SchedReadAdvance`, `InstRW`, `SchedAlias`.
- Depends on external AArch64 scheduling predicates and write/read classes visible only by name here, e.g. `ReadI`, `WriteBr`, `WriteFMul`, `NoSchedPred`, `NeoverseZeroMove`, `IsCheapLSL`, `IsRORImmIdiomPred`, `NeoverseMULIdiomPred`.

Integration role:
- This file is the Neoverse V1 microarchitecture-specific scheduling layer that maps AArch64 opcodes/regex groups onto backend cost/resource models.
- It affects machine scheduling, hazard modeling, latency estimation, and tools that consume LLVM scheduling metadata.

Risks:
- Heavy use of `instregex` makes coverage and naming drift easy to miss when new opcodes are added or renamed.
- Several comments say values are empirical or copied from other cores; those are maintenance hotspots if silicon behavior or LLVM expectations change.
- Long `SchedWriteRes` matrices for SVE/ASIMD loads/stores are easy to mis-specify, especially `NumMicroOps` and `ReleaseAtCycles`.
- Unsupported feature gating is centralized here; feature-set evolution can silently invalidate the model.

Study notes:
- The file is structured by instruction family: scalar integer, FP, ASIMD, crypto, SVE predicate/integer/FP/BF16/load/store.
- For understanding behavior, first read `NeoverseV1Model`, then resource defs/groups, then generic `V1Write_*`, then forwarding defs, then opcode bindings.
- V1 models many special cases with predicate-controlled variants like `V1Write_0or1c_1I`, `V1WriteISReg`, and `V1WriteExtr`; these are the key places where operand form changes latency.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedNeoverseV2.td`
Purpose: defines the LLVM scheduling model for Arm Neoverse V2, again as a full AArch64 backend TableGen schedule description. Compared with V1, it uses a different pipeline/resource decomposition and more predicate-controlled variants, especially for SVE-heavy behavior.

Important symbols/configuration:
- `NeoverseV2Model`: `IssueWidth = 6`, `MicroOpBufferSize = 320`, `LoadLatency = 4`, `MispredictPenalty = 10`, `LoopMicroOpBufferSize = 16`, `CompleteModel = 1`.
- `UnsupportedFeatures`: `SMEUnsupported.F` plus predicates like `HasSVE2p1`, `HasSVEB16B16`, `HasCPA`, `HasCSSC`, `HasMOPS`, `HasMOPS_GO`.
- Resource model is more granular: four single-cycle integer pipes (`V2UnitS0..S3`), two mixed integer multicycle pipes (`V2UnitM0/M1`), four FP/ASIMD pipes (`V2UnitV0..V3`), load/store/data/flags, plus groups such as `V2UnitR`, `V2UnitF`, `V2UnitI`, `V2UnitV23`.
- Generic write library (`V2Write_*`) is extensive and often encodes explicit `NumMicroOps` and `ReleaseAtCycles`; V2 also introduces a dedicated “long resource cycles” block (`V2Write_*rc`) for divide/sqrt style occupancy modeling.
- Predicate-driven write variants are richer than V1: `V2Write_ArithI`, `V2Write_Logical`, `V2Write_LdrHQ`, `V2Write_StrHQ`, `V2Write_2or3c_1M`, `V2Write_IncDec`, etc.
- Forwarding defs cover scalar, ASIMD, SVE, BF16, complex arithmetic, and matrix ops: `V2Wr_IMUL`, `V2Wr_VMAH`, `V2Wr_ZCMABHS`, `V2Wr_ZMASQ*`, `V2Wr_ZBFMMA`, with paired `V2Rd_*`.

Dependencies:
- Same LLVM TableGen scheduling primitives as V1.
- Depends on external scheduler predicates/classes by name, including `IsCheapLSL`, `NeoverseHQForm`, `NeoversePdIsPg`, `NeoverseCheapIncDec`, `IsReg3ZeroPred`, `WriteFMul`, `ReadIM`, `WriteBr`, etc.

Integration role:
- Supplies the backend’s Neoverse V2-specific scheduler costs and resource usage for scalar AArch64, ASIMD, crypto, MTE/tag ops, and extensive SVE/SVE2-style instruction groups visible in this file.
- This is the architecture tuning layer LLVM uses when targeting Neoverse V2 for scheduling and analysis.

Risks:
- The file contains multiple “NOTE/FIXME/not specified in the SOG” comments; those are explicit uncertainty points.
- Many V2 decisions hinge on subtle predicates (`PdIsPg`, HQ form, zero-move, cheap inc/dec); wrong predicate wiring elsewhere would distort timing here.
- Regex-driven instruction grouping remains a maintenance risk, especially with the wider SVE opcode surface.
- Release-cycle modeling is more detailed than V1, which improves fidelity but also increases the chance of stale or inconsistent occupancy data.

Study notes:
- Read in this order: machine model, resource units/groups, generic write types, predicate variants, forwarding defs, long-resource-cycle defs, then instruction-family bindings.
- V2 emphasizes SVE/SVE crypto and structured load/store throughput modeling much more explicitly than scalar-only areas.
- The main conceptual difference from V1 is not just latencies, but the finer-grained port taxonomy and heavier use of variant scheduling forms to model operand/form-sensitive behavior.
