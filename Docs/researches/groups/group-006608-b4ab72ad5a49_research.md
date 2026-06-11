## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySetP2AlignOperands.cpp`
Purpose: late `MachineFunctionPass` that rewrites WebAssembly load/store `p2align` immediate operands from the ISel placeholder `0` to the actual log2 alignment from the instruction’s single `MachineMemOperand`.

Important symbols/configuration:
- `WebAssemblySetP2AlignOperands : MachineFunctionPass`
- `rewriteP2Align(MachineInstr&, unsigned OperandNo)`
- Pass registration via `INITIALIZE_PASS` and factory `createWebAssemblySetP2AlignOperands()`
- `DEBUG_TYPE = "wasm-set-p2align-operands"`

Dependencies:
- Uses `WebAssembly::getNamedOperandIdx`, `WebAssembly::GetDefaultP2Align`, `WebAssembly::OPERAND_P2ALIGN`
- Relies on `MachineMemOperand::getAlign/getSize`, `Log2`, and LLVM pass infrastructure

Integration role:
- Runs after instruction selection to materialize alignment immediates before later MIR/WebAssembly lowering passes consume them.
- Preserves CFG and explicitly preserves `MachineBlockFrequencyInfo` and dominators metadata.

Risks:
- Heavy use of `assert` means malformed producer passes or nonconforming instructions fail only in asserts-enabled builds.
- Assumes exactly one mem operand and natural default alignment sizing; unusual pseudo-instructions would violate invariants.
- Clamps “supernatural” alignment down to the opcode default, so extra alignment information is intentionally discarded.

Study notes:
- This is a narrow correctness/encoding fixup pass, not an optimizer.
- The placeholder `0` convention is part of the contract with ISel.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.cpp`
Purpose: implementation of region queries used by CFG sorting/stackification, abstracting over both loops and WebAssembly exception regions.

Important symbols/configuration:
- Explicit specialization `ConcreteSortRegion<MachineLoop>::isLoop() -> true`
- `SortRegionInfo::getRegionFor`
- `SortRegionInfo::getBottom` overloads for `SortRegion`, `MachineLoop`, and `WebAssemblyException`

Dependencies:
- `MachineLoopInfo` and `WebAssemblyExceptionInfo`
- Uses header dominance relationships implicitly through `contains`/region header rules, not explicit dominator queries here

Integration role:
- Chooses the smallest containing structural region for an MBB.
- Computes a “bottom” block for discontiguous regions, supporting CFG ordering and later structured control-flow emission.

Risks:
- Region nesting logic is subtle: exceptions may contain loop headers, but `MachineLoop` membership is not equivalent to dominance closure.
- `getBottom(const MachineLoop*)` compensates for `MachineLoop` not containing all dominated blocks by recursively consulting exception regions on EH pads; this is easy to regress.
- Relies on stable `MachineBasicBlock::getNumber()` ordering semantics.

Study notes:
- The comments document a key invariant: subregion relationships are judged by header domination, not container block lists alone.
- The loop/exception asymmetry is central to understanding WebAssembly CFG stackification behavior.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySortRegion.h`
Purpose: declares the region abstraction layer used by WebAssembly CFG sorting and stackification.

Important symbols/configuration:
- Abstract interface `SortRegion`
- Template wrapper `ConcreteSortRegion<T>`
- `SortRegionInfo` holding `MachineLoopInfo`, `WebAssemblyExceptionInfo`, and memoization maps for wrapped regions

Dependencies:
- Forward declarations for `MachineBasicBlock`, `MachineLoop`, `WebAssemblyException`
- Uses `DenseMap`, `ArrayRef`, and `iterator_range`

Integration role:
- Provides a common API over loop and exception regions so downstream passes can reason about structured regions without duplicating logic.
- Caches wrapper objects per underlying region pointer.

