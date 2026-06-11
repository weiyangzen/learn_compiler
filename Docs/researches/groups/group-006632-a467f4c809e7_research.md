## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeClient.td`
Purpose: concrete TableGen machine model for Skylake client cores. It turns the abstract `Write*`/`Read*` scheduling vocabulary into port usage, latency, uop counts, and special-case instruction mappings used by LLVM’s X86 scheduler and cost heuristics.

Important symbols/configuration:
- `SkylakeClientModel : SchedMachineModel` sets top-level machine facts: `IssueWidth = 6`, `MicroOpBufferSize = 224`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Port topology is explicit: `SKLPort0`..`SKLPort7`, grouped into reusable port sets such as `SKLPort23`, `SKLPort0156`, `SKLPort237`.
- `SKLPortAny` models the 60-entry unified scheduler; `SKRCU` models retire bandwidth.
- `ReadAdvance` entries tie the generic reads from `X86Schedule.td` to concrete load-use timing.
- `multiclass SKLWriteResPair` is the core helper: it emits register and folded-load variants, automatically adding `SKLPort23`, extra latency, and extra uops for memory forms.
- Large `defm : ...` blocks bind abstract writes like `WriteALU`, `WriteFAdd`, `WriteVecALU`, `WriteCvt*`, `WriteDiv*`, `WriteJump`, `WriteStore`, etc. to Skylake-client resources.
- `InstRW`/`SchedAlias` groups cover residual opcodes and regex families not handled cleanly by the generic `Write*` families.
- Zero-idiom handling is explicit via `SKLWriteZeroLatency`, `SKLWriteZeroIdiom`, `SKLWriteFZeroIdiom`, `SKLWriteVZeroIdiom*`, plus `IsZeroIdiomFunction`.
- Predicate-based variants refine special cases: `SKLCMOVA_CMOVBErr`, `SKLSETA_SETBErr`.

Dependencies:
- Relies heavily on the generic schedule symbols from `X86Schedule.td`: `WriteALU`, `WriteFAdd*`, `WriteVec*`, `ReadAfterLd`, `ReadAfterVec*Ld`, `WriteRMW`, etc.
- Uses LLVM TableGen scheduling constructs: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `RetireControlUnit`, `WriteRes`, `ReadAdvance`, `SchedWriteVariant`, `MCSchedPredicate`, `InstRW`, `SchedAlias`.
- References many X86 opcode names and regex families directly; those bindings are part of the backend’s instruction descriptions.

Integration role:
- This is the client-Skylake specialization plugged in by `let SchedModel = SkylakeClientModel in { ... }`.
- It is the implementation layer between generic X86 scheduling abstractions and instruction selection/post-RA scheduling behavior for SKL client targets.
- It also documents which features are intentionally not modeled: many `*Z` forms are marked unsupported, matching the client focus.

Risks:
- `CompleteModel = 0` means unrecognized opcodes fall back to defaults, so coverage gaps silently degrade precision rather than fail.
- There is an explicit `TODO` questioning divider modeling (`SKLDivider` usage), so some divide scheduling may be approximate/inconsistent.
- Many comments admit simplifications: all x86 instructions start from a one-uop model, fused uops are not retired exactly, and store latency is ignored.
- Client-only coverage is visible in the many `X86WriteResPairUnsupported<...Z>` entries; reusing this file for AVX-512-capable parts would be wrong.

