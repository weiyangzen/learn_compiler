## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPromoteAlloca.cpp`
- Purpose: function-level AMDGPU IR pass implementation that eliminates eligible `alloca`s either by scalar/vectorizing them into SSA values or by moving per-workitem storage into LDS (`addrspace(3)` local memory). It exposes two modes: vector-only early pass and vector+LDS later pass.
- Key controls/config: command-line knobs `disable-promote-alloca-to-vector`, `disable-promote-alloca-to-lds`, `amdgpu-promote-alloca-to-vector-limit`, `...-max-regs`, `...-vgpr-ratio`, and `promote-alloca-vector-loop-user-weight`. Per-function attributes can override vector-reg and VGPR-ratio limits.
- Core analysis state: `AllocaAnalysis` records derived pointers, users, profitability score, vector plan (`Vector.Ty`, GEP index mapping, transfer info), and LDS eligibility/worklist. `collectAllocaUses` rejects escaping pointers, mixed-object `select`/`phi`, large/complex PHIs, and tracks pointer-derived users transitively through GEP/select/phi chains.
- Vector path: `getVectorTypeForAlloca`, `analyzePromoteToVector`, `computeGEPToVectorIndex`, `promoteAllocaUserToVector`, and `promoteAllocaToVector`. The pass only accepts simple loads/stores, supported memsets/transfers, removable assumes/objectsize, and GEPs reducible to `((A * stride) >> shift) + B`. Promotion uses `SSAUpdater` plus per-block placeholders to synthesize SSA current-values and then erases old memory ops/GEPs/alloca.
- LDS path: `analyzePromoteToLDS`, `hasSufficientLocalMem`, `tryPromoteAllocaToLDS`, and deferred memcpy/memmove fixup. Eligibility is limited to kernel calling conventions, non-volatile memory ops, bounded inbounds GEPs, and promotable intrinsics. Local memory budgeting accounts for existing LDS globals, alignment padding estimates, occupancy-derived limits, and rejects external unsized LDS.
- AMDGPU integration: queries subtarget occupancy/VGPR limits (`getMaxVGPRs`), wave size/LDS capacity, workitem ids, and dispatch packet fields for local size Y/Z under HSA. LDS promotion materializes an internal local-address-space global sized by workgroup size and indexes it with linearized thread id.
- Risks/edge cases: LDS size estimation is explicitly approximate and order-dependent; vector promotion is intentionally conservative around PHIs/selects, non-power-of-two dynamic subvector extraction, aggregate accesses, and non-constant/misaligned transfers; comments note dangling pointers in `Allocas` after successful vector promotion and several TODO/FIXME areas around broader support and padding accuracy.
- Study notes: this file is the main IR-level alloca elimination point for AMDGPU after SROA. Read `scoreAlloca`, `run`, `analyzePromoteToVector`, and `tryPromoteAllocaToLDS` together to understand profitability ordering, budget consumption, and why vectorization is preferred over LDS.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPromoteKernelArguments.cpp`
- Purpose: function pass that recursively upgrades kernel pointer arguments and derived loaded pointers from flat/generic to global address space when memory-clobber analysis says the loaded pointer remains unmodified before use.
- Main state: `MemorySSA *MSSA`, `AliasAnalysis *AA`, `Instruction *ArgCastInsertPt`, and worklist `Ptrs`. `run` seeds the worklist with kernel arguments in flat/global/constant AS and iteratively calls `promotePointer`.
- Traversal logic: `enqueueUsers` walks uses through `load`, `gep`, `addrspacecast`, and `bitcast`. For loads whose pointer operand still strips back to the tracked base and is not clobbered (`AMDGPU::isClobberedInFunction`), it queues the load result for recursive promotion.
- Promotion behavior: `promoteLoad` only tags simple loads with `"amdgpu.noclobber"` metadata. `promotePointer` inserts `addrspacecast` flat->global and then global->flat, replacing original uses with the cast-back except inside the cast itself; later inference passes are expected to fold/rewrite the address space more aggressively.
- Integration role: this is kernel-entry-only IR preparation for later AMDGPU address-space inference and optimization. It preserves all analyses except CFG/MemorySSA nuances in the new PM wrapper.
- Risks/limits: only simple loads are tagged/promoted, recursion only follows a narrow use set, and the transformation relies on later `InferAddressSpaces`-style cleanup rather than directly rewriting all consumers. Incorrect clobber reasoning would be high impact, so the pass stays conservative.
- Study notes: the essential pattern is “mark non-clobbered loaded pointers, wrap flat pointers in global/flat casts, then let later passes canonicalize.” `getInsertPt` matters because casts are inserted after static allocas but before dynamic ones.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankCombiner.cpp`
- Purpose: post-regbankselect GlobalISel combiner for AMDGPU generic machine instructions. It performs bank-aware combines once register banks are known, with generated matcher support from `AMDGPUGenRegBankGICombiner.inc`.
- Main implementation: `AMDGPURegBankCombinerImpl` derives from `Combiner`, owns subtarget/register-bank/TRI/TII references plus `CombinerHelper`, and overrides `tryCombineAll`. The pass wrapper configures one-pass combining, no full DCE, and optional dominator-tree use outside `-O0`.
- Important custom combines:
  - min/max chains to `G_AMDGPU_{S,U,F}MED3` via `matchMed`, `matchIntMinMaxToMed3`, `matchFPMinMaxToMed3`
  - floating clamp folding via `matchFPMinMaxToClamp`, `matchFPMed3ToClamp`, `applyClamp`
  - zexted shift-amount canonicalization in `applyCanonicalizeZextShiftAmt`
  - D16 packed load formation in `combineD16Load` / `applyD16Load`