Risks:
- `ConcreteSortRegion<T>::isLoop()` defaults to `false`; correctness depends on the explicit specialization in the `.cpp`.
- `blocks()` assumes the wrapped type exposes compatible block iteration returning `ArrayRef<MachineBasicBlock*>`.
- Lifetime of cached keys depends on `MLI`/`WEI` ownership staying valid.

Study notes:
- `SortRegionInfo` is “LoopInfo-like” but for mixed structural regions.
- The public API is intentionally small: smallest containing region + bottom block queries.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.cpp`
Purpose: implements WebAssembly subtarget initialization, feature dependency normalization, and GlobalISel support object construction.

Important symbols/configuration:
- `initializeSubtargetDependencies(StringRef CPU, StringRef FS)`
- Constructor builds `InstrInfo`, `TLInfo`, `CallLoweringInfo`, `Legalizer`, `RegBankInfo`, `InstSelector`
- `enableAtomicExpand`, `enableMachineScheduler`, `useAA`, GlobalISel getter methods
- Auto-generated subtarget tables via `WebAssemblyGenSubtargetInfo.inc`

Dependencies:
- Generated subtarget parser `ParseSubtargetFeatures`
- WebAssembly GISel components: `WebAssemblyCallLowering`, `WebAssemblyLegalizerInfo`, `WebAssemblyRegisterBankInfo`
- `WebAssemblyTargetMachine` for instruction selector construction

Integration role:
- Normalizes feature implications after parsing feature strings:
  - `bulk-memory => bulk-memory-opt`
  - `gc => reference-types`
  - `reference-types => call-indirect-overlong`
- Acts as the per-feature-set backend capability object used by lowering, isel, scheduling policy, and TTI.

Risks:
- Feature implication logic mutates the feature bitset after parse; any missing implication here can desynchronize boolean fields and `MCSubtargetInfo` bits.
- Machine scheduler is hard-disabled; performance tradeoffs are encoded here, not derived from cost models.
- `enableAtomicExpand` flips behavior entirely based on `hasAtomics()`.

Study notes:
- This file is the concrete bridge between tblgen-generated feature parsing and hand-written WebAssembly backend policy.
- Subtarget construction eagerly prepares both SelectionDAG and GlobalISel plumbing.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.h`
Purpose: declares WebAssembly target feature state, lowering objects, and subtarget query APIs.

Important symbols/configuration:
- Feature booleans such as `HasAtomics`, `HasGC`, `HasTailCall`, `HasReferenceTypes`
- `SIMDEnum` with `NoSIMD`, `SIMD128`, `RelaxedSIMD`
- Core backend members: `FrameLowering`, `InstrInfo`, `TSInfo`, `TLInfo`
- Public predicates used by TableGen patterns, e.g. `hasSIMD128()`, `hasAddr64()`, `hasMultivalue()`

Dependencies:
- Includes WebAssembly lowering/instr/frame info headers
- Inherits generated `WebAssemblyGenSubtargetInfo`

Integration role:
- Central source of subtarget capability checks for instruction definitions, lowering, TTI, and pass decisions.
- Exposes GlobalISel interfaces via `getCallLowering`, `getInstructionSelector`, `getLegalizerInfo`, `getRegBankInfo`.

Risks:
- Boolean feature storage is extensive and hand-maintained; drift with generated feature definitions is possible.
- `SIMDLevel` encodes ordering semantics (`RelaxedSIMD >= SIMD128`) that callers rely on indirectly.
- `getRegisterInfo()` delegates through `InstrInfo`, so initialization order matters.

