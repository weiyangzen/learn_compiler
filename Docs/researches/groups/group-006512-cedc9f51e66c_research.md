## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.cpp`
Purpose: main Hexagon backend implementation of `TargetInstrInfo`. It centralizes machine-instruction semantics used after instruction selection: branch analysis/insertion, stack-slot load/store detection, post-RA pseudo expansion, packetization/scheduling hooks, predication, duplex/compound instruction support, offset/extension rules, and HVX/QFP-specific helpers.

Important symbols/configuration:
- Hidden CLI toggles materially change behavior: `ScheduleInlineAsm`, `EnableBranchPrediction`, `DisableNVSchedule`, `EnableTimingClassLatency`, `EnableALUForwarding`, `EnableACCForwarding`, `BranchRelaxAsmLarge`, `UseDFAHazardRec`.
- Hardcoded encoding/range constants (`Hexagon_MEM*`, `Hexagon_ADDI_*`) drive `isValidOffset`.
- `HexagonPipelinerLoopInfo` adapts Hexagon hardware loops (`J2_loop*`, `ENDLOOP*`) to LLVM’s software pipeliner.
- `expandPostRAPseudo` is a major lowering hub for pseudos: copies, alignment, HVX spill/load/store pseudos, predicate constants, vector select/mul pseudos, crash pseudo, tailcall/jmpret pseudos, circular addressing pseudos.
- `getDuplexCandidateGroup`, `getCompoundCandidateGroup`, `getDuplexOpcode`, `getCompoundOpcode` encode TinyCore/duplex/compound pairing legality.
- QFP/HVX typing helpers at the end (`HexagonII::getRegTypeInfo`, `usesQF*`, `isQFP*`) classify qf16/qf32 vector ops.

Dependencies:
- Generated target metadata is foundational: `HexagonGenInstrInfo.inc`, `HexagonGenDFAPacketizer.inc`, `HexagonDepTimingClasses.h`.
- Relies on `HexagonRegisterInfo`, `HexagonSubtarget`, `HexagonHazardRecognizer`, LLVM machine IR classes, itineraries, packetizer, liveness helpers.
- Many legality queries are driven by TSFlags encoded in generated instruction descriptions (`PredicatedPos`, `AddrModePos`, `ExtendedPos`, etc.).

Integration role:
- Sits between generic LLVM codegen passes and Hexagon instruction encodings. Generic passes call its overrides for CFG edits, if-conversion, pipelining, bundling, latency, alias shortcuts, stack spills, and pseudo lowering.
- Implements Hexagon-specific packetization/scheduling semantics: DFA hazard recognizer, bundle legality, new-value store scheduling, `.cur`/`.new` promotion support, branch prediction reversal.
- Provides helpers consumed by Hexagon-only passes for liveness-sensitive transformations, duplex translation, memory access reasoning, and instruction sizing.

Risks:
- Several routines are intentionally conservative or partial: `SubsumesPredicate` is stubbed false, `analyzeBranch` only handles limited shapes, many assertions assume known operand layouts/opcode classes.
- Heavy dependence on exact operand positions and TSFlag encoding means generated-instruction changes can silently break logic.
- `expandPostRAPseudo` contains many architecture/version-sensitive rewrites; HVX split-load/store and subregister kill handling are easy regression points.
- Some comments document known semantic mismatches, especially floating-point USR behavior and predicated defs/liveness assumptions.
- `getInstrLatency` delegates to `getInstrTimingClassLatency`, and that helper falls back by calling `getInstrLatency` when `ItinData == nullptr`, which looks recursion-prone if ever reached with null itineraries.

