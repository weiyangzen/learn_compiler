## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.cpp`
- Purpose: implements Hexagon MC-level packet/instruction utilities: bundle traversal, constant extenders, duplex construction, packet canonicalization, slot/resource queries, predicate/new-value helpers, and bundle flag mutation.
- Important symbols: `Hexagon::PacketIterator` flattens bundles and duplex subinstructions; `canonicalizePacket` runs checker -> compound -> shuffle -> duplex -> padding -> recheck; `isConstExtended` is the main relocation/immediate-extension policy; `slotsConsumed`, `requiresSlot`, `LoopNeedsPadding`, `replaceDuplex`, `predicateInfo` are key integration helpers.
- Dependencies/integration: heavily decodes `MCInstrDesc::TSFlags` via `HexagonII::*` bit positions; depends on `HexagonMCChecker`, `HexagonMCShuffler`, `HexagonMCExpr`, `Hexagon_MC::getArchSubtarget`, and generated opcode/register enums from `HexagonMCTargetDesc`.
- Risks/study notes: many correctness decisions are encoded in flag bits and special opcode lists, so drift with TableGen metadata is high risk; `isConstExtended` mixes symbolic-expression policy, relaxation exclusions, and absolute-value fitting; packet logic assumes bundle operand 0 is flag bits and that duplex/extender instructions occupy bundle entries like normal instructions.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.h`
- Purpose: public declaration layer for Hexagon MC packet/instruction helpers plus bundle flag constants.
- Important symbols/config: bundle flag masks (`innerLoopMask`, `outerLoopMask`, `memReorderDisabledMask`, `noShuffleMask`), `DuplexCandidate`, `PacketIterator`, `PredicateInfo`, and the broad API surface for querying TSFlags-derived properties.
- Dependencies/integration: included by shuffler/target-desc code; exposes ABI-like constants such as `bundleInstructionsOffset` and packet sizing APIs that other Hexagon MC components must agree on.
- Risks/study notes: the header is the contract for many free functions implemented elsewhere (`deriveSubInst`, duplex pairing helpers, `tryCompound`), so understanding call graph requires chasing multiple translation units; spelling error `getDuplexPossibilties` is part of the API and therefore sticky.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.cpp`
- Purpose: MC-facing wrapper around `HexagonShuffler` that copies bundle contents into the shuffler, preserves extenders, and writes shuffled packets back.
- Important symbols: `DisableShuffle` CLI flag; `HexagonMCShuffler::init/copyTo/reshuffleTo`; three `HexagonMCShuffle` overloads for normal shuffle, duplex-attempt shuffle, and incremental insertion with fixup-count constraints.
- Dependencies/integration: consumes `HexagonMCInstrInfo::bundleInstructions/getUnits/hasDuplex/hasImmExt/replaceDuplex`; delegates legality and ordering to `HexagonShuffler`.
- Risks/study notes: duplex path mutates a temporary packet and retries candidates greedily; incremental insertion path contains explicit workaround comments for duplex slot accounting, which signals known model limitations.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCShuffler.h`
- Purpose: declares the MC bundle shuffler wrapper and the exported shuffle entry points.
- Important symbols: two constructors for existing-bundle vs bundle-plus-added-instruction use cases; `copyTo`, `reshuffleTo`, and `HexagonMCShuffle` overloads.
- Dependencies/integration: bridges raw `MCInst` bundles to `HexagonShuffler`; used from packet canonicalization and likely assembler emission paths.
- Risks/study notes: API returns `bool` but semantics differ slightly by overload/call site; consumers need to know whether “false” means disabled, invalid, or “no reshuffle needed”.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.cpp`
- Purpose: central Hexagon MC target registration and subtarget/streamer/instruction-analysis setup.
- Important symbols/config: CLI knobs like `-mno-compound`, `-mno-pairing`, deprecated `-mv*`, `-mhvx`, `-mno-hvx`, `-mhvx-ieee-fp`; `selectHexagonCPU`, `selectHexagonFS`, `completeHVXFeatures`, `GetELFFlags`, `HexagonMCInstrAnalysis`, and streamer classes for asm/ELF.
- Dependencies/integration: wires generated `HexagonGen*` descriptors into LLVM `TargetRegistry`; interacts with ELF flags, attribute emission, MC subtarget creation, and packet pretty-printing via `HexagonMCInstrInfo`.
- Risks/study notes: feature selection is spread across CPU string logic, CLI overrides, and post-creation feature-bit mutation; tiny-core compatibility via `ArchSubtarget` cache is subtle and guarded by a mutex; note the suspicious `"hexagon71t"` string in `createHexagonMCSubtargetInfo` alongside `"hexagonv67t"`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCTargetDesc.h`
- Purpose: shared Hexagon MC constants, forward declarations, generated enum inclusion, and public subtarget/creator APIs.
- Important symbols/config: packet sizing constants (`HEXAGON_PACKET_SIZE`, `HEXAGON_PACKET_INNER_SIZE`, `HEXAGON_PRESHUFFLE_PACKET_SIZE`), ABI constants (`Hexagon_POINTER_SIZE`, `HEXAGON_GOT_SYM_NAME`), exported globals `HexagonDisableCompound/Duplex`, and `Hexagon_MC` helpers.
- Dependencies/integration: included across Hexagon MC code; generated register/instruction/subtarget enums are pulled in here and underpin opcode/register use everywhere else.
- Risks/study notes: these constants are effectively ABI/compiler-contract values; changing them would ripple through packetization, encoders, asm printer, and shuffler logic.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.cpp`
- Purpose: core Hexagon packet legality and slot-allocation engine.
- Important symbols: `HexagonBid`/`HexagonUnitAuction` for slot contention, `HexagonCVIResource` and `checkHVXPipes` for HVX resource validation, `GetPacketSummary`, `restrictStoreLoadOrder`, `restrictBranchOrder`, `restrictPreferSlot3`, `ValidPacketMemoryOps`, and `shuffle`.
- Dependencies/integration: depends on `HexagonMCInstrInfo` for slot masks, types, reserved slots, branch detection, memory classification, and slot requirements; used by MC shuffler and packet canonicalization.
- Risks/study notes: legality is a layered mix of static masks, per-packet restrictions, and post-auction HVX validation; many rules are encoded as special-case opcode/type checks, especially for memory ordering and gathers; diagnostic behavior depends on `ReportErrors` and captured `SMLoc`s.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.h`
- Purpose: declares shuffler data structures for core-slot/HVX-slot modeling and packet reordering.
- Important symbols: `HexagonResource`, `HexagonCVIResource`, `HexagonInstr`, `HexagonShuffler::HexagonPacketSummary`, and utility APIs like `HasInstWith`, `append`, `check`, `shuffle`.
- Dependencies/integration: forms the in-memory representation the MC wrapper populates from `MCInst` bundles; uses packet-size constants from `HexagonMCTargetDesc.h`.
- Risks/study notes: `HexagonPacketSummary` is the main state carrier for legality rules; reading the implementation is necessary to understand what each count/mask means because the header exposes names but not semantics.

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonTargetStreamer.h`
- Purpose: lightweight base target-streamer interface for Hexagon-specific MC streamer hooks.
- Important symbols: overridable hooks for code alignment, sorted common symbols, attribute emission, `emitTargetAttributes`, and `reset`.
- Dependencies/integration: specialized by asm/ELF streamer classes in `HexagonMCTargetDesc.cpp`.
- Risks/study notes: most methods are empty defaults, so behavior depends entirely on subclass usage; header alone does not show `emitTargetAttributes` implementation.

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.cpp`
- Purpose: RDF-based copy propagation over physical-register dataflow graphs.
- Important symbols: `interpretAsCopy` currently recognizes `TargetOpcode::COPY`; `recordCopy`, `updateMap`, `scanBlock`, and `run` build copy/reaching-def maps, then rewrite uses when the source reaching definition matches.
- Dependencies/integration: relies on RDF graph/liveness/register APIs (`DataFlowGraph`, `RegisterRef`, `PhysicalRegisterInfo`), dominator traversal, and machine-instr mutation.
- Risks/study notes: only physical tracked registers of identical minimal reg classes are propagated; tied operands, phi/fixed refs, and differing reaching defs block substitution; debug-only `rdf-cp-limit` can perturb behavior during investigation.

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.h`
- Purpose: declares the RDF copy-propagation utility object.
- Important symbols: `EqualityMap`, `run`, `trace`, overridable `interpretAsCopy`, and private state maps `RDefMap`, `CopyMap`, `Copies`.
- Dependencies/integration: intended for reuse/customization by Hexagon passes operating on RDF graphs.
- Risks/study notes: the extension point is narrow: if a target wants to treat more opcodes as copies, it overrides `interpretAsCopy`.

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.cpp`
- Purpose: RDF-based dead code elimination by computing live ref nodes from observable side effects and then erasing dead refs/instructions.
- Important symbols: `isLiveInstr`, work-queue-based `collect`, `processDef`, `processUse`, and `erase`.
- Dependencies/integration: uses RDF graph plus `Liveness`; mutates both the RDF graph and underlying `MachineInstr` list.
- Risks/study notes: liveness root set is deliberately conservative around stores/calls/returns/ordered-memory/reserved registers/regmasks; `erase` sorts uses before defs to make unlinking safe and fast.

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.h`
- Purpose: declares the RDF dead-code eliminator and its public workflow (`collect` then `erase`).
- Important symbols: `DeadNodes`, `DeadInstrs`, `LiveNodes`, `SetQueue`, `isLiveInstr`.
- Dependencies/integration: designed as a reusable helper for passes that may want to transform some dead instructions before final deletion.
- Risks/study notes: comments explicitly describe a two-phase customization model; consumers should not assume `collect` deletes anything.