Study notes:
- The header shows which features are modeled as first-class backend predicates.
- `ParseSubtargetFeatures` is generated, but all downstream querying is through this class.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.cpp`
Purpose: main WebAssembly backend target-machine implementation, backend pass registration, target option setup, feature coalescing/stripping, and pass pipeline definition.

Important symbols/configuration:
- CLI options:
  - `wasm-disable-explicit-locals`
  - `enable-emscripten-cxx-exceptions`
  - `enable-emscripten-sjlj`
  - `wasm-enable-eh`
  - `wasm-enable-sjlj`
  - `wasm-use-legacy-eh`
- `LLVMInitializeWebAssemblyTarget()`
- `basicCheckForEHAndSjLj(TargetMachine*)`
- `WebAssemblyTargetMachine` ctor/dtor and subtarget lookup methods
- Nested `CoalesceFeaturesAndStripAtomics : ModulePass`
- Nested `WebAssemblyPassConfig : TargetPassConfig`

Dependencies:
- Large integration surface: pass registry, GlobalISel, MIR YAML, IR passes, CodeGen passes, WebAssembly-specific lowering/CFG/debug/stackification passes
- Uses `WebAssemblyFeatureKV` for serialized feature strings
- Uses `LowerAtomicPass`, thread-local stripping, and module flags

Integration role:
- Registers the target and every WebAssembly backend pass.
- Enforces EH/SjLj flag compatibility and wires `TargetOptions` invariants.
- Forces WebAssembly-specific codegen defaults: trap lowering, function/data sections, unique section names.
- Coalesces per-function feature sets into one module-wide feature string and strips atomics/TLS when unsupported.
- Defines the full pass pipeline from IR preparation through final MC-lowering prepass.

Risks:
- `CoalesceFeaturesAndStripAtomics::runOnModule` always returns `true`; conservative but can perturb pass manager invalidation/optimization assumptions.
- Feature coalescing removes per-function `target-cpu` and `target-features`, intentionally flattening heterogeneity.
- Atomics/TLS stripping is bidirectionally coupled: if one is stripped and the other was not, it strips the other too for safety.
- EH/SjLj configuration matrix is policy-heavy and easy to break when adding new modes.
- Several passes are deliberately disabled because wasm uses virtual-register-based value semantics and structured CFG constraints.

Study notes:
- This file is the best map of backend phase ordering.
- The sequence around `RegStackify -> RegColoring -> CFGSort -> CFGStackify -> ExplicitLocals` is especially important for understanding wasm code emission.
- The “shared-mem disallowed” module flag records semantic downgrades caused by stripping unsupported atomics/TLS.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetMachine.h`
Purpose: declares the WebAssembly `TargetMachine` subclass and exported EH/SjLj option globals.

Important symbols/configuration:
- Namespace `WebAssembly` extern `cl::opt<bool>` declarations for EH/SjLj mode flags
- `WebAssemblyTargetMachine` members:
  - `TLOF`
  - `SubtargetMap`
  - `UsesMultivalueABI`
- Overrides for pass config, subtarget selection, `MachineFunctionInfo`, TTI, MIR YAML conversion/parsing, and `usesPhysRegsForValues()`

Dependencies:
- Includes `WebAssemblySubtarget.h` and `CodeGenTargetMachineImpl`

Integration role:
- Public façade consumed by LLVM target registry and backend clients.
- Caches subtargets by `CPU + FS` key and exposes ABI policy (`usesMultivalueABI()`).

Risks:
- `SubtargetMap` key is plain string concatenation of `CPU + FS`; it works because both values are controlled strings, but delimiters are absent.
- `UsesMultivalueABI` is determined from MC ABI name string equality with `"experimental-mv"`; ABI policy is stringly typed here.

Study notes:
- The header shows the backend’s externally visible hooks; most behavior is implemented in the `.cpp`.
- `usesPhysRegsForValues() == false` is a strong design statement about wasm’s register/value model.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetObjectFile.cpp`
Purpose: thin object-file lowering initialization shim for the WebAssembly target.

Important symbols/configuration:
- `WebAssemblyTargetObjectFile::Initialize(MCContext&, const TargetMachine&)`

Dependencies:
- Inherits behavior from `TargetLoweringObjectFileWasm`

Integration role:
- Calls base initialization then `InitializeWasm()`, making wasm-specific object file setup part of target-machine startup.

Risks:
- Very little local logic; correctness depends almost entirely on base-class behavior and `InitializeWasm()` side effects not shown here.

Study notes:
- This file exists mainly as the concrete override point tying LLVM’s generic object-file lowering to wasm-specific initialization.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetObjectFile.h`
Purpose: declares the WebAssembly-specific `TargetLoweringObjectFile` subclass.