Study notes:
- The file is easiest to read in layers: machine constants, port definitions, helper multiclass, major op families, then `InstRW` cleanup groups.
- Compare `SKLWriteResPair` with the generic `X86SchedWritePair` in `X86Schedule.td`; the former is where folded-load policy becomes concrete.
- The zero-idiom section is important because it models dependency breaking, not just latency.
- The dense `SKLWriteResGroup*` section is effectively the exception table for instructions that do not fit the broad write families.

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeServer.td`
Purpose: concrete TableGen machine model for Skylake server cores. It follows the same overall structure as the client model, but extends scheduling coverage for AVX-512/EVEX instructions, mask registers, gathers/scatters, and ZMM-width operations.

Important symbols/configuration:
- `SkylakeServerModel : SchedMachineModel` uses the same visible top-level machine constants as client: `IssueWidth = 6`, `MicroOpBufferSize = 224`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Ports/resources mirror the client model with `SKXPort0`..`SKXPort7`, plus grouped resources like `SKXPort23`, `SKXPort015`, `SKXPort0156`.
- `SKXPortAny` and `SKXRCU` model the unified scheduler and retire unit.
- `ReadAdvance` bindings are the same visible load/bypass setup as client.
- `multiclass SKXWriteResPair` is the server analogue of the client helper, emitting register and folded-load write resources.
- Unlike the client file, many `Write*Z` forms are implemented rather than unsupported: `WriteFMoveZ`, `WriteFAddZ`, `WriteVecALUZ`, `WriteVecMoveZ`, `WriteCvt*Z`, `WriteFDivZ`, `WriteFSqrtZ`, etc.
- AVX-512-specific scheduling appears throughout `InstRW` groups: `K*` mask ops, EVEX gather/scatter (`SKXWriteGatherEVEX*`, `VSCATTER*`, `VPGATHER*`), conflict detection (`VPCONFLICT*`), compress/expand, mask moves, and ZMM-width conversions.
- Zero-idiom handling is extended to ZMM/EVEX forms via `SKXWriteFZeroIdiomZ`, `SKXWriteVZeroIdiomLogicZ`, and larger `IsZeroIdiomFunction` coverage.
- Predicate-based CMOV/SETCC special cases remain, using `SKXCMOVA_CMOVBErr` and `SKXSETA_SETBErr`.

Dependencies:
- Builds on the abstract `Write*`/`Read*` definitions from `X86Schedule.td`.
- Uses the same TableGen scheduling primitives as the client file.
- Depends on X86 instruction records for both legacy/SSE/AVX and EVEX/AVX-512 opcode families.

Integration role:
- Server-Skylake scheduling backend plugged in via `let SchedModel = SkylakeServerModel in { ... }`.
- Supplies a richer concrete model than the client version, especially for 512-bit/vector-mask instructions and scattered memory ops.
- It is the visible bridge from generic X86 scheduling abstractions to SKX-specific latency/uop/resource behavior.

Risks:
- `CompleteModel = 0` again permits silent fallback for unmapped opcodes.
- The file contains visible approximations and TODO-like caveats, e.g. comments around divider usage and `WritePSADBWZ` saying 512-bit ops likely need stricter port joining than modeled.
- Some timings are annotated as rough ranges in comments rather than exact derivations.
- The file is very large and regex-heavy; maintenance risk is high because opcode-family coverage is easy to drift out of sync with instruction definitions.

Study notes:
- The fastest way to understand the delta from client is to scan for implemented `*Z` resources and EVEX-only `InstRW` groups.
- `SKXWriteGatherEVEX*` and `VSCATTER*` groups are the clearest examples of server-only modeling breadth.
- Mask register ops (`KAND*`, `KMOV*`, `KTEST*`, `KORTEST*`) are first-class citizens here, which is a good signal that this file is the AVX-512-capable counterpart.
- The structure still mirrors the client file closely, so side-by-side comparison is practical when studying differences.

## `sources/llvm-project/llvm/lib/Target/X86/X86Schedule.td`
Purpose: shared X86 scheduling vocabulary and helper infrastructure. This file does not model any concrete CPU; it defines the abstract `SchedRead`/`SchedWrite` symbols, wrapper classes, folded-load conventions, vector-width families, and generic fallback models that target-specific files instantiate.

Important symbols/configuration:
- Read markers:
  - `ReadAfterLd`, `ReadAfterVecLd`, `ReadAfterVecXLd`, `ReadAfterVecYLd` mark operands whose true readiness is delayed by folded loads.
  - `ReadInt2Fpu` marks integer-to-vector bypass behavior.
- Write helpers:
  - `WriteRMW` represents the store part of folded read-modify-write operations.
  - `multiclass X86WriteRes` is the generic helper for emitting a `WriteRes` with ports/latency/uops.
  - `class X86FoldableSchedWrite` and `multiclass X86SchedWritePair` define the paired register/folded-load scheduling scheme used across the backend.
  - `X86WriteResUnsupported` and `X86WriteResPairUnsupported` let per-CPU models explicitly mark unsupported forms.
- Structural wrappers:
  - `X86SchedWriteWidths`, `X86SchedWriteSizes` group scalar/XMM/YMM/ZMM or PH/PS/PD variants.
  - `X86SchedWriteMoveLS*` and `X86SchedWriteMaskMove*` bundle move/load/store and masked load/store families.
- The bulk of the file declares abstract scheduling names: `WriteALU`, `WriteIMul*`, `WriteFAdd*`, `WriteVecALU*`, `WriteCvt*`, `WriteAES*`, `WriteFence`, `WriteSystem`, `WriteMicrocoded`, etc.
- Wrapper definitions near the end, such as `SchedWriteFAdd`, `SchedWriteVecALU`, `SchedWriteCvtPS2DQ`, convert the raw `Write*` symbols into width/size-indexable bundles that other instruction definitions can consume.
- Generic fallback models:
  - `GenericX86Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 32`, `LoadLatency = 4`, `HighLatency = 10`, `PostRAScheduler = 0`, `CompleteModel = 0`.
  - `GenericModel` and `GenericPostRAModel` instantiate that baseline.

Dependencies:
- This file depends only on TableGen scheduling primitives and the existence of downstream X86 instruction definitions that will reference these abstract names.
- The processor-specific files depend directly on this file; it is the shared contract they fill in.

Integration role:
- It is the central ABI between X86 instruction descriptions and concrete CPU schedule models.
- Per-CPU files such as the Skylake client/server models consume these abstract `Write*` families and assign real resources.
- Instruction definitions can stay relatively architecture-generic by referring to wrappers like `SchedWriteFAdd` or `SchedWriteVecMoveLS` rather than hardcoding per-core details.

Risks:
- Several abstractions deliberately collapse distinctions: many ZMM forms reuse `ReadAfterVecYLd`, and some ZMM move/store wrappers reuse YMM load/store writes, so width-specific behavior is partly approximated.
- Comments explicitly note known simplifications, e.g. `HighLatency=10` is optimistic and PH currently reuses PS scheduling.
- Because the file is a shared contract, changing a `Write*` declaration or wrapper can ripple widely across CPU models and instruction patterns.

Study notes:
- Read this file before any per-CPU schedule file; it defines the naming system those files implement.
- The most important concept is the folded-load pair: `NAME` plus `NAMELd`, carried by `X86FoldableSchedWrite`.
- The width/size wrapper classes are what make later files readable; they reduce repeated instruction scheduling logic across scalar/XMM/YMM/ZMM and PH/PS/PD dimensions.
- `GenericX86Model` is a fallback, not a performance-tuned target model.
