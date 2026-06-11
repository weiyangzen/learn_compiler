## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleM85.td`
- Defines the Cortex-M85 machine scheduler model in TableGen: dual-issue, in-order (`MicroOpBufferSize = 0`), load latency 2, mispredict penalty 4, with timing normalized to EX2 and explicit notes for GP/FP cross-pipeline adjustments.
- The core content is resource modeling (`M85Unit*`), generic `WriteRes` / `ReadAdvance` mappings, then large `InstRW` regex tables for scalar ALU, load/store, VFP, and especially MVE instructions; it depends on ARM generic sched classes, instruction names, and predicates like `CheckRegOperand` / `CheckAll`.
- Integration-wise this feeds LLVM’s ARM scheduling/latency decisions for Cortex-M85; main risks are manual regex coverage, `CompleteModel = 0` fallback behavior, and multiple comments admitting approximations or later DAG overrides for MVE beat timing and accumulate bypasses.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleR52.td`
- Models Cortex-R52 as an 8-stage, in-order, 2-issue core with ALU/MAC/DIV/load-branch/FP resources, plus custom `SchedRead` stages (`ISS`, `EX1`, `EX2`, `F0`-`F2`) to express forwarding points.
- It aliases generic ARM write types to R52-specific latencies, then overrides many opcodes via `InstRW`; notable pieces are variadic load/store-multiple scheduling built from `TII->getNumLDMAddresses(*MI)` predicates and extensive VFP/Neon timing tables.
- This file integrates directly with the ARM `SchedMachineModel` for Cortex-R52; risks are copy-paste sensitivity in the large predicate/regex tables, `CompleteModel = 0`, and nontrivial multi-register modeling that is hard to audit without generated schedules.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleSwift.td`
- Provides the Apple Swift scheduling model, but also keeps legacy itinerary-style support (`FuncUnit` definitions) because older schedulers are still in play; the machine model is 3-issue with a 45-entry micro-op buffer and incomplete overlap checking disabled.
- Important symbols are the pipe resources (`SwiftUnitP0/P1/P2/Div`), fast-immediate-shift predicate `IsFastImmShiftSwiftPred`, predicated/unpredicated `SchedWriteVariant`s, and large `InstRW` coverage for integer, SIMD, VFP, VLDM/VSTM, and structure load/store patterns.
- Its role is both cost model and scheduler input for Swift-tuned ARM codegen; risks are explicitly documented by many `FIXME`s, `CompleteModel = 0`, and the coexistence of legacy itinerary assumptions with newer machine-scheduler modeling.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleV6.td`
- Encodes legacy ARMv6/ARM1176 itineraries using `ProcessorItineraries` and a single functional unit (`V6_Pipe`), not the newer `SchedMachineModel` style.
- The important data is the dense set of `InstrItinData<IIC_*>` records: each ties an itinerary class to stage counts and operand-cycle arrays for ALU, loads/stores, multiply, branch, and VFP operations, with comments calling out assumptions like RunFast-mode FP behavior.
- This integrates with itinerary-based latency queries in older scheduling paths; the main study point is the operand-cycle arrays, and the main risk is that the model is coarse, single-pipe, and inherently less expressive than newer per-resource sched models.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.cpp`
- Implements ARM-specific SelectionDAG lowering hooks: names ARM custom SDNodes, classifies ARM memory opcodes, selectively suppresses generic verifier complaints for known ARM node shape mismatches, and lowers memcpy/memmove/memset.
- The main logic is `EmitSpecializedLibcall` and `shouldGenerateInlineTPLoop`: libcalls are remapped to aligned AEABI variants or `memclr`, memset argument order is rewritten to RTABI form, and MVE-capable targets can emit `ARMISD::MEMCPYLOOP` / `MEMSETLOOP` tail-predicated loops under a hidden CLI flag and subtarget thresholds.
- Integration depends on `ARMSubtarget`, `ARMTargetLowering`, `SelectionDAG`, `RTLIB`, and generated `ARMGenSDNodeInfo`; risks are verifier exceptions masking real regressions, inline memcpy only handling aligned 4-byte chunks plus byte tails, and TP-loop generation being policy-heavy and optimization-level dependent.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.h`
- Declares the ARM-specific SelectionDAG target-info class and the `ARMISD::NodeType` enum for custom nodes, including legalized vector-extension helpers and a bounded range of ARM-specific memory opcodes.
- Important symbols are `FIRST_MEMORY_OPCODE` / `LAST_MEMORY_OPCODE`, the NEON post-increment load/store node set, and `ARM_AM::getShiftOpcForNode`, which maps generic DAG shift opcodes to ARM addressing-mode shift kinds.
- This header is the contract consumed by the `.cpp` implementation and by `ARMSubtarget`; the synchronization risk is manual: enum values, memory-opcode bounds, verifier exceptions, and node-name handling all have to stay consistent with the generated node info and lowering code.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.cpp`
- Implements ARM subtarget construction and per-target/per-function policy: hidden flags (`arm-use-mulops`, IT-mode selection, `arm-force-fast-isel`), creation of frame lowering/instr info/GlobalISel helpers, and custom libcall lowering for Mach-O Thumb+VFP configurations.
- `initSubtargetFeatures` is the center of gravity: it derives default CPUs from the triple, parses architecture features, selects `SchedModel` and itineraries, sets stack alignment and tail-call support, configures execute-only / `movt` / R9 reservation / MVE defaults, and applies per-family scheduling tweaks like `LdStMultipleTiming`, `PreISelOperandLatencyAdjustment`, and `PartialUpdateClearance`.
- The integration role is “policy hub” for most of the ARM backend; risks are that behavior depends on a mix of triple, ABI, feature bits, hidden flags, and function attributes, so CPU string alone does not explain codegen decisions.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSubtarget.h`
- Declares the ARM subtarget object that stores generated feature bits, processor family/class/arch enums, scheduling state, ABI/OS properties, and owned lowering/scheduling components.
- Important APIs include inline-threshold helpers for memcpy/TP loops, environment and ABI queries, scheduler-enablement hooks, register-allocation and push/pop split policy, MVE cost factor access, and accessors for `ARMSelectionDAGInfo`, `ARMTargetLowering`, frame/register info, and GlobalISel objects.
- This is the backend’s central configuration surface and is widely depended on by target machine, lowering, frame setup, and passes; the main study note is that many higher-level policies are encoded as convenience getters over underlying feature bits and target-triple state.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSystemRegister.td`
- Defines searchable TableGen metadata for ARM M-class system registers and banked registers, not code-generation scheduling: `MClassSysReg` computes multiple encodings plus feature requirements, and `BankedReg` maps architectural banked names to encodings.
- Important configuration objects are `MClassSysRegsList` with lookup indexes by name and encoding variants, PAC/TrustZone/V7/V8M/DSP feature-gated register definitions, and `BankedRegsList` with a primary-key lookup by encoding.
- Its integration role is assembler/disassembler/parser support via generated searchable tables; risks are manual encoding accuracy and alias management, because any wrong record directly affects register-name parsing/printing and feature validation.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.cpp`
- Implements ARM target registration, target-machine construction, per-function subtarget caching, machine-scheduler creation, and the full ARM pass pipeline through `ARMPassConfig`.
- Key pieces are `LLVMInitializeARMTarget`, `createTLOF`, `getEffectiveRelocModel`, `ARMBaseTargetMachine::getSubtargetImpl`, and the ordered pass hooks: IR atomics/MVE/DSP/interleaving, pre-isel hardware loops and tail predication, GlobalISel stages, pre-regalloc pipelining/load-store opts, pre-sched pseudo expansion/KCFI/if-conversion, and final BTI/constant-islands/low-overhead-loop passes.
- This is the backend orchestration layer tying together `ARMSubtarget`, object-file lowering, sched mutations, and pass ordering; the biggest risk is correctness-sensitive ordering, especially around bundles, constant islands, branch-target insertion, and low-overhead-loop finalization.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetMachine.h`
- Declares `ARMBaseTargetMachine` plus LE/BE derived target machines, exposing the pass-pipeline hooks, subtarget lookup, TTI, object-file lowering, machine scheduler factories, and YAML machine-function-info serialization.
- Important policy helpers here are ABI classification (`isAAPCS_ABI`, `isTargetHardFloat`), indirect-symbol handling, `isNoopAddrSpaceCast`, and the explicit deletion of a parameterless `getSubtargetImpl()` to force function-specific subtarget use.
- Integration is straightforward: this is the public target-machine façade used by LLVM core codegen; study it alongside `ARMSubtarget` to understand what is global-per-TM versus cached per-function state.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetObjectFile.cpp`
- Implements ARM ELF object-file lowering customizations: relocation-expression formation, static-base register choice, execute-only section handling, EH type references, and TLS debug symbol references.
- Important behaviors are `PLTRelativeSpecifier = ARM::S_PREL31`, `getStaticBase() -> R9`, AEABI-specific `LSDASection = nullptr`, creation of an execute-only `.text` section with `SHF_ARM_PURECODE`, and ARM-specific `MCExpr` construction for GOTPCREL, RWPI, target2, and TLSLDO references.
- This integrates into code emission through `createTLOF` in the target machine; risks are ABI-specific branching in section/relocation policy and per-function execute-only decisions that can split code into differently flagged sections.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMTargetObjectFile.h`
- Declares `ARMElfTargetObjectFile`, the ELF-specific object-file policy class for the ARM backend.
- The important surface is the set of overrides for initialization, static-base selection, relocation-expression builders, EH/TLS debug references, and section selection for globals and explicit sections.
- Its role is narrow but ABI-relevant: it is the object-file customization point that `ARMTargetMachine` instantiates for ELF targets, so section flags and relocation semantics ultimately flow through this interface.
