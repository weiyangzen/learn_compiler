## `sources/llvm-project/llvm/unittests/Target/AArch64/AArch64SelectionDAGTest.cpp`
- Purpose: broad AArch64 `SelectionDAG` unit coverage for bit knowledge, sign-bit inference, splat/repetition detection, scalable-vector type legalization, metadata propagation on `ReplaceAllUsesWith`, FP-class reasoning, and various AArch64-specific DAG opcodes.
- Important symbols/config: fixture `AArch64SelectionDAGTest` builds a minimal AArch64 module/function, enables `+sve`, creates `TargetMachine`, `MachineFunction`, and initialized `SelectionDAG`; helper wrappers expose `getTypeAction` and `getTypeToTransformTo`.
- Dependencies/integration: exercises generic `SelectionDAG` APIs plus AArch64-specific opcodes from `AArch64ISD`; relies on target init, asm parsing, `OptimizationRemarkEmitter`, `MachineMemOperand` range metadata, and `KnownBits`/`KnownFPClass`.
- Risks/study notes: many tests lock in current conservative behavior for SVE/scalable vectors and freeze-handling; good map for where generic DAG analysis is expected to understand target pseudos like `MOVI*`, `VASHR`, `UADDO_CARRY`, `USUBO_CARRY`, and scalable-vector legalization boundaries.

## `sources/llvm-project/llvm/unittests/Target/AArch64/AddressingModes.cpp`
- Purpose: table-driven verification of `TargetLowering::isLegalAddressingMode` for AArch64 fixed-width and SVE scalable addressing forms.
- Important symbols/config: `AddrMode` helper fills `TargetLowering::AddrMode`; `Tests` covers base/global/base-reg/scale/immediate combinations, and `SVETests` adds `ScalableOffset`, element width, and scalable element count.
- Dependencies/integration: constructs `AArch64Subtarget`/`TargetLowering` from a real `TargetMachine`, uses explicit `DataLayout`, and synthesizes LLVM scalar/vector `Type` objects for legality queries.
- Risks/study notes: coverage is boundary-heavy, especially signed 9-bit offsets, scaled 12-bit immediates, and SVE vector-multiple offsets; invalid `BaseGV` and mixed fixed+scalable offset cases document rejection behavior.

## `sources/llvm-project/llvm/unittests/Target/AArch64/CMakeLists.txt`
- Purpose: declares the AArch64 target-unit-test target and its link-time component requirements.
- Important symbols/config: include paths point at source and generated AArch64 backend directories; `LLVM_LINK_COMPONENTS` includes codegen, MC, MIR parser, SelectionDAG, GlobalISel, and target parser pieces.
- Dependencies/integration: `add_llvm_target_unittest(AArch64Tests ...)` aggregates multiple AArch64-specific test sources into one unittest binary.
- Risks/study notes: link-component list shows the test binary depends on both generic codegen infrastructure and AArch64 backend implementation details.

## `sources/llvm-project/llvm/unittests/Target/AArch64/DecomposeStackOffsetTest.cpp`
- Purpose: validates `AArch64InstrInfo::decomposeStackOffsetForFrameOffsets` for mixtures of fixed and scalable stack offsets.
- Important symbols/config: uses `StackOffset::getFixed` and `StackOffset::getScalable`; checks decomposition into `ByteSized`, `PLSized`, and `VLSized` pieces corresponding to ordinary bytes, `ADDPL`, and `ADDVL`-materializable components.
- Dependencies/integration: directly targets frame-offset lowering policy in AArch64 instruction info, especially SVE/SME scalable-stack addressing.
- Risks/study notes: test encodes heuristic behavior, not just arithmetic correctness; especially important are cases where scalable bytes are folded into `PLSized` versus split across `VLSized` and `PLSized`.

## `sources/llvm-project/llvm/unittests/Target/AArch64/Immediates.cpp`
- Purpose: checks legality of scalable add immediates accepted by `AArch64TargetLowering::isLegalAddScalableImmediate`.
- Important symbols/config: `Tests` enumerate accepted/rejected immediates for `addvl`-style whole-vector multiples and `inc/dec[h|w|d]` element-count multiples.
- Dependencies/integration: target is created with `+sve2`, then a real `AArch64Subtarget` exposes `TargetLowering`.
- Risks/study notes: this is a compact spec for immediate encoding ranges and divisibility constraints; failures here likely indicate backend encoding-policy regressions, not parser issues.