## `sources/llvm-project/llvm/lib/Target/Hexagon/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMHexagonInfo` component from `HexagonTargetInfo.cpp`.
- Important config: links against `MC` and `Support`; adds to LLVM component group `Hexagon`.
- Dependencies/integration: this is the minimal target-info layer other Hexagon libraries depend on for target registration.
- Risks/study notes: no generated sources here; build issues would usually be dependency or component wiring problems.

## `sources/llvm-project/llvm/lib/Target/Hexagon/TargetInfo/HexagonTargetInfo.cpp`
- Purpose: defines the singleton `Target` object and registers Hexagon target info with LLVM.
- Important symbols: `getTheHexagonTarget`, `LLVMInitializeHexagonTargetInfo`, `RegisterTarget<Triple::hexagon, true>`.
- Dependencies/integration: foundational registration entry point used before MC/codegen layers can attach.
- Risks/study notes: intentionally tiny; if Hexagon is missing from target registry, this file is the first place to check.

## `sources/llvm-project/llvm/lib/Target/Hexagon/TargetInfo/HexagonTargetInfo.h`
- Purpose: declares the `getTheHexagonTarget` accessor.
- Important symbols: `class Target; Target &getTheHexagonTarget();`
- Dependencies/integration: included by higher Hexagon layers for registration hookups.
- Risks/study notes: no policy here; pure declaration boundary.