- Bank-sensitive helpers: `isVgprRegBank` and `getAsVgpr` ensure med3 operands are in VGPRs, reusing or inserting `COPY`s as needed. Some combines require VGPR destinations or specific scalar widths/subtarget features such as `hasMed3_16()`.
- Semantic constraints: floating combines explicitly reason about IEEE mode, DX10 clamp mode, NaN/SNaN behavior, inline-constant profitability, and known-not-NaN facts from `GISelValueTracking`. This is not just algebraic folding; it is ISA-mode-aware.
- Integration role: this sits after register bank assignment and before final instruction selection, cleaning up generic MIR into AMDGPU-specific generic ops that select better.
- Risks/limits: correctness depends on fast-math/value-tracking predicates and mode bits from `SIMachineFunctionInfo`; some combines are purposely blocked for unsupported vector widths/types or non-inlineable single-use constants; fixed-point iteration is disabled, so opportunities created by one combine may not cascade further in this pass.
- Study notes: focus on the custom non-generated methods; the generated combiner handles rule plumbing, while the handwritten logic explains AMDGPU-specific profitability and semantic guards.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalize.cpp`
- Purpose: machine-function pass that repairs generic MIR after AMDGPU register bank selection when a chosen bank assignment still cannot directly select. It uses uniformity information to decide whether to keep values in SGPRs, move to VGPRs, or lower via waterfalling/splitting.
- Pipeline role: this runs after regbankselect, before instruction selection. It requires `TargetPassConfig`, `GISelCSEAnalysisWrapperPass`, and `MachineUniformityAnalysisPass`, and explicitly clears the `NoPHIs` property because waterfall expansion can introduce PHIs.
- Rule dispatch: `getRules` caches `RegBankLegalizeRules` per GPU generation, refreshing embedded references to current `ST`/`MRI`. `runOnMachineFunction` gathers all pre-isel instructions and calls `RegBankLegalizeHelper::findRuleAndApplyMapping` for each.
- Cleanup combiner: `AMDGPURegBankLegalizeCombiner` performs post-legalization fixes for awkward S1 cases:
  - eliminates some `READANYLANE` + `COPY` sequences by forwarding underlying VGPR values or rebuilding a bitcast in VGPR space
  - lowers SGPR `s1` to VCC copy via `G_AMDGPU_COPY_VCC_SCC`
  - folds `G_ANYEXT` of `G_TRUNC` back to simpler copies/unmerges/merges
- Important invariants: the final assert forbids remaining virtual registers with SGPR bank and `LLT::scalar(1)`. Comments document expected allowed residual S1 forms and why a plain divergent-to-uniform `COPY` should not survive.
- Risks/limits: pass hard-fails if any pre-isel instruction has no applicable rule; waterfall/copy cleanup assumes uniformity analysis and upstream legalization created recognizable forms; some transformations depend on virtual-register-only assumptions.
- Study notes: read this file as orchestration around `RegBankLegalizeHelper`. The most informative local logic is the S1 cleanup combiner, which documents the intended end-state after rule-based legalization.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.cpp`
- Purpose: concrete lowering engine behind AMDGPU register-bank legalization rules. It maps rule-selected operand bank/type requirements onto MIR edits and, when necessary, replaces unsupported generic ops with bank-compatible instruction sequences.
- Entry flow: `findRuleAndApplyMapping` fetches a rule set, selects a `RegBankLLTMapping`, applies destination and source mappings (`applyMappingDst` / `applyMappingSrc`), accumulates waterfall requirements in `WaterfallInfo`, then invokes `lower`.
- Waterfall support: `executeInWaterfallLoop` expands divergent VGPR operands needed in SGPR form into a loop over distinct lane values using `READFIRSTLANE`, equality comparisons, ballot, save/restore `EXEC`, and `SI_WATERFALL_LOOP`. It can wrap single instructions or larger call-stack-adjustment ranges.
- Major lowering families:
  - load reshaping: `splitLoad`, `widenLoad`, `widenMMOToS32`
  - boolean/VCC/legal-ext lowering: `lowerVccExtToSel`, `UniExtToSel`, `VgprToVccCopy`
  - bitfield and arithmetic decomposition: `lowerV_BFE`, `lowerS_BFE`, `lowerUniMAD64`, `lowerSplitTo32`, `lowerSplitTo32Mul`, `lowerSplitTo16`, `lowerSplitTo32Select`, `lowerSplitTo32SExtInReg`, `lowerSplitBitCount64To32`
  - packed/unpacked uniform SGPR vector handling: `unpack{Z,S,A}Ext`, `lowerUnpackBitShift`, `lowerUnpackMinMax`, `lowerUnpackAExt`
  - vector-element fallback: `lowerExtrVecEltToSel`, `lowerExtrVecEltTo32`, `lowerInsVecEltToSel`, `lowerInsVecEltTo32`
  - abs lowering: `lowerAbsToNegMax`, `lowerAbsToS32`
  - image/BVH resource operand rebanking: `applyRegisterBanksVgprWithSgprRsrc`
