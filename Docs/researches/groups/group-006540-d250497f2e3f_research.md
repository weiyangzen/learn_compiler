## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleGeneric.td`
- Purpose: defines the generic MIPS `SchedMachineModel` (`MipsGenericModel`) and a broad fallback instruction scheduling map across classic MIPS, MIPS16e, microMIPS, MIPS64, DSP, MSA, FPU, COP0/COP2, and post-RA atomic pseudos.
- Important symbols/config: `IssueWidth = 1`, `LoadLatency = 2`, `MispredictPenalty = 4`, `HighLatency = 37`, `CompleteModel = 1`, `PostRAScheduler = 1`; resources are organized by pipeline families such as `GenericALU`, `GenericMDU`, `GenericLDST`, `GenericFPQ`, `GenericDSP`, `GenericAtomic`.
- Dependencies/integration: pure TableGen schedule data; binds large opcode sets and regex families to `SchedWriteRes` via `InstRW`, so the MIPS backend scheduler and hazard logic can reason about latency/resource use even for many ISA extensions.
- Risks/study notes: this file is intentionally synthetic and heavily regex/list driven; comments admit estimates and temporary checks (`FullInstRWOverlapCheck`, `FIXME`s, guessed worst-case divide latencies). Study it as the baseline model and compare specialized CPU files against it to see what they override.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleI6400.td`
- Purpose: specialized schedule model for I6400, replacing the generic single-issue assumptions with a dual-issue, partially modeled machine.
- Important symbols/config: `MipsI6400Model` has `IssueWidth = 2`, `LoadLatency = 3`, `MispredictPenalty = 8`, `CompleteModel = 0`; `UnsupportedFeatures` explicitly excludes microMIPS, MIPS16, DSP, CRC, EVA, non-R6 modes, and Cavium extensions.
- Dependencies/integration: defines CPU-specific resources (`I6400IssueLSU`, `I6400IssueALU0/1`, `I6400MDU`, `I6400FPU*`, `I6400Atomic`) and remaps many scalar/FPU/MSA/atomic opcodes onto them; intended for the machine scheduler when this CPU is selected.
- Risks/study notes: incomplete model status means uncovered instructions may fall back elsewhere; several mappings are broad and mix scalar MIPS + MSA + FP. Compare unsupported feature list with subtarget feature gating to understand exactly when this schedule is valid.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsScheduleP5600.td`
- Purpose: complete scheduling model for the 32-bit P5600 core, including multi-queue issue behavior and tricky split-uop operations.
- Important symbols/config: `IssueWidth = 2`, `MicroOpBufferSize = 48`, `LoadLatency = 4`, `MispredictPenalty = 8`, `CompleteModel = 1`; resources are split into `P5600ALQ`, `P5600AGQ`, `P5600FPQ`, with pseudo-resources like `P5600CTISTD` to serialize split pipeline usage.
- Dependencies/integration: binds instruction classes to ALU/AL2/LDST/CTI/FPU/MSA/atomic resources; uses `SchedWriteVariant` for ALU-vs-AL2 selection and `WriteSequence` for cross-pipeline moves/load-store cases.
- Risks/study notes: comments call out approximations and “guesswork”, especially around `WriteSequence` aggregation and unsupported instructions. Good file to study for how LLVM models nontrivial in-order/out-of-order hybrids with resource sharing.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.cpp`
- Purpose: implements MIPS-specific `SelectionDAGTargetInfo` hooks.
- Important symbols/config: constructor passes generated node metadata `MipsGenSDNodeInfo`; `getTargetNodeName` manually names a few custom nodes (`FAbs`, `DynAlloc`, `DOUBLE_SELECT_I`, `DOUBLE_SELECT_I64`) that are not yet described in `.td`; `verifyTargetNode` exempts `MipsISD::ERet` from generic operand-count verification.
- Dependencies/integration: depends on generated `MipsGenSDNodeInfo.inc` and `MipsISD::NodeType` declarations from the header; used by `MipsSubtarget` via `TSInfo`.
- Risks/study notes: manual switch cases are easy to drift from generated node definitions; the `ERet` bypass is a targeted workaround and should be treated as backend debt.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSelectionDAGInfo.h`
- Purpose: declares custom MIPS SelectionDAG node opcodes and the `MipsSelectionDAGInfo` wrapper class.
- Important symbols/config: `MipsISD::NodeType` extends generated opcodes with `FAbs`, `DynAlloc`, `DOUBLE_SELECT_I`, and `DOUBLE_SELECT_I64`; class overrides `getTargetNodeName` and `verifyTargetNode`.
- Dependencies/integration: includes `SelectionDAGTargetInfo.h` plus generated `MipsGenSDNodeInfo.inc`; consumed by DAG lowering and verification paths.
- Risks/study notes: custom nodes here must stay synchronized with instruction selection/lowering code elsewhere; this file is the authoritative enum location for the manual cases in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSetMachineRegisterFlags.cpp`
- Purpose: late machine pass that marks certain MIPS machine instructions with `MachineInstr::NoSWrap` based on floating-point condition-code register class usage.
- Important symbols/config: scans each `MachineBasicBlock`; for microMIPS R6 compare opcodes in the range `CMP_AF_D_MMR6`..`CMP_UN_S_MMR6`, and for `COPY` / `INSERT_SUBREG`, it checks whether the relevant virtual register belongs to `Mips::FGR64CCRegClass`, then sets `NoSWrap`.
- Dependencies/integration: depends on `MipsInstrInfo`, `MipsSubtarget`, `MachineRegisterInfo`; registered in `LLVMInitializeMipsTarget` and added in `MipsPassConfig::addPreRegAlloc`.
- Risks/study notes: `Modified` is never set to `true`, so the pass reports no changes even when flags are mutated; opcode-range checks are brittle and rely on enum ordering.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.cpp`
- Purpose: constructs and validates MIPS subtarget state, wires SelectionDAG/GlobalISel helpers, and implements subtarget policy hooks.
- Important symbols/config: defines CLI flags like `mips-compact-branches`, `mips-mixed-16-32`, `mips-os16`, `mips16-hard-float`, `mips16-constant-islands`, `mgpopt`; constructor performs extensive legality checks for ABI/ISA/ASE combinations and emits warnings/fatal errors for unsupported mixes.
- Dependencies/integration: initializes `InstrInfo`, `FrameLowering`, `TargetLowering`, `MipsSelectionDAGInfo`, `MipsCallLowering`, `MipsLegalizerInfo`, `MipsRegisterBankInfo`, and instruction selector; queried by `MipsTargetMachine` for scheduling, ABI behavior, codegen mode, and libcall lowering.
- Risks/study notes: this is the main policy hub, with many feature interlocks and warning-once statics. Study constructor validation order and `initializeSubtargetDependencies()` to understand which invariants are guaranteed before later passes run.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSubtarget.h`
- Purpose: declares the full MIPS subtarget state and public capability/query API.
- Important symbols/config: large feature state includes ISA revision, endian, ABI/FP mode, microMIPS/MIPS16, DSP/MSA/CRC/Virt/GINV, long calls, XGOT, compact branches, stack alignment, and GlobalISel helper ownership; also exposes `CompactBranchPolicy`.
- Dependencies/integration: extends generated `MipsGenSubtargetInfo`; used pervasively across MIPS lowering, scheduling, object emission, and pass configuration via numerous `has*`, `is*`, and policy accessors.
- Risks/study notes: many booleans encode subtly overlapping concepts (`IsFP64bit`, `UseOddSPReg`, `IsFPXX`, `InMips16HardFloat`, `UseCompactBranches`). This header is best read alongside the `.cpp` constructor for actual invariant enforcement.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.cpp`
- Purpose: registers the MIPS target backend, owns subtarget selection/caching, and defines the pass pipeline.
- Important symbols/config: `LLVMInitializeMipsTarget()` registers four endian/bitness targets plus many passes; constructor creates default, forced-no-MIPS16, and forced-MIPS16 subtargets; `getSubtargetImpl(const Function&)` derives per-function CPU/feature strings from attributes and caches `MipsSubtarget` instances.
- Dependencies/integration: ties together `MipsSubtarget`, object file lowering, DAG selectors, GlobalISel passes, atomic expansion, PIC call optimization, branch expansion, delay slot filling, and constant islands through `MipsPassConfig`.
- Risks/study notes: feature-string rewriting for function attributes is central and easy to miss; pass ordering comments matter, especially around delay slots, branch expansion, long branches, and pre-regalloc flag setting.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.h`
- Purpose: declares `MipsTargetMachine` and endian-specific subclasses.
- Important symbols/config: stores ABI, object-file lowering, current/default subtargets, and a mutable `SubtargetMap`; exposes `getSubtargetImpl`, `resetSubtarget`, `createPassConfig`, `createMachineFunctionInfo`, and `isNoopAddrSpaceCast`.
- Dependencies/integration: base object used throughout LLVM target registration and codegen; `MipsSubtarget` lifetime and per-function specialization are managed here.
- Risks/study notes: the class keeps both a “current” `Subtarget` pointer and cached subtargets, so code reading should distinguish global default behavior from per-function overrides.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.cpp`
- Purpose: implements MIPS ELF section placement rules, especially `.sdata`/`.sbss` small-section handling and TLS debug expressions.
- Important symbols/config: hidden CLI knobs `mips-ssection-threshold`, `mlocal-sdata`, `mextern-sdata`, `membedded-data`; creates `SmallDataSection` and `SmallBSSSection` with `SHF_MIPS_GPREL`; core logic is `IsGlobalInSmallSection*`, `SelectSectionForGlobal`, `IsConstantInSmallSection`, and `getDebugThreadLocalSymbol`.
- Dependencies/integration: depends on `MipsSubtarget::useSmallSection()`, `MipsTargetMachine`, ELF section kinds, and IR global metadata; controls whether accesses can use gp-relative addressing.
- Risks/study notes: explicit section placement overrides heuristics; unsized extern types are conservatively excluded; comments note ABI-sensitive behavior such as zero-sized objects not counting as small data.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.h`
- Purpose: declares the MIPS-specific `TargetLoweringObjectFileELF` subclass.
- Important symbols/config: stores cached small-data / small-bss `MCSection*` and a `MipsTargetMachine*`; exposes global/constant small-section queries and overrides section selection and TLS debug symbol emission.
- Dependencies/integration: header bridge between target machine/subtarget policy and ELF object layout code.
- Risks/study notes: this API is intentionally narrow; most real behavior is in the `.cpp`, especially the private `IsGlobalInSmallSectionImpl`.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.cpp`
- Purpose: provides MIPS-specific TTI hooks for div/rem legality and loop strength-reduction cost ordering.
- Important symbols/config: `hasDivRemOp` asks `TargetLowering` whether `SDIVREM`/`UDIVREM` is legal or custom for the computed `EVT`; `isLSRCostLess` prioritizes instruction count first, then register pressure with an extra penalty when base-register adds are needed in-loop.
- Dependencies/integration: consumed by LLVM optimization passes through `TargetTransformInfo`.
- Risks/study notes: this is intentionally small but semantically important; the custom LSR ordering can materially change induction-variable rewriting choices.

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.h`
- Purpose: declares the MIPS TTI implementation wrapper over `BasicTTIImplBase`.
- Important symbols/config: keeps `MipsSubtarget*` and `MipsTargetLowering*`; overrides `hasDivRemOp`, `isLSRCostLess`, and forces `getPartialReductionCost` to `InstructionCost::getInvalid()`.
- Dependencies/integration: instantiated by `MipsTargetMachine::getTargetTransformInfo`.
- Risks/study notes: returning invalid cost for partial reductions effectively disables target-specific support there; if vector reduction tuning is added later, this header is one of the integration points.

## `sources/llvm-project/llvm/lib/Target/Mips/TargetInfo/CMakeLists.txt`
- Purpose: builds the lightweight `LLVMMipsInfo` component.
- Important symbols/config: only source is `MipsTargetInfo.cpp`; links `MC` and `Support`; adds the library to the `Mips` LLVM component.
- Dependencies/integration: this is the target-registration layer, separate from full codegen.
- Risks/study notes: useful boundary marker when tracing link/component structure in LLVM’s build system.

## `sources/llvm-project/llvm/lib/Target/Mips/TargetInfo/MipsTargetInfo.cpp`
- Purpose: defines the four `Target` singletons and registers them with LLVM target registry.
- Important symbols/config: `getTheMipsTarget`, `getTheMipselTarget`, `getTheMips64Target`, `getTheMips64elTarget`; `LLVMInitializeMipsTargetInfo()` registers triples `mips`, `mipsel`, `mips64`, `mips64el` with `HasJIT=true`.
- Dependencies/integration: foundational entry point used before MC/codegen registration.
- Risks/study notes: minimal file, but it establishes user-facing target names and endian/bitness mapping.

## `sources/llvm-project/llvm/lib/Target/Mips/TargetInfo/MipsTargetInfo.h`
- Purpose: declares accessors for the four MIPS `Target` singletons.
- Important symbols/config: just forward declarations for `Target` and the getter functions.
- Dependencies/integration: included by registration/description layers.
- Risks/study notes: purely API surface; no policy lives here.

## `sources/llvm-project/llvm/lib/Target/NVPTX/CMakeLists.txt`
- Purpose: top-level NVPTX backend build definition.
- Important symbols/config: sets `LLVM_TARGET_DEFINITIONS NVPTX.td`, generates asm writer / DAG isel / instr / reg / SDNode / subtarget tables, groups many backend sources in `NVPTXCodeGen_sources`, links required LLVM components, and adds `MCTargetDesc` / `TargetInfo` subdirectories.
- Dependencies/integration: build-system entry for both codegen and MC layers.
- Risks/study notes: the source list is the quickest inventory of the NVPTX backend surface area visible to this subset.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMNVPTXDesc` MC/description library.
- Important symbols/config: sources are `NVPTXInstPrinter.cpp`, `NVPTXMCAsmInfo.cpp`, `NVPTXMCTargetDesc.cpp`, `NVPTXTargetStreamer.cpp`; links `MC`, `NVPTXInfo`, `Support`, `TargetParser`.
- Dependencies/integration: MC description layer used by asm printing and target registration.
- Risks/study notes: separates “description/printing” from the larger codegen library cleanly.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXBaseInfo.h`
- Purpose: small shared NVPTX MC/backend definitions independent of LLVM codegen internals.
- Important symbols/config: re-exports `NVPTXAS` address-space names and defines `NVPTXII` TSFlag bit constants such as `IsTexFlag`, `IsSuldMask`, `IsSustFlag`, `IsSurfTexQueryFlag`, `IsTexModeUnifiedFlag`.
- Dependencies/integration: consumers can decode instruction TSFlags without pulling in full backend headers.
- Risks/study notes: comments explicitly require synchronization with `NVPTXInstrFormats.td`; bit drift would silently break printer/MC behavior.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXInstPrinter.cpp`
- Purpose: converts `MCInst` objects into PTX assembly syntax.
- Important symbols/config: key helpers include `printRegName` (decodes virtual-register encoding by high nibble), `printOperand`, `printCvtMode`, `printCmpMode`, `printAtomicCode`, `printMmaCode`, `printMemOperand`, and several PTX-specific suffix/pragmas printers; `hasParamSubqualifiers()` gates newer PTX 8.3 address-space spellings.
- Dependencies/integration: depends on generated `NVPTXGenAsmWriter.inc`/`NVPTXGenSubtargetInfo.inc`, `NVPTX` enums from `NVPTX.h`, NVVM intrinsic enums, and MC layer classes; used via `NVPTXMCTargetDesc.cpp`.
- Risks/study notes: many modifier printers rely on exact enum values and `llvm_unreachable` on unexpected states; virtual-register decoding must stay synchronized with `NVPTXAsmPrinter::encodeVirtualRegister`.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXInstPrinter.h`
- Purpose: declares the PTX `MCInstPrinter`.
- Important symbols/config: exposes autogenerated mnemonic/print hooks plus PTX-specific operand printers and the templated `printHexUImm<Bits>`.
- Dependencies/integration: header counterpart for the printer implementation; instantiated by MC target registration.
- Risks/study notes: most complexity is implementation-side; this header is the map of supported PTX formatting hooks.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCAsmInfo.cpp`
- Purpose: configures PTX assembly syntax and assembler capabilities.
- Important symbols/config: adjusts pointer size for `nvptx64`; sets PTX comment string `//`, inline asm markers, disables many ELF-like directives (`.type`, `.size`, hidden/protected visibility, `.ascii`, `.asciz`, quoted names, signed data), sets `.b8/.b32/.b64` data directives, disables integrated assembler, and disables default DWARF file-directory syntax.
- Dependencies/integration: used by MC target registration to describe textual PTX assembly properties.
- Risks/study notes: many values are negative capability declarations; if PTX/ptxas support evolves, this file is where textual emission constraints need revalidation.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCAsmInfo.h`
- Purpose: declares `NVPTXMCAsmInfo`.
- Important symbols/config: only custom override is `shouldOmitSectionDirective`, always returning `true`, meaning PTX emission prefers bare section names over generic `.section` syntax.
- Dependencies/integration: paired with the `.cpp` setup.
- Risks/study notes: tiny file, but the section-directive override affects all emitted assembly structure.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCTargetDesc.cpp`
- Purpose: registers NVPTX MC-layer factories.
- Important symbols/config: creates MC instruction info, register info, subtarget info, instruction printer, and target streamers; `LLVMInitializeNVPTXTargetMC()` loops over 32-bit and 64-bit NVPTX targets and registers all pieces.
- Dependencies/integration: uses generated `NVPTXGenInstrInfo.inc`, `NVPTXGenSubtargetInfo.inc`, `NVPTXGenRegisterInfo.inc`; bridges `TargetInfo` singletons to MC services.
- Risks/study notes: note the hardcoded “no return-address register” init (`InitNVPTXMCRegisterInfo(X, 0)`) and syntax-variant handling in printer creation.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXMCTargetDesc.h`
- Purpose: lightweight include wrapper for generated NVPTX MC enums.
- Important symbols/config: exposes register, instruction, and subtarget enum sets via generated includes.
- Dependencies/integration: common include for MC-side NVPTX code.
- Risks/study notes: no logic here; importance is in generated enum availability.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXTargetStreamer.cpp`
- Purpose: implements NVPTX-specific streamer behavior for PTX textual emission, especially DWARF section handling.
- Important symbols/config: `NVPTXTargetStreamer` buffers `.file` directives, emits closing/opening braces around DWARF sections in `changeSection`, normalizes symbol emission in `emitValue`, and has a disabled packed-byte emission path in `emitRawBytes`; `NVPTXAsmTargetStreamer` emits banner, `.version`, `.target`, and `.address_size`.
- Dependencies/integration: depends on MC streamer/context/object-file info and `NVPTXUtilities` for valid PTX identifiers; wired up in `NVPTXMCTargetDesc.cpp`.
- Risks/study notes: DWARF-section detection is explicitly called fragile; section-bracing behavior is PTX-specific and critical for debug output correctness.