## `sources/llvm-project/llvm/lib/Target/Lanai/AsmParser/CMakeLists.txt`
- Purpose: builds `LLVMLanaiAsmParser`.
- Important config: includes parent source/binary dirs, links `CodeGenTypes`, `LanaiDesc`, `LanaiInfo`, `MC`, `MCParser`, `Support`, and depends on `LanaiCommonTableGen`.
- Dependencies/integration: parser depends on generated matcher output from the top-level Lanai TableGen target.
- Risks/study notes: missing/generated-header issues here usually trace back to `LanaiCommonTableGen` not running.

## `sources/llvm-project/llvm/lib/Target/Lanai/AsmParser/LanaiAsmParser.cpp`
- Purpose: full Lanai assembly parser from textual asm into `MCInst`.
- Important symbols: `LanaiAsmParser`, rich `LanaiOperand` union type, `splitMnemonic`, `parseMemoryOperand`, `parseRegister/Immediate/Identifier`, and matcher glue from `LanaiGenAsmMatcher.inc`.
- Dependencies/integration: uses Lanai ALU/condition-code helpers, custom `MCSpecifierExpr` modifiers (`hi/lo`), autogenerated operand parser hooks, and emits to `MCStreamer`.
- Risks/study notes: parsing supports GCC-compatible `%rN` and `rN`; memory syntax handling is complex and encodes semantic checks like base-reg modification hazards; many operand predicates encode relocation/immediate-width rules and directly shape which instruction forms match.

