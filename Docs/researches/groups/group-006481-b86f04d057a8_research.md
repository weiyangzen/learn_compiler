## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrVFP.td`

Purpose: TableGen source for ARM VFP/FP16/BF16 instruction definitions, selection patterns, operand encodings, aliases, and system-register transfers. It is the declarative core that maps ARM floating-point IR/DAG patterns onto concrete ARM/VFP encodings and assembler syntax.

- Important symbols/configuration: custom `SDTypeProfile`/`SDNode` defs for compare and register-transfer nodes (`arm_cmpfp*`, `arm_fmstat`, `arm_fmdrr`, `arm_fmrrd`, `arm_vmov*`); immediate operand classes (`vfp_f16imm`, `vfp_f32imm`, `vfp_f64imm`) with `ARM_AM::*Imm` encoders; alignment-sensitive `PatFrag`s (`alignedload16/32`, `alignedstore16/32`); fixed-point `fbits16/fbits32` asm operands; extensive `Requires<[...]>` gating on subtarget features like `HasVFP2`, `HasFullFP16`, `HasBF16`, `HasV8_1MMainline`, `Has8MSecExt`.
- Dependencies: relies on ARM TableGen base classes/macros (`ADI5`, `ASbI`, `VFPAI`, `AXSI4FR`, etc.), target predicates/register classes (`SPR`, `DPR`, `HPR`, `MQPR`, `FPSCR_*`, `VPR`), SelectionDAG operators (`any_fadd`, `any_fma`, `ARMcmov`, `COPY_TO_REGCLASS`), and `ARM_AM` helper encoders. GlobalISel hooks appear via `GICustomOperandRenderer` and `GISelPredicateCode` for FP immediates.
- Integration role: feeds generated matcher/assembler/disassembler/scheduler data for ARM floating-point codegen. It also defines the encodings consumed by GlobalISel and SelectionDAG, and exposes system-register moves (`VMRS`, `VMSR`, `VLDR/VSTR` system regs) that higher layers legalize/select into.
- Risks: behavior is highly predicate-driven; small feature-guard mistakes can silently enable illegal encodings. Many instructions are marked `isUnpredicable`, have custom operand encodings, or intentionally blank patterns “for disassembly only”, so selection/MC support can diverge. FP16/BF16 paths mix `HPR`, `SPR`, `COPY_TO_REGCLASS`, and subregister inserts, which is easy to misread.
- Study notes: read by clusters: loads/stores, compare/status, register transfers, conversions, MAC/FMA, system-register ops, aliases. Track recurring flags like `Uses = [FPSCR_RM]`, `Defs = [FPSCR_NZCV]`, and `D = VFPNeon(A8)Domain`; they explain exception/rounding semantics and scheduling/pipeline sharing.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstructionSelector.cpp`

Purpose: hand-written GlobalISel selector for ARM generic machine IR not covered by generated match tables. It converts generic ops into ARM/Thumb instructions, especially for integer extensions, compares, selects, globals, loads/stores, pointer ops, and basic VFP cases.

- Important symbols/configuration: `ARMInstructionSelector`; `OpcodeCache` caches ARM-vs-Thumb opcode choices; `guessRegClass`, `selectCopy`, `selectMergeValues`, `selectUnmergeValues`; compare helpers `CmpConstants`, `InsertInfo`, `selectCmp`, `insertComparison`; global-address lowering in `selectGlobal`; VFP immediate renderers `renderVFPF32Imm`/`renderVFPF64Imm`; fallback `select()` switch over generic opcodes.
- Dependencies: generated matcher fragments from `ARMGenGlobalISel.inc`; `ARMRegisterBankInfo`, `ARMSubtarget`, `ARMBaseInstrInfo`, `MachineRegisterInfo`, `MachineConstantPool`; ARM helpers like `predOps`, `condCodeOp`, `ARM_AM::ShiftOpc`. It assumes register-bank assignments from earlier GISel phases.
- Integration role: sits after legalization/bank selection and before register allocation, bridging generic ops to real ARM machine instructions. It explicitly cooperates with VFP defs from `ARMInstrVFP.td` via opcodes like `VCMPS`, `VCMPD`, `VLDRS/D`, `VSTRS/D`, `VMOVDRR`, `VMOVRRD`.
- Risks: many paths are intentionally narrow. `G_SELECT` only supports 32-bit GPR data with 1-bit GPR condition. `G_FCONSTANT` always lowers via constant pool here, even though TableGen supports encodable VFP immediates. Several cases hardcode assumptions like 32-bit pointers, `R9` as SB for RWPI, non-Thumb support for shifts/constants, and no TLS support.
- Study notes: start with `OpcodeCache` to understand mode-dependent opcode choice, then read `selectCmp` and `selectGlobal` because they contain the most nontrivial multi-instruction lowering. The generated `selectImpl()` handles easy cases first; this file is mostly the custom tail.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.cpp`

Purpose: scheduler mutation logic that adjusts inter-instruction latencies for specific ARM microarchitectures when table-based itineraries/read-advances are not expressive enough.