Important symbols/configuration:
- `class WebAssemblyTargetObjectFile final : public TargetLoweringObjectFileWasm`
- Override `Initialize`

Dependencies:
- `llvm/CodeGen/TargetLoweringObjectFileImpl.h`

Integration role:
- Provides the target-specific object-file lowering type instantiated by `WebAssemblyTargetMachine`.

Risks:
- Minimal surface; nearly all semantics are inherited.

Study notes:
- The abstraction boundary is intentionally small: object-file setup is mostly shared with LLVM’s wasm object file implementation.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.cpp`
Purpose: implements WebAssembly-specific `TargetTransformInfo` cost modeling, unrolling policy, and one intrinsic combine for optimizer guidance.

Important symbols/configuration:
- Cost hooks: `getPopcntSupport`, `getNumberOfRegisters`, `getRegisterBitWidth`, `getArithmeticInstrCost`, `getCastInstrCost`, `getMemoryOpCost`, `getShuffleCost`, `getInterleavedMemoryOpCost`, `getVectorInstrCost`, `getPartialReductionCost`
- Policy hooks: `enableMemCmpExpansion`, `getPreferredExpandedReductionShuffle`, `getUnrollingPreferences`, `supportsTailCalls`, `isProfitableToSinkOperands`
- InstCombine hook: `instCombineIntrinsic`
- Helper `simplifyWasmSwizzle`

Dependencies:
- `WebAssemblySubtarget`/`WebAssemblyTargetLowering`
- LLVM cost-table helpers and `InstCombiner`
- WebAssembly intrinsics via `IntrinsicsWebAssembly.h`

Integration role:
- Supplies optimizer-visible wasm-specific costs, especially for SIMD128 vector lowering patterns.
- Rewrites constant `wasm_swizzle` / `wasm_relaxed_swizzle` intrinsics to `shufflevector` when semantics permit.

Risks:
- Many costs are heuristic and approximate; optimizer quality depends directly on these tables.
- `relaxed_swizzle` combine intentionally refuses masks with indices above 15 because runtime-chosen relaxed semantics may not match a fixed compile-time shuffle.
- Vector shift costs penalize non-uniform counts due to scalar-only shift-count support.
- Partial reduction support is narrow and returns invalid for many cases, leaving optimization opportunities untapped.

Study notes:
- The large conversion and shuffle tables encode backend knowledge about how wasm SIMD maps to extmul/extend/narrow/shuffle sequences.
- The intrinsic combine is conservative about relaxed SIMD semantics; that comment is important for correctness reasoning.
- `supportsTailCalls()` is feature-gated solely by subtarget `hasTailCall()`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyTargetTransformInfo.h`
Purpose: declares the WebAssembly TTI implementation and its overridden optimizer hooks.

Important symbols/configuration:
- `WebAssemblyTTIImpl final : BasicTTIImplBase<WebAssemblyTTIImpl>`
- Cached pointers `ST` and `TLI`
- Overrides spanning scalar, vector, memory, reduction, unrolling, sinking, and intrinsic-combine behavior

Dependencies:
- Includes `WebAssemblyTargetMachine.h` and `BasicTTIImpl.h`

Integration role:
- Adapter between WebAssembly backend internals and LLVM’s generic optimization framework.
- Constructs from `WebAssemblyTargetMachine` plus `Function`, selecting the function’s subtarget.

Risks:
- TTI behavior is tightly coupled to `WebAssemblySubtarget` and `WebAssemblyTargetLowering`; mismatches there can silently skew optimization decisions.
- Exposes many override points, so backend changes can have optimizer impact far from codegen.