## `sources/llvm-project/llvm/unittests/Target/AArch64/InstSizes.cpp`
- Purpose: verifies `AArch64InstrInfo::getInstSizeInBytes` for real and pseudo instructions, including MIR-only pseudos and feature-specific sequences.
- Important symbols/config: helpers `createTargetMachine`, `createInstrInfo`, and `runChecks` build a MIR snippet around a synthetic function/jump table; tests cover authenticated instructions, stackmaps/patchpoints/statepoints, `SPACE`, TLS desc call sequences, speculation barriers, jump-table pseudos, `MOVaddr*`, immediate materialization, and MOPS pseudos.
- Dependencies/integration: depends on MIR parser, `MachineModuleInfo`, AArch64 subtarget feature string `+pauth,+mops,+mte`, and instruction-info size calculation logic.
- Risks/study notes: many assertions encode expansion size rather than encoding width of a single opcode; useful when tracing code layout, patchable sequences, and pseudo lowering assumptions.

## `sources/llvm-project/llvm/unittests/Target/AArch64/MCInstrAnalysisTest.cpp`
- Purpose: validates classification APIs on `MCInstrAnalysis` for basic AArch64 control-flow instructions.
- Important symbols/config: parameterized fixture instantiates for `"aarch64"`; local builders create `MCInst` objects for conditional branches, indirect branches, calls, returns, exception-return, and traps.
- Dependencies/integration: uses `AArch64MCTargetDesc`, `AArch64BaseInfo`, `MCInstrInfo`, and target-provided `MCInstrAnalysis`.
- Risks/study notes: distinguishes architectural terminators/barriers from traps like `HLT`/`BRK` and system calls; good reference for MC-layer CFG classification semantics.

## `sources/llvm-project/llvm/unittests/Target/AArch64/MatrixRegisterAliasing.cpp`
- Purpose: checks register-overlap relationships for SME ZA matrix/tile register views.
- Important symbols/config: builds an `AArch64InstrInfo` under `+sme`, then queries `AArch64RegisterInfo::regsOverlap` across `ZA`, byte/halfword/word/dword tile aliases (`ZAB*`, `ZAH*`, `ZAS*`, `ZAD*`, `ZAQ*`).
- Dependencies/integration: exercises register-info alias tables generated for SME matrix register classes.
- Risks/study notes: tests parity/stride alias patterns explicitly; useful when debugging allocator, liveness, or asm constraints involving ZA subviews.