## `sources/llvm-project/llvm/lib/Target/NVPTX/MCTargetDesc/NVPTXTargetStreamer.h`
- Purpose: declares the base NVPTX target streamer and asm streamer subclass.
- Important symbols/config: stores deferred DWARF `.file` directives and `HasSections` state; exposes hooks for PTX banner/version/target/address-size emission plus overrides for section changes, raw bytes, and value emission.
- Dependencies/integration: MC emission interface specialized by the `.cpp`.
- Risks/study notes: comments document why `.file` directives are buffered instead of emitted in-place; that design constraint comes directly from PTX syntax rules.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTX.h`
- Purpose: central NVPTX backend interface header for pass factories, initialization hooks, and target-specific enums.
- Important symbols/config: declares many legacy/new-PM pass entry points; defines `NVPTXCC::CondCodes`; within `namespace NVPTX` defines TSFlag field enums, PTX atomic `Ordering`, memory `Scope`, address spaces, load/store typing, conversion/comparison/permutation modes, and `DivPrecisionLevel`.
- Dependencies/integration: shared by codegen, MC printing, and optimization passes; also includes generated register/instruction enums at the end.
- Risks/study notes: this header is the semantic vocabulary for much of the backend; enum stability matters because printer logic and MIR/TSFlags depend on exact encodings.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTX.td`
- Purpose: top-level TableGen description for the NVPTX target.
- Important symbols/config: includes target-independent `Target.td` plus NVPTX register/instruction definitions; models subtarget features as SM and PTX version features (`FeatureSM`, `FeaturePTX`), documents the SM ordering/encoding scheme in detail, defines 64-bit predicate `Is64Bit` and pointer register-class remapping, and declares `NVPTXInstrInfo`, `NVPTXAsmWriter`, and `NVPTX` target objects.
- Dependencies/integration: feeds all generated NVPTX `Gen*` includes referenced in build files and MC/codegen sources.
- Risks/study notes: the long comment on `FullSmVersion` encoding is important: many compatibility decisions can be derived from integer ordering rather than ad hoc tables.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAliasAnalysis.cpp`
- Purpose: implements NVPTX address-space-based alias analysis for both new and legacy pass managers.
- Important symbols/config: hidden knob `nvptx-traverse-address-aliasing-limit`; `getAddressSpace()` walks underlying objects until it finds a non-generic pointer AS; `getAliasResult()` treats generic as `MayAlias`, shared vs shared-cluster as `MayAlias`, and otherwise disjoint non-generic spaces as `NoAlias`; `getModRefInfoMask()` treats const/entry-param as read-only; inline asm memory effects are refined when possible.
- Dependencies/integration: depends on `NVPTXBaseInfo.h`, `NVPTX.h`, alias-analysis APIs, and inline-asm constraint parsing; wrapped by `NVPTXAAWrapperPass` / `NVPTXExternalAAWrapper`.
- Risks/study notes: comments note current assumptions around `.param` and `cvta.param`; aliasing precision depends on bounded traversal depth and underlying-object discovery.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAliasAnalysis.h`
- Purpose: declares the stateless NVPTX alias analysis result plus legacy wrapper passes.
- Important symbols/config: `NVPTXAAResult` overrides alias/modref/memory-effects queries and is never invalidated; `NVPTXAA` is the new-PM analysis; `NVPTXExternalAAWrapper` injects the result early into legacy `AAResults`.
- Dependencies/integration: shared by optimization pipeline setup and AA consumers.
- Risks/study notes: the analysis is intentionally simple and always available; its value comes from NVPTX address-space semantics rather than dataflow sophistication.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAllocaHoisting.cpp`
- Purpose: hoists constant-sized `alloca` instructions from non-entry blocks into the entry block.
- Important symbols/config: legacy `FunctionPass` `NVPTXAllocaHoisting`; preserves `StackProtector`; moves each eligible `AllocaInst` before the entry block terminator.
- Dependencies/integration: registered as `"alloca-hoisting"` and exposed through `createAllocaHoisting()`.
- Risks/study notes: only hoists allocas with `ConstantInt` array sizes; dynamic allocas are untouched. The pass assumes entry-block placement is preferable for NVPTX lowering.

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAllocaHoisting.h`
- Purpose: declares the alloca-hoisting pass factory.
- Important symbols/config: single `createAllocaHoisting()` declaration returning `FunctionPass*`.
- Dependencies/integration: public hook for pipeline construction.
- Risks/study notes: no logic here; the misspelling in the header comment (`Hosist`) is cosmetic only.