Study notes:
- The header is useful as an index of wasm-specific optimization hooks implemented in the `.cpp`.
- `enableInterleavedAccessVectorization() == true` shows an explicit vectorizer policy choice.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.cpp`
Purpose: collects backend helper routines for exception/call analysis, symbol creation, catch discovery, copy opcode lookup, and multivalue return legality.

Important symbols/configuration:
- Exception-related symbol names:
  - `__cxa_begin_catch`
  - `__cxa_rethrow`
  - `_ZSt9terminatev`
  - `_Unwind_Wasm_CallPersonality`
- Helpers:
  - `isChild`
  - `mayThrow`
  - `getCalleeOp`
  - `getOrCreateFunctionTableSymbol`
  - `getOrCreateFuncrefCallTableSymbol`
  - `findCatch`
  - `getCopyOpcodeForRegClass`
  - `canLowerMultivalueReturn`
  - `canLowerReturn`

Dependencies:
- `WebAssemblyMachineFunctionInfo`, `WebAssemblyTargetMachine`, `MCContext`, `MCSymbolWasm`, `Function`
- Depends on opcode classifiers like `isCallIndirect`, `isMarker`, `isCatch`

Integration role:
- Shared utility layer for multiple backend passes and lowering code.
- Encodes wasm-specific calling/EH/table conventions and register-class-to-copy-opcode mapping.
- Determines whether multivalue returns can be emitted directly based on both subtarget feature and target-machine ABI mode.

Risks:
- `mayThrow` uses a mix of opcode checks, symbol-name special cases, and IR `doesNotThrow`; it is intentionally incomplete and can be conservative.
- `getCalleeOp` is opcode-shape dependent; new call opcodes must update this switch.
- Table symbol helpers mutate symbol properties (`function table`, `weak`, omit-from-linking-section`) based on subtarget capabilities; misconfiguration would affect object semantics.
- `findCatch` assumes catch placement immediately after labels/debug/markers in EH pads.

Study notes:
- `isChild` identifies stackified virtual-register defs by inspecting operand 0 as a defining virtual register.
- `canLowerMultivalueReturn` requires both `hasMultivalue()` and target ABI opt-in (`experimental-mv`), not feature support alone.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyUtilities.h`
Purpose: declares shared WebAssembly backend utility functions and EH-related symbol-name constants.

Important symbols/configuration:
- Public declarations for `isChild`, `mayThrow`, `getCalleeOp`, table symbol accessors, `findCatch`, `getCopyOpcodeForRegClass`, `canLowerMultivalueReturn`, `canLowerReturn`
- Extern string constants for exception-related runtime functions
- Forward declarations for major LLVM/wasm backend types

Dependencies:
- Only directly includes `llvm/Support/CommandLine.h`

Integration role:
- Common utility header consumed across the WebAssembly backend to avoid duplicating opcode/call/EH/table logic.

Risks:
- Declares `ClangCallTerminateFn`, but this file subset does not show its definition; consumers depend on that being provided elsewhere.
- The API surface is broad and low-level; misuse can bypass more structured abstractions.

Study notes:
- The header shows which backend helpers are meant to be shared, especially around call/EH analysis and wasm table symbols.

## `sources/llvm-project/llvm/lib/Target/X86/AsmParser/CMakeLists.txt`
Purpose: CMake component definition for building the X86 asm parser library.

Important symbols/configuration:
- `add_llvm_component_library(LLVMX86AsmParser ...)`
- Sources: `X86AsmParser.cpp`
- `LINK_COMPONENTS`: `MC`, `MCParser`, `Support`, `X86Desc`, `X86Info`
- `ADD_TO_COMPONENT X86`

Dependencies:
- Build-time dependency declaration only; no source logic.

Integration role:
- Registers the X86 asm parser as an LLVM component library and links it into the `X86` target component.

Risks:
- Minimal, but missing link components or source list drift would surface as build/link failures rather than runtime issues.

Study notes:
- This file is unrelated to the wasm backend except as part of the broader LLVM source tree manifest.