## `sources/llvm-project/llvm/unittests/Target/AArch64/SMEAttributesTest.cpp`
- Purpose: verifies parsing and semantic interpretation of AArch64 SME-related function attributes and call-transition requirements.
- Important symbols/config: aliases `SA = SMEAttrs`, `CA = SMECallAttrs`; `parseIR` builds tiny modules from inline IR; tests cover `PSTATE.SM` interface/body flags plus ZA and ZT0 sharing/new/preserved states, debug-death validation of illegal combinations, and call-transition queries like `requiresSMChange`, `requiresPreservingZT0`, `requiresLazySave`.
- Dependencies/integration: uses IR parser and attribute strings such as `"aarch64_pstate_sm_enabled"`, `"aarch64_in_za"`, `"aarch64_new_zt0"`.
- Risks/study notes: this file is a strong behavioral spec for frontend/backend agreement on SME function attributes; transition logic is policy-heavy and easy to break when adding new state combinations.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.cpp`
- Purpose: shared AMDGPU unittest support plus substantive tests for occupancy/register-limit math, dynamic VGPR constraints, subregister reverse composition, and named operand lookup.
- Important symbols/config: `initializeAMDGPUTarget`, `createAMDGPUTargetMachine`, `checkMinMax`, `testGPRLimits`, `testDynamicVGPRLimits`, and `testAbsoluteLimits`; optional `cl::opt<bool> PrintCpuRegLimits` exposes diagnostic tables.
- Dependencies/integration: instantiates many `GCNSubtarget` variants across arch list and wavefront modes, queries occupancy/VGPR limits, builds synthetic IR functions for waves-per-EU attribute checks, and uses generated AMDGPU operand-name helpers.
- Risks/study notes: heavy table/property-style validation rather than single examples; especially useful for understanding the contract between occupancy calculations, `amdgpu-dynamic-vgpr-block-size`, and subregister composition APIs.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.h`
- Purpose: declares shared AMDGPU unittest helpers and base fixtures.
- Important symbols/config: exposes `createAMDGPUTargetMachine`, `AMDGPUTestBase`, and `AMDGPUCodeGenTestBase`; includes `CodeGenTestBase` and AMDGPU target/subtarget headers.
- Dependencies/integration: this header is the common entrypoint for AMDGPU target tests that need target initialization or generic codegen-test harness support.
- Risks/study notes: thin but central; fixture inheritance choice signals whether a test needs only target init or full MIR/codegen harness functionality.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/CMakeLists.txt`
- Purpose: defines the AMDGPU unittest target and required backend/frontend components.
- Important symbols/config: include dirs cover AMDGPU backend and generic unittest CodeGen helpers; link components include codegen, desc/info/utils, MIR parser, GlobalISel, and pass infrastructure.
- Dependencies/integration: `add_llvm_target_unittest(AMDGPUTests ...)` bundles AMDGPU-specific tests into one binary.
- Risks/study notes: absence of `SelectionDAG` from link components matches these tests’ focus on MIR/GlobalISel/subtarget infrastructure rather than DAG lowering.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/CSETest.cpp`
- Purpose: verifies GlobalISel CSE distinguishes otherwise identical operations when their result attributes differ by register class or register bank.
- Important symbols/config: builds a minimal `MachineFunction`, uses `MachineIRBuilder`, `GISelCSEInfo`, and `CSEMIRBuilder`; compares `G_ADD` built as plain LLT, explicit SGPR regclass, and SGPR regbank forms.
- Dependencies/integration: depends on AMDGPU register-bank/register-class separation and GlobalISel CSE keying.
- Risks/study notes: key invariant is that CSE must not merge instructions with different vreg attribute semantics; second half ensures exact attribute matches do CSE successfully.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/DwarfRegMappings.cpp`
- Purpose: validates DWARF register-number mappings for AMDGPU across wave32/wave64 modes and triples.
- Important symbols/config: tests specific encoding ranges for PC, EXEC, SGPRs, VGPRs, and AGPRs; checks round-tripping via `getDwarfRegNum`/`getLLVMRegNum` and asserts subregisters have no DWARF encoding.
- Dependencies/integration: constructs `GCNSubtarget` from real target machines for `gfx1010` with `+wavefrontsize32` or `+wavefrontsize64`.
- Risks/study notes: boundary cases around `VGPR511`/`VGPR512` document ABI-visible numbering changes between wave modes.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/ExecMayBeModifiedBeforeAnyUse.cpp`
- Purpose: regression test that `execMayBeModifiedBeforeAnyUse` does not crash on irregular use-list patterns.
- Important symbols/config: creates one virtual SGPR def and several `S_NOP` users, then deliberately adds a duplicated implicit use to break a “continuous sequence of uses” assumption.
- Dependencies/integration: directly exercises machine-register-use walking logic in AMDGPU codegen utilities.
- Risks/study notes: result expectation is only “false and no crash”; this is robustness coverage for malformed or surprising MI use-ordering rather than semantic correctness of a normal path.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/GCNRegPressureTest.cpp`
- Purpose: checks `GCNDownwardRPTracker` behavior when traversing blocks containing only debug instructions or ending on debug values.
- Important symbols/config: `GCNRegPressureTest` uses `CodeGenTestBase`; MIR snippets are parsed, `LiveIntervals` computed, and register-pressure trackers advanced/reset with and without explicit live-in sets.
- Dependencies/integration: exercises interaction among MIR parser, live intervals, pressure tracking, and debug-only instruction handling.
- Risks/study notes: core invariant is that failure to reset on all-debug ranges should preserve live-in pressure and not mis-advance internal iterators.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/LiveRegUnits.cpp`
- Purpose: validates `LiveRegUnits` backward stepping around block VGPR save/restore pseudos.
- Important symbols/config: MIR models a save of a wide VGPR block, a clobbering `S_NOP`, and restore; test checks availability patterns for interleaved callee-saved and caller-saved VGPR ranges after successive backward steps.
- Dependencies/integration: uses `AMDGPUCodeGenTestBase`, `GCNSubtarget`, MIR parsing, and `LiveRegUnits`/register info.
- Risks/study notes: comments note a known conservative/unfortunate behavior before the save, where the whole saved block becomes unavailable regardless of CSR status; useful when diagnosing scavenging or allocation around block-save pseudos.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/PALMetadata.cpp`
- Purpose: tests `AMDGPUPALMetadata` handling of PAL pipeline YAML and deferred `MCExpr` resource-register values.
- Important symbols/config: fixture builds `GCNTargetMachine`, module, subtarget, machine function, and metadata object; tests call `setFromString`, `setRsrc2`, `resolvedAllMCExpr`, and `toString`.
- Dependencies/integration: depends on PAL metadata YAML schema, `MCContext` symbols/expressions, and calling-convention keyed resource register fields.
- Risks/study notes: behavior is OR-accumulation across preset, constant, and symbolic values; unresolved symbols intentionally suppress “fully resolved” state until symbol values are provided.

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/UniformityAnalysisTest.cpp`
- Purpose: ensures `UniformityInfo` conservatively treats IR values created after the analysis run as divergent.
- Important symbols/config: helper `computeUniformity` builds `DominatorTree`, `CycleInfo`, and `UniformityInfo`; test parses an AMDGPU kernel with uniform `inreg` args, then inserts a post-analysis `mul` via `IRBuilder`.
- Dependencies/integration: uses `TargetTransformInfo` from an AMDGPU target machine and generic uniformity analysis.
- Risks/study notes: this documents a cache/invalidation boundary: `UniformValues` are not updated for newly created IR, so callers must not assume post-analysis instructions inherit prior uniformity facts.