- Mapping mechanics: `getTyFromID`, `getBTyFromID`, and `getRegBankFromID` decode rule IDs into LLTs/banks. `applyMappingDst` may rewrite defs to temporary VCC/SGPR/VGPR/AGPR forms and insert recovery copies or readanylane materialization. `applyMappingSrc` inserts copies, extends, readfirstlane, or marks operands for waterfall.
- Integration role: this is the AMDGPU-specific bridge between abstract register-bank rules and realizable MIR, using `MachineUniformityInfo`, `RegisterBankInfo`, subtarget features, and generic MIR builder/CSE infrastructure.
- Risks/limits: many paths assume exact type shapes and bank assignments with heavy `assert` usage; unsupported cases call `reportGISelFailure`; some lowering choices are explicitly conservative or TODO-marked (for example AGPR support in waterfalling, richer load shapes, and some optimization opportunities).
- Study notes: the highest-value functions are `executeInWaterfallLoop`, `applyMappingDst`, `applyMappingSrc`, and `lower`. The rest are targeted legalization recipes keyed by `RegBankLLTMapping::LoweringMethod`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalizeHelper.h`
- Purpose: declaration surface for the AMDGPU register-bank legalization helper and its waterfall metadata. It defines the API used by `AMDGPURegBankLegalize.cpp`.
- Important types: `WaterfallInfo` stores the SGPR-required divergent operand set and instruction range `[Start, End)` to wrap in a waterfall loop. `RegBankLegalizeHelper` owns machine-function, subtarget, MRI, uniformity info, RBI, remark emitter, rule table, bank pointers, and a large library of lowering helpers.
- Embedded configuration/constants: many canonical LLTs are predeclared (`S1/S16/S32/...`, `V2S16`, `V4S32`, pointer LLTs, etc.) plus convenient `VRegAttrs` for common SGPR/VGPR/VCC forms. These constants make the `.cpp` lowering code concise and bank-explicit.
- Public API: constructor plus `findRuleAndApplyMapping`. All other methods are private implementation details for applying rule IDs, executing waterfall loops, reshaping loads, lowering specific op families, and rebanking special instructions.
- Integration role: this header is purely internal to the AMDGPU backend’s GlobalISel legalization path; it couples strongly to `AMDGPURegBankLegalizeRules.h`, generic MIR classes, and machine optimization remark infrastructure.
- Risks/study notes: the breadth of helpers here signals that rule-driven legalization is extensive and type/bank specific. For navigation, use the method groups: mapping application, waterfall handling, generic load helpers, then opcode-family lowerings.
