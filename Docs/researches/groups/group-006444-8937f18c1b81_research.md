## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.cpp`
- **Purpose:** Central AMDGPU backend orchestration file. It initializes AMDGPU/R600 targets, defines legacy and new-pass-manager codegen pipelines, selects schedulers/register allocators, owns target-machine behavior such as address-space assumptions, and handles MIR YAML conversion/parsing for `SIMachineFunctionInfo`.
- **Important symbols/configuration:** `AMDGPUCodeGenPassBuilder`, `AMDGPUTargetMachine`, `GCNTargetMachine`, `AMDGPUPassConfig`, `GCNPassConfig`; many `cl::opt` toggles gate IR/machine passes (`EnableVOPD`, `EnableLowerModuleLDS`, `EnableUniformIntrinsicCombine`, regalloc knobs, scheduler strategy knobs). `validateRegAllocOptions()` rejects unsupported NPM regalloc combinations and legacy/NPM mixing.
- **Dependencies:** Pulls in nearly the full AMDGPU backend surface: instruction selection, schedulers, regalloc helpers, LDS/kernel-arg lowering, uniformity, alias analysis, TTI, MIR parser, and general LLVM codegen/IPO/scalar passes. Scheduler creation depends on `GCNSubtarget`; address-space reasoning depends on `AMDGPUBaseInfo`.
- **Integration role:** This is the pipeline glue between LLVM IR optimization and final machine emission. It registers AMDGPU-specific passes with both pass managers, maps per-function attributes like `amdgpu-sched-strategy`, chooses SGPR/VGPR/WWM allocators, and inserts AMDGPU-specific machine passes at precise pre/post-RA points. `splitModule()` exposes AMDGPU module partitioning via `AMDGPUSplitModulePass`.
- **Risks:** Behavior is highly flag-sensitive; many hidden options can alter legality/perf. Legacy and NPM pipelines are intentionally duplicated but must stay semantically aligned. Register allocation is nonstandard and split across SGPR/VGPR/WWM phases, so reordering can break spill lowering or WWM handling. MIR YAML parsing includes register-class validation but many defaults are subtarget-sensitive.
- **Study notes:** Trace `addIRPasses`, `addCodeGenPrepare`, `addPreISel`, regalloc methods, and `addPreEmitPass` first; those define backend phase order. The scheduler selection path is split between function attributes and command-line state. Address-space helpers (`getAssumedAddrSpace`, `getPredicatedAddrSpace`) feed generic LLVM address-space inference/canonicalization.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.h`
- **Purpose:** Declares the AMDGPU target-machine hierarchy plus legacy pass-config entry points.
- **Important symbols/configuration:** `AMDGPUTargetMachine` exposes object-file lowering, pass-builder callback registration, alias-analysis registration, address-space semantics, module splitting, and machine scheduler creation. `GCNTargetMachine` adds GCN subtarget caching, TTI, pipeline building, MIR YAML hooks, and post-machine scheduling. `AMDGPUPassConfig` provides shared legacy-PM helpers.
- **Dependencies:** Depends on `GCNSubtarget`, `CodeGenTargetMachineImpl`, `TargetPassConfig`, and MIR/YAML interfaces from LLVM codegen.
- **Integration role:** This header is the public interface consumed by the rest of the AMDGPU backend; the `.cpp` supplies all behavioral policy.
- **Risks:** Static booleans (`EnableFunctionCalls`, `EnableObjectLinking`, `EnableLowerModuleLDS`) are global mutable backend state rather than per-instance config, so reasoning about cross-compilation contexts requires care.
- **Study notes:** Useful map for locating virtual hooks implemented in the `.cpp`: scheduler selection, TTI, codegen pipeline, MIR serialization, and address-space policy.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetObjectFile.cpp`
- **Purpose:** AMDGPU ELF section-placement customizations.
- **Important symbols/configuration:** `SelectSectionForGlobal()` redirects readonly globals into `TextSection` when `AMDGPU::isReadOnlySegment(GO)` and the triple requires constants in text. `getExplicitSectionGlobal()` reclassifies `.AMDGPU.comment.*` sections as metadata.
- **Dependencies:** Uses `AMDGPUBaseInfo` helpers plus `TargetLoweringObjectFileELF`.
- **Integration role:** Affects emitted ELF layout and section semantics for constants and explicit AMDGPU metadata sections.
- **Risks:** Section selection is narrow and target-triple dependent; changes here can affect linker/tooling expectations for readonly data and AMDGPU metadata.
- **Study notes:** This file is intentionally small; the interesting policy lives in `AMDGPUBaseInfo` predicates it calls.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetObjectFile.h`
- **Purpose:** Declares the AMDGPU ELF object-file lowering subclass.
- **Important symbols/configuration:** `AMDGPUTargetObjectFile : TargetLoweringObjectFileELF` overrides only global section selection hooks.
- **Dependencies:** Just LLVM object-file lowering base classes.
- **Integration role:** Header bridge used by `AMDGPUTargetMachine` when constructing `TLOF`.
- **Risks:** None visible beyond standard section-placement ABI sensitivity.
- **Study notes:** Minimal surface; all meaningful behavior is in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.cpp`
- **Purpose:** Implements AMDGPU/GCN-specific `TargetTransformInfo` heuristics: unrolling, vectorization legality/costing, intrinsic lowering cost models, divergence/uniformity semantics, inlining heuristics, memcpy lowering, shuffle costs, LSR heuristics, and launch-bound reporting.
- **Important symbols/configuration:** `AMDGPUTTIImpl` provides common loop-unroll policy. `GCNTTIImpl` carries most backend-specific cost logic. Hidden knobs tune unroll thresholds, inline heuristics, memcpy unroll factor, and BB caps. Cost helpers like `getFullRateInstrCost`, `get64BitInstrCost`, `getScalingFactorCost`, and divergence predicates (`isSourceOfDivergence`, `isAlwaysUniform`) are central.
- **Dependencies:** Relies heavily on `GCNSubtarget`, `SITargetLowering`, `SIModeRegisterDefaults`, IR pattern matching, `UniformityAnalysis` semantics, and AMDGPU address-space constants. Many decisions depend on subtarget features such as packed FP32, VOP3P, full-rate FP64, prefetch, scale-offset support, and globally addressable scratch.
- **Integration role:** Feeds generic LLVM optimization passes with AMDGPU-aware profitability/legality answers. This directly shapes loop unrolling, vectorization, inlining, memory intrinsic lowering, divergence handling, and address-space simplification.
- **Risks:** The file encodes many microarchitecture heuristics and approximations; stale feature assumptions can silently mis-tune generic optimizations. Divergence/uniformity rules are correctness-sensitive where they inform transforms around control flow and lane semantics. Cost models intentionally “lie” in places to steer vectorizers, so downstream behavior may be non-obvious.
- **Study notes:** Start with `getUnrollingPreferences`, `getArithmeticInstrCost`, `getIntrinsicInstrCost`, `isSourceOfDivergence`, `isAlwaysUniform`, and `areInlineCompatible`. The `CommonTTI` split means some loop heuristics are shared while GCN-specific logic layers on top. Address-space-aware rewrites for intrinsics are concentrated in `collectFlatAddressOperands` and `rewriteIntrinsicWithAddressSpace`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUTargetTransformInfo.h`
- **Purpose:** Declares AMDGPU-specific TTI implementations and their override surface.
- **Important symbols/configuration:** `AMDGPUTTIImpl` handles common unroll/peel/memintrinsic thresholds; `GCNTTIImpl` declares the large GCN cost/uniformity API surface, including divergence checks, vector/memory cost modeling, inlining controls, intrinsic simplification hooks, and LSR preferences.
- **Dependencies:** Builds on `BasicTTIImplBase`, AMDGPU address-space definitions, and forward declarations for inliner/InstCombine-related types.
- **Integration role:** Header contract used by `GCNTargetMachine::getTargetTransformInfo`.
- **Risks:** Large override surface means backend behavior is spread across many generic LLVM optimization queries; interface drift against the implementation would be costly.
- **Study notes:** Good checklist for what the `.cpp` customizes: vectorization, unrolling, divergence, inlining, memory ops, shuffles, and address-space reasoning.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUniformIntrinsicCombine.cpp`
- **Purpose:** Function pass that simplifies specific AMDGPU intrinsics when arguments are statically uniform.
- **Important symbols/configuration:** `optimizeUniformIntrinsic()` handles `amdgcn_permlane64`, `amdgcn_readlane`, `amdgcn_ballot`, and `amdgcn_wave_shuffle`. `isDivergentUseWithNew()` augments `UniformityInfo` with a local tracker so newly created instructions can participate in the same run.
- **Dependencies:** Requires `UniformityAnalysis`; legacy form also requires `TargetPassConfig`. Uses IR mutation helpers and pattern matching for `icmp` folding around ballot.
- **Integration role:** It is inserted from target-machine pipeline setup and reduces unnecessary lane/shuffle intrinsics before instruction selection, relying on later backend fixes (`v_readfirstlane` insertion for convergent consumers) if static uniformity becomes insufficient.
- **Risks:** The transform assumes dynamic uniformity correctness is preserved even if static uniformity reasoning later changes. Ballot simplification only rewrites certain `icmp` patterns; partial use patterns may leave mixed results. Rewriting `wave_shuffle` to `readlane` depends on exact signature compatibility.
- **Study notes:** The key semantic choice is deliberate non-folding of `readfirstlane` with uniform inputs, because frontends may use it to force SGPR copies and avoid waterfall loops.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.cpp`
- **Purpose:** Specialized exit-node unification pass for AMDGPU, designed to make structurization tractable without collapsing uniformly reached exits unnecessarily.
- **Important symbols/configuration:** `AMDGPUUnifyDivergentExitNodesImpl::run`, `isUniformlyReached`, `unifyReturnBlockSet`, `createDummyReturnBlock`, and `handleNBranch`. The pass inspects postdominator roots and `UniformityInfo` to decide whether exits are divergent.
- **Dependencies:** Uses dominator/postdominator trees, uniformity analysis, `TargetTransformInfo`, CFG simplification utilities, and `amdgcn_unreachable` intrinsic generation.
- **Integration role:** Runs before `StructurizeCFG` in both legacy and NPM AMDGPU pipelines. It rewrites multiple returns/unreachables/loop-exit shapes into a form the structurizer and control-flow annotator can handle.
- **Risks:** Transforming `unreachable` into a return with `poison` return value plus `amdgcn_unreachable` is semantically delicate but necessary for structurizer limitations. CFG and dominator preservation are only partial; comments note missing PDT preservation. The pass currently unifies all exits once any divergent exit exists, which is broader than ideal.
- **Study notes:** The motivating constraint is backend structurization, not generic CFG normalization. Pay attention to how infinite loops and `callbr`/conditional exits get dummy return edges.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.h`
- **Purpose:** Declares the new-pass-manager wrapper for divergent-exit unification.
- **Important symbols/configuration:** `AMDGPUUnifyDivergentExitNodesPass` with `run(Function &, FunctionAnalysisManager &)`.
- **Dependencies:** Depends only on `AMDGPU.h` for pass mixin support in this snippet.
- **Integration role:** Thin NPM entry point; real logic is in the `.cpp`.
- **Risks:** None visible in the header.
- **Study notes:** Minimal declaration file.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.cpp`
- **Purpose:** Machine-function pass for GFX12 SGPR-read hazard mitigation via inserted `S_WAITCNT_DEPCTR` and optional `DS_NOP` culls.
- **Important symbols/configuration:** `AMDGPUWaitSGPRHazards` internal engine, `HazardState`, `BlockHazardState`, `runOnMachineBasicBlock`, `mergeConsecutiveWaitAlus`, and `updateGetPCBundle`. Hidden options control enablement and culling behavior at function boundaries or memory waits. Hazard tracking distinguishes SALU-written SGPRs, VALU-written SGPRs, VCC source, tracked SGPR banks, and active flat instructions.
- **Dependencies:** Depends on `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, depctr encoding/decoding helpers from `AMDGPU::DepCtr`, and machine CFG iteration/fixed-point propagation.
- **Integration role:** Runs late in machine codegen (`addPreEmitPass`) after post-RA scheduling/hazard handling, inserting explicit waits that hardware requires for VALU reads of recently written SGPRs.
- **Risks:** This is correctness-sensitive hardware hazard logic. The analysis is a forward dataflow fixed point over merged predecessor states; mistakes in merge monotonicity or tracked-register classification could under-insert waits. Cull heuristics intentionally trade correctness-neutral state reset for performance/compile-time policy and are sensitive to call boundaries, FLAT ops, and bundles like `S_GETPC_B64`.
- **Study notes:** The key model is “tracked SGPR pair banks read by VALU”; only those participate in future hazards. Existing wait instructions and memory ops clear subsets of hazard state. The pass performs a non-emitting analysis phase, then a second emission phase that assumes state convergence.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.h`
- **Purpose:** Declares the NPM machine pass wrapper for SGPR hazard waits.
- **Important symbols/configuration:** `AMDGPUWaitSGPRHazardsPass::run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- **Dependencies:** Only `MachinePassManager` in the visible code.
- **Integration role:** Header hook used by target pipeline assembly.
- **Risks:** None visible in the declaration.
- **Study notes:** The actual pass algorithm is entirely private to the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.cpp`
- **Purpose:** Small utility implementation for wait-counter enumeration and encoding/decoding helpers.
- **Important symbols/configuration:** `inst_counter_types`, `getInstCounterName`, `decodeWaitcnt`, `encodeWaitcnt`, plus gfx12 split-counter helpers `decodeLoadcntDscnt`, `decodeStorecntDscnt`, `encodeLoadcntDscnt`, `encodeStorecntDscnt`.
- **Dependencies:** Wraps lower-level encoding helpers from `AMDGPUBaseInfo`.
- **Integration role:** Shared utility layer for passes/assemblers that need symbolic `s_waitcnt` manipulation.
- **Risks:** Counter naming/encoding must stay synchronized with ISA-version-specific helper logic elsewhere.
- **Study notes:** This file is mostly adapter code; the real bitfield semantics live in the parser/base-info helpers it calls.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.h`
- **Purpose:** Declares symbolic wait-counter types plus the `Waitcnt` helper value object.
- **Important symbols/configuration:** `InstCounterType` spans legacy counters (`LOAD_CNT`, `DS_CNT`, `EXP_CNT`, `STORE_CNT`) and gfx12+/expert counters (`SAMPLE_CNT`, `BVH_CNT`, `KM_CNT`, `X_CNT`, `ASYNC_CNT`, `VA_VDST`, `VM_VSRC`). `Waitcnt` stores all counters, supports “don’t care” via `~0u`, combines waits by per-counter min, and exposes queries like `hasWaitDepctr()`.
- **Dependencies:** Uses LLVM enum iteration support, debug/raw_ostream, and target parser `IsaVersion`.
- **Integration role:** Canonical in-memory representation for `s_waitcnt`/related wait instructions across multiple ISA generations.
- **Risks:** The type allows counters that may be meaningless on some generations; callers must know whether they are in pre-gfx12 or gfx12+ mode. `combined()` assumes both operands target the same counter model.
- **Study notes:** Useful abstraction boundary: most code should manipulate `Waitcnt` semantically rather than raw encoded immediates.