## `sources/llvm-project/llvm/unittests/Target/ARM/ARMSelectionDAGTest.cpp`
- Purpose: ARM analogue of the AArch64 DAG tests, focused here on known-bit reasoning for ARM NEON immediate OR/BIC vector operations.
- Important symbols/config: fixture builds an `armv7` `TargetMachine` with `cortex-a9` and `+neon`; tests synthesize `ARMISD::VORRIMM` and `ARMISD::VBICIMM` using encoded immediates from `ARM_AM::createVMOVModImm`.
- Dependencies/integration: touches generic `SelectionDAG` known-bits analysis plus ARM-specific immediate decoding and target opcodes.
- Risks/study notes: tests pin exact per-lane constant expansion for different `cmode` encodings; freeze coverage checks these ops remain analyzable after `FREEZE`.

## `sources/llvm-project/llvm/unittests/Target/ARM/CMakeLists.txt`
- Purpose: declares the ARM target-unit-test target and its backend dependencies.
- Important symbols/config: include dirs point at ARM backend source/generated output; link components include `ARMCodeGen`, desc/info, MIR parser, SelectionDAG, GlobalISel, and core codegen infrastructure.
- Dependencies/integration: `add_llvm_target_unittest(ARMTests ...)` groups machine-instr, size, and DAG tests into one binary.
- Risks/study notes: similar structure to AArch64 confirms these tests straddle MC, MIR, and DAG layers.

## `sources/llvm-project/llvm/unittests/Target/ARM/InstSizes.cpp`
- Purpose: validates ARM/Thumb `getInstSizeInBytes` for many pseudos and special instructions.
- Important symbols/config: `runChecks` builds synthetic MIR with constants and inline jump table; tests cover materialization pseudos, speculation barriers, SJLJ setjmp/longjmp variants, constpool/jumptable pseudos, `SPACE`, and inline asm sizing.
- Dependencies/integration: uses `ARMSubtarget`, `ARMBaseInstrInfo`, MIR parser, and Thumbv8.1-M target setup.
- Risks/study notes: sizes often reflect lowered sequences rather than a single encoding; inline asm tests show size accounting integrates assembler-estimated bytes, including branch-target operands.

## `sources/llvm-project/llvm/unittests/Target/ARM/MachineInstrTest.cpp`
- Purpose: large property test suite over ARM MVE/VFP instruction metadata flags in MC descriptors.
- Important symbols/config: local classifier lambdas enumerate expected opcodes for `DoubleWidthResult`, `HorizontalReduction`, `RetainsPreviousHalfElement`, `ValidForTailPredication`, side-effect expectations, and `VecSize` encoding.
- Dependencies/integration: uses `ARMSubtarget`, `MCInstrInfo`, `ARMII::TSFlags`, and the generated opcode set up to `ARM::INSTRUCTION_LIST_END`.
- Risks/study notes: this is a manual oracle over many opcodes, so it is brittle but high-value; it catches tablegen flag drift affecting tail-predication safety, side-effect modeling, and vector-size semantics.