- Important symbols/configuration: `InstructionInformation` precomputes per-opcode traits (`HasBRegAddr`, `IsMultiply`, `ProducesDP`, `ConsumesSP`, `AddressOpMask`, etc.); `ARMOverrideBypasses` utilities (`setBidirLatencies`, `zeroOutputDependences`, `makeBundleAssumptions`, `memoryRAWHazard`); subtarget-specific mutators `CortexM7Overrides`, `M85Overrides`, `CortexM55Overrides`; `createARMLatencyMutations()` dispatches by subtarget.
- Dependencies: `ScheduleDAGInstrs`, `SUnit`, `SDep`, `AAResults`, `ARMSubtarget`, `ARMBaseInstrInfo`, `Thumb2InstrInfo`; opcode knowledge from `ARM::...`; scheduler model data via `MCSchedClassDesc` for M85 mixed-width FP bypass decisions.
- Integration role: post-processes the scheduler DAG to better model hardware bypasses and hazards, especially for M-profile cores. This directly affects instruction ordering quality without changing selected opcodes.
- Risks: the global static `II` cache is reused across override classes; it assumes one compatible opcode-information instance is sufficient. Large hardcoded opcode lists are brittle and can lag new instructions. Many latency tweaks depend on operand positions and subregister conventions, so operand-layout changes in instruction defs can invalidate assumptions.
- Study notes: M7 focuses on load/multiply/divide/addressing/predicate hazards; M85 adds MVE and mixed-width FP bypass modeling; M55 only patches horizontal-reduction latency. `modifyMixedWidthFP()` is the densest logic and worth tracing with real register/subreg examples.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.h`

Purpose: declaration of the ARM scheduler-mutation interface and shared helper base used by subtarget-specific latency override implementations.

- Important symbols/configuration: abstract `ARMOverrideBypasses : ScheduleDAGMutation` with `apply()` plus protected helpers for bidirectional latency updates, output-dependence zeroing, bundle assumptions, and memory RAW hazard detection; factory `createARMLatencyMutations`.
- Dependencies: `MachineScheduler.h`, `ScheduleDAGMutation.h`, forward declarations for `AAResults`, `ARMBaseInstrInfo`, `ARMSubtarget`.
- Integration role: lightweight interface layer between ARM target machine scheduler setup and the implementation in `ARMLatencyMutations.cpp`.
- Risks: comment says `createARMLatencyMutation` while the actual symbol is `createARMLatencyMutations`; that mismatch is documentation-only but easy to copy incorrectly. The base class stores raw pointers (`TII`, `AA`, `DAG`) and assumes the scheduler infrastructure owns lifetimes correctly.
- Study notes: small file; read only to understand API shape and helper responsibilities before diving into the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.cpp`

Purpose: GlobalISel legalizer policy for ARM. It declares which generic operations are legal, need lowering, require libcalls, or use custom legalization, with special handling for VFP availability, Thumb1, hardware divide, ABI, and FP environment operations.

- Important symbols/configuration: constructor builds legalization tables with `getActionDefinitionsBuilder`; `AEABI()` helper selects ABI-specific behavior; VFP-enabled vs soft-float branches; custom/libcall handling for `G_SREM`/`G_UREM`, `G_FCMP`, `G_CONSTANT`, `G_FCONSTANT`, `G_SET_FPMODE`, `G_RESET_FPMODE`; `setFCmpLibcallsAEABI()` and `setFCmpLibcallsGNU()` populate predicate-to-libcall maps.
- Dependencies: `ARMSubtarget`, `ARMCallLowering`, `LegalizerHelper`, `MachineIRBuilder`, LLVM IR types, `RuntimeLibcallUtil`, ARM constants like `ARM::FPStatusBits` and `ARM::FPReservedBits`.
- Integration role: runs before instruction selection, constraining the generic IR into forms the ARM selector and TableGen patterns can consume. It is the policy source for when floating-point uses hardware VFP versus libcalls and how FP compare libcalls are reconstructed into 1-bit results.
- Risks: support is deliberately limited to 32-bit pointers/scalars and modest FP widths; Thumb1 exits early with essentially no support. `G_FCONSTANT` custom legalization bitcasts to integer constants, so later phases must preserve exact bit-pattern semantics. FP compare reconstruction depends on ABI-specific return-value conventions; wrong libcall mapping would silently miscompile predicates.
- Study notes: first read the constructor’s high-level split: Thumb1, integer core ops, load/store, then hard-float vs soft-float. The custom `legalizeCustom()` cases explain why some generic ops remain “legal” but still need nontrivial rewrites.

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.h`

Purpose: declaration of ARM’s GlobalISel legalizer info and the data structures used to map floating-point compare predicates onto one or more runtime libcalls.

- Important symbols/configuration: `ARMLegalizerInfo : LegalizerInfo`; override `legalizeCustom`; private libcall-setup helpers; `FCmpLibcallInfo` pairs an `RTLIB::Libcall` with a post-call integer predicate; `FCmpLibcallsList` and indexed maps `FCmp32Libcalls`/`FCmp64Libcalls`; `getFCmpLibcalls`.
- Dependencies: `LegalizerInfo`, `GISelChangeObserver`, `RuntimeLibcallUtil`, `llvm::CmpInst`, and forward-declared `ARMSubtarget`.
- Integration role: defines the ABI/runtime contract used by `ARMLegalizerInfo.cpp` to lower unsupported FP compares and other custom ops in GlobalISel.
- Risks: the header comment/file guard names still say “machine legalizer” and use `ARMMACHINELEGALIZER_H`, which is harmless but dated. The libcall mapping model assumes at most two libcalls combined by OR; extending to more complex predicate synthesis would require interface changes.
- Study notes: useful mainly for understanding the FCmp abstraction; the behavior lives in the `.cpp`.