## `sources/llvm-project/llvm/lib/Target/Lanai/CMakeLists.txt`
- Purpose: top-level Lanai target build script and TableGen driver.
- Important config: declares `Lanai` component group; generates matcher/writer/calling-conv/DAG-isel/disassembler/instr/reg/subtarget artifacts; builds `LanaiCodeGen` and adds `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo` subdirs.
- Dependencies/integration: `LanaiCommonTableGen` feeds multiple downstream libraries; `LanaiCodeGen` links parser/disassembler/info/desc plus standard codegen pieces.
- Risks/study notes: this file defines the generated-file surface area, so symbol/source mismatches often originate here.

## `sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/CMakeLists.txt`
- Purpose: builds `LLVMLanaiDisassembler`.
- Important config: links `CodeGenTypes`, `LanaiDesc`, `LanaiInfo`, `MC`, `MCDisassembler`, `Support`.
- Dependencies/integration: consumes generated disassembler tables from top-level TableGen.
- Risks/study notes: thin build wrapper only.

## `sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/LanaiDisassembler.cpp`
- Purpose: Lanai MC disassembler from bytes to `MCInst`.
- Important symbols: `GPRDecoderTable`, operand decoders (`DecodeGPRRegisterClass`, `decodeRiMemoryValue`, `decodeRrMemoryValue`, `decodeSplsValue`, `decodeBranch`, `decodePredicateOperand`), `readInstruction32`, `PostOperandDecodeAdjust`, and generated `LanaiGenDisassemblerTables.inc`.
- Dependencies/integration: big-endian 32-bit instruction read, Lanai ALU pre/post-op encoding fixup, symbolic-operand recovery via `tryAddingSymbolicOperand`.
- Risks/study notes: decode path depends on post-fixup to reconstruct PQ/pre/post semantics not directly emitted by generated tables; branch decode adds `Insn + Address`, so understanding encoded offset convention matters.

## `sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/LanaiDisassembler.h`
- Purpose: declares `LanaiDisassembler`.
- Important symbols: constructor and `getInstruction` override.
- Dependencies/integration: registered from the `.cpp` file with LLVM target registry.
- Risks/study notes: behavior is entirely implementation-side.

## `sources/llvm-project/llvm/lib/Target/Lanai/Lanai.h`
- Purpose: public entry points for major Lanai backend passes and pass initializers.
- Important symbols: creators for ISel DAG, delay-slot filler, memory/SET_FLAG combiners; pass-registration initializers.
- Dependencies/integration: used by target machine/pass pipeline construction.
- Risks/study notes: pass declarations here are the stable surface; implementations are elsewhere.