Study notes:
- Best read in clusters: CFG/branch routines, spill/load-store handling, pseudo expansion, scheduling/latency, opcode classification helpers.
- Many “policy” methods are thin wrappers over TSFlags; understanding Hexagon TableGen metadata is necessary to trust predicates like `isPredicated`, `isNewValueStore`, `getAddrMode`, `getMemAccessSize`.
- The HVX sections show how wide register classes are represented as subregister pairs and why liveness helpers (`getLiveInRegsAt`, `getLiveOutRegsAt`) are needed for correct undef/kill flags.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.h`
Purpose: declaration surface for Hexagon’s `TargetInstrInfo` specialization. It exposes both LLVM override points and a large Hexagon-private query/manipulation API used by backend passes.

Important symbols/configuration:
- Stores `const HexagonRegisterInfo RegInfo` and `const HexagonSubtarget &Subtarget`, so most behavior is subtarget-sensitive.
- `BundleAttribute::memShufDisabledMask` is the only explicit local bundle metadata bit exposed here.
- Public API is large and grouped into:
  - LLVM overrides: branch handling, if-conversion profitability, spill/reload, pseudo expansion, predication, scheduling, hazard recognizer, latency, alias shortcuts, serialization of operand flags.
  - Hexagon-specific classifiers and transformers: `.new`/`.cur`, duplex/compound, offset validation, timing classes, bundle flags, duplex translation, QFP classification, addressing-mode conversions.

Dependencies:
- Includes `HexagonBaseInfo.h`, `HexagonRegisterInfo.h`, generated `HexagonGenInstrInfo.inc`, and LLVM machine-codegen headers.
- Forward-declares most heavyweight LLVM classes to keep header load smaller.

Integration role:
- This is the contract used by the rest of the Hexagon backend. Other passes can ask instruction-level questions without duplicating TSFlag decoding or opcode tables.
- The override list shows where Hexagon diverges from generic LLVM behavior: packetization-aware scheduling, hardware loop modeling, predicated forms, stack slot patterns, and MIR target-flag serialization.

Risks:
- API breadth is high; many methods are tightly coupled to exact opcode families and generated helpers. Refactors in TableGen or register classes can invalidate call sites indirectly.
- Some methods expose low-level backend concepts without stronger type wrappers (`short` opcode converters, raw `unsigned` TSFlag-derived properties), which makes misuse easier.
- Several helpers return “best effort” or policy choices rather than formal proofs, so downstream users must understand their conservatism.

Study notes:
- The header is a useful index for the `.cpp`: scan declarations to map the backend’s concerns before reading implementations.
- The naming convention is consistent: `is*` for classifiers, `get*Op*` for opcode rewrites, `changeAddrMode_*` for opcode-family transforms, `translateInstrsForDup` for TinyCore duplex lowering.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonIntrinsics.td`
Purpose: hand-written TableGen intrinsic-to-instruction selection patterns for Hexagon. It fills gaps not covered by autogenerated intrinsic mappings and encodes operand rewrites, immediate transforms, and HVX-specific pattern families.

Important symbols/configuration:
- Reusable pattern classes: `T_R_pat`, `T_RR_pat`, `T_RP_pat`, `T_stb_pat`, `T_stc_pat`, plus HVX multiclasses like `MaskedStore`, `T_VI_pat`, `T_VVI_pat`, `T_pRI_pat`, `T_pRIV_pat`.
- Custom immediate transforms: `ImmExt64`, `SDEC2`, `SDEC3`, `SUB_64_VAL`, `SUB_128_VAL`; these adapt builtin signatures or “goodsyntax” immediates to hardware encoding requirements.
- `AddedComplexity` is used to bias selection toward canonical zero-immediate folds like `asr(...,0) -> A2_tfr`.
- `Requires<[UseHVX]>`, `UseHVXV60/V62/V65`, `UseHVX64B/128B` gate patterns by subtarget/vector width.

Dependencies:
- Depends on instruction defs (`InstHexagon`, opcodes like `A2_add`, `V6_vS32b_qpred_ai`) and intrinsic defs (`int_hexagon_*`) from the broader Hexagon TableGen ecosystem.
- Includes `HexagonDepMapAsm2Intrin.td`, so this file is only part of the intrinsic mapping set.