## `sources/llvm-project/llvm/unittests/Target/CMakeLists.txt`
- Purpose: top-level dispatcher for per-target unittest subdirectories plus a target-machine options unittest.
- Important symbols/config: iterates `LLVM_TARGETS_TO_BUILD` and conditionally `add_subdirectory(${t})`; separately defines `TargetMachineCTests` linked against `Core`, `Target`, and all target codegen/desc/info aggregates.
- Dependencies/integration: this file is the fan-out point connecting enabled backend names to target-specific unittest trees.
- Risks/study notes: only directories matching enabled targets are included, so test availability is build-configuration dependent.

## `sources/llvm-project/llvm/unittests/Target/DirectX/CBufferDataLayoutTests.cpp`
- Purpose: exhaustive layout verification for DirectX constant-buffer legacy packing rules.
- Important symbols/config: helper `checkLegacyLayout` asserts byte sizes for scalar, vector, array, nested-array, struct, and nested-struct combinations over 16/32/64-bit element types; test runs it for both float and integer families.
- Dependencies/integration: uses `dxil::CBufferDataLayout` with an explicit `DataLayout` and `legacy` flag set true.
- Risks/study notes: expected sizes encode HLSL/DXIL-specific packing, not generic LLVM ABI layout; this file is effectively a reference corpus for constant-buffer packing edge cases.

## `sources/llvm-project/llvm/unittests/Target/DirectX/CMakeLists.txt`
- Purpose: declares the DirectX unittest target and required libraries.
- Important symbols/config: include dirs point at DirectX backend source/generated headers; link components include `DirectXCodeGen`, desc/info, DirectX IR passes, asm parser, MC, passes, and target parser.
- Dependencies/integration: `add_llvm_target_unittest(DirectXTests ...)` groups backend and analysis tests for DXIL/DirectX support.
- Risks/study notes: inclusion of `DirectXIRPasses` shows these tests cover both backend target code and IR-level DirectX analyses.

## `sources/llvm-project/llvm/unittests/Target/DirectX/PointerTypeAnalysisTests.cpp`
- Purpose: tests `PointerTypeAnalysis` inference of typed-pointer views from opaque-pointer IR usage patterns.
- Important symbols/config: parses small IR samples covering stores, loads, GEPs, constant-expression GEPs, indirect pointer loads, and no-op bitcasts; checks returned `PointerTypeMap` with `TypedPointerType` expectations using gMock matchers.
- Dependencies/integration: uses `DirectXIRPasses/PointerTypeAnalysis`, IR parser, and `TypedPointerType`.
- Risks/study notes: `DigressToi8` and mixed-use `bitcast` cases document conservative fallback and ambiguity handling; returned map includes functions, arguments, globals, and individual pointer-producing instructions/constexprs.

## `sources/llvm-project/llvm/unittests/Target/DirectX/RegisterCostTests.cpp`
- Purpose: basic sanity checks for DirectX register-class selection and trivial copy cost.
- Important symbols/config: fixture manually constructs a `DirectXTargetMachine`, retrieves `DirectXSubtarget`, allocates `DirectXTargetLowering`, and creates `DirectXInstrInfo`; tests query `getRepRegClassFor(MVT::i32)` and `getCopyCost()`.
- Dependencies/integration: uses DirectX target registration helpers, target lowering, instr info, and register info.
- Risks/study notes: lightweight coverage only; primarily guards against broken target setup or unexpected nontrivial copy-cost metadata.

## `sources/llvm-project/llvm/unittests/Target/DirectX/ResourceBindingAnalysisTests.cpp`
- Purpose: validates `DXILResourceBindingAnalysis` detection of implicit bindings and register-space overlap among DXIL resource-handle intrinsics.
- Important symbols/config: fixture owns `PassBuilder`, `ModuleAnalysisManager`, and `LLVMContext`, registers the analysis, and parses tiny IR modules; tests use `llvm.dx.resource.handlefrombinding` and `...handlefromimplicitbinding`.
- Dependencies/integration: depends on DXIL resource ABI conventions encoded in intrinsic operands and the module-analysis pipeline.
- Risks/study notes: overlap detection is range-based, so array bindings versus single resource bindings are both covered; exact-overlap and implicit-binding cases document two distinct analysis flags.