## `sources/llvm-project/llvm/lib/Target/Lanai/Lanai.td`
- Purpose: top-level TableGen description of the Lanai target.
- Important config: includes schedule/register/calling-conv/instr descriptions, defines `LanaiInstrInfo`, processor models `generic` and `v11`, `LanaiInstPrinter`, and `Target` record `Lanai`.
- Dependencies/integration: source for all generated `LanaiGen*` artifacts named in CMake and included across the backend.
- Risks/study notes: most backend structure is table-driven from included `.td` files; this file is the root to follow when generated enums/matchers matter.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiAluCode.h`
- Purpose: central encoding/decoding helpers for Lanai ALU operator fields, including pre/post increment markers.
- Important symbols: `LPAC::AluCode`, `Lanai_PRE_OP`, `Lanai_POST_OP`, `encodeLanaiAluCode`, `getAluOp`, `isPreOp/isPostOp`, `makePreOp/makePostOp`, `modifiesOp`, and string conversion helpers.
- Dependencies/integration: shared by parser, disassembler, asm printer, and instruction selection.
- Risks/study notes: shift ops are represented as “special” encodings plus distinct logical values, so lowering/printing must respect `getAluOp` rather than raw enum identity.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiAsmPrinter.cpp`
- Purpose: lowers Lanai machine instructions to textual/MC assembly, with custom handling for calls and bundled delay-slot emission.
- Important symbols: `LanaiAsmPrinter`, `printOperand`, `PrintAsmOperand`, `emitCallInstruction`, `customEmitInstruction`, `emitInstruction`, `isBlockOnlyReachableByFallthrough`.
- Dependencies/integration: uses `LanaiMCInstLower`, `LanaiInstPrinter`, target predicate verifier, and emits extra instructions around calls (`RCA` save and stack push) before branch lowering.
- Risks/study notes: call lowering is not a 1:1 print of a machine opcode; it synthesizes multiple MC instructions and rewrites `CALL` to `BT`; bundled delay-slot traversal relies on `isInsideBundle()` semantics from earlier passes.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiCallingConv.td`
- Purpose: TableGen calling-convention definitions for Lanai.
- Important config: `CC_Lanai32`, `CC_Lanai32_Fast`, `RetCC_Lanai32`, and empty callee-saved set `CSR`.
- Dependencies/integration: feeds generated calling-convention lowering and register assignment logic.
- Risks/study notes: only `i32` register passing/returning is explicit here; promotion and stack assignment rules are simple but any ABI changes belong here first.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiCondCode.h`
- Purpose: Lanai conditional-code enum and string/suffix mapping helpers.
- Important symbols: `LPCC::CondCode`, `lanaiCondCodeToString`, `suffixToLanaiCondCode`.
- Dependencies/integration: used by asm parser, printer, and likely instruction definitions.
- Risks/study notes: many aliases share numeric values (`ICC_HI`/`ICC_UGT`, etc.); suffix parsing is ordered so `"t"` is intentionally last.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiDelaySlotFiller.cpp`
- Purpose: machine-function pass that fills Lanai branch/return delay slots with safe instructions or NOPs.
- Important symbols/config: `Filler` pass, statistic `FilledSlots`, CLI knob `-lanai-nop-delay-filler`, `findDelayInstr`, `delayHasHazard`, `insertDefsUses`, RET-specific two-slot handling, and bundling via `MIBundleBuilder`.
- Dependencies/integration: requires no virtual registers; relies on `TargetInstrInfo`, `TargetRegisterInfo`, and instruction descriptors’ `hasDelaySlot`.
- Risks/study notes: hazard model is local and conservative; RET is special-cased based on expected epilogue pattern, so epilogue-generation changes can silently break this assumption.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.cpp`
- Purpose: Lanai frame layout, prologue/epilogue emission, dynamic-allocation pseudo replacement, and callee-save frame object reservation.
- Important symbols: `determineFrameLayout`, `replaceAdjDynAllocPseudo`, `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `determineCalleeSaves`.
- Dependencies/integration: coordinates with `LanaiRegisterInfo`, `LanaiInstrInfo`, delay-slot filler, and fixed stack-slot conventions for saved `RCA`/`FP`.
- Risks/study notes: comments note possible over-allocation; epilogue correctness depends on delay-slot filler moving `RET` relative to restore instructions; `ADJDYNALLOC` lowering depends on precomputed max call frame size.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.h`
- Purpose: declaration of Lanai-specific `TargetFrameLowering`.
- Important symbols/config: stack grows down, 8-byte alignment, forced frame-pointer use via `hasFPImpl()`.
- Dependencies/integration: implementation lives in `.cpp`; used by subtarget/target machine setup.
- Risks/study notes: always returning `true` for frame-pointer use simplifies backend assumptions but constrains optimization.

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiISelDAGToDAG.cpp`
- Purpose: Lanai SelectionDAG-to-DAG instruction selector with custom address-form matching and constant/frame-index handling.
- Important symbols: `LanaiDAGToDAGISel`, `selectAddrSls/Ri/Rr/Spls`, `selectAddrRiSpls`, `SelectInlineAsmMemoryOperand`, `Select`, `selectFrameIndex`, and `LPAC::isdToLanaiAluCode`.
- Dependencies/integration: combines autogenerated `LanaiGenDAGISel.inc` with custom complex patterns for Lanai load/store addressing modes and inline asm memory constraints.
- Risks/study notes: address-form selection encodes immediate-width and relocation-shape policy directly; zero/all-ones constants are materialized as copies from fixed registers to aid coalescing; direct-call and `HI/LO/SMALL` forms are intentionally excluded from some address matchers to preserve other lowers.