Integration role:
- Feeds SelectionDAG instruction selection. These patterns determine how frontend/IR intrinsics or builtin-like nodes become real Hexagon machine ops, especially for nontrivial operand ordering and pseudo “goodsyntax” interfaces.
- HVX sections provide width-polymorphic mappings by duplicating patterns for default and `_128B` intrinsic names.
- Several patterns intentionally map high-level operations to assembler aliases or compare/predicate constructions rather than 1:1 opcodes.

Risks:
- Immediate transforms are semantically critical; off-by-one rewrites (`UDEC1`, `SDEC1/2/3`, `SUB_64_VAL`, `SUB_128_VAL`) can silently misencode intrinsics.
- Many patterns rely on exact operand types and naming conventions for paired `_128B` intrinsics.
- Goodsyntax patterns intentionally prefer alternate encodings for zero or adjusted immediates; future autogenerated patterns could conflict if priorities are not kept aligned.
- Predicate-gated HVX load/store patterns are version-sensitive and easy to regress if subtarget feature predicates drift.

Study notes:
- Read this as a declarative ABI layer between C/LLVM intrinsics and target opcodes.
- The multiclasses are the main compression mechanism; understanding one family usually explains many later defs.
- The file is especially useful for tracing why an intrinsic lowers to a seemingly different opcode or reordered operand list.

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.cpp`
Purpose: Hexagon-specific machine-function pass for recomputing physical-register liveness, updating non-entry live-ins, kill/dead flags, and maintaining auxiliary use/def and block-distance data for later Hexagon passes.

Important symbols/configuration:
- `HexagonLiveVariables` is the pass wrapper; `HexagonLiveVariablesImpl` owns the actual data and algorithms.
- Core state:
  - `PhysRegDef` / `PhysRegUse`: per-block last-def/last-use tracking.
  - `MBBUseDefs`: block-level `(Uses-before-defs, Defs-before-uses)`.
  - `MIUseDefs`: instruction-level bitvectors of uses/defs.
  - `MBBLiveOuts`: live-out sets per block.
  - `DistanceMap`: approximate block size in instruction bytes via `QII->getSize`.
- Requires `MachineDominatorTree` and `MachinePostDominatorTree`, though the visible implementation does not directly use them in the shown logic.
- `gatherBlocksDF` computes a depth-first traversal order for iterative liveness propagation.

Dependencies:
- Uses `HexagonInstrInfo` for instruction properties and size, `TargetRegisterInfo` for alias/subreg/superreg walking, and `MachineRegisterInfo` for allocatable/live-in handling.
- Built on LLVM machine CFG and bitvector infrastructure.

Integration role:
- Rebuilds physical-register liveness after Hexagon-specific transformations that generic liveness may not model well, especially with predication, bundles, and packetization.
- `updateLocalLiveness` also reconstructs bundles after temporarily unbundling to refresh kill flags, preserving a `memShufDisabled` bundle bit through `HexagonInstrInfo`.
- Incremental hooks (`incrementalUpdate`, `addNewMBB`, `addNewMI`) support backend passes that move or add instructions/blocks.

Risks:
- Comments explicitly call out incomplete predication handling: predicated defs are mostly treated as “not defs” for some analyses, which is conservative but semantically lossy.
- Physical-register liveness uses dense `BitVector`s sized to all regs and linear scans over reg masks; correctness is favored over efficiency.
- `constructUseDef` resets `MBBLiveOuts` for a block; comments note this can make incremental workflows fragile.
- `incrementalUpdate` is documented as “extremely fragile” and assumes successor usage properties that are not generally guaranteed.
- Bundle rebuilding in `updateLocalLiveness` depends on correct unbundle/rebundle sequencing and on `HexagonInstrInfo::getBundleNoShuf`/`setBundleNoShuf`.

Study notes:
- The pass is about physical register liveness, not SSA virtual-register dataflow.
- Read in order: `constructUseDef` -> `handlePhysRegUse/Def` -> `updateGlobalLiveness` -> `updateLocalLiveness`.
- The code shows how Hexagon compensates for backend features that make generic kill/dead maintenance unreliable, especially bundled instructions and predication.
