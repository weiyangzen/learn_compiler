## `sources/llvm-project/llvm/lib/Analysis/ConstantFolding.cpp`
- Purpose: central implementation of LLVM IR constant folding beyond basic `ConstantExpr` simplification, especially where `DataLayout`, target library knowledge, denormal/FP mode behavior, or global-initializer byte interpretation matter.
- Important symbols/configuration: `FoldBitCast` is the major bitcast folder, with explicit poison/undef/byte-lane handling via `foldMixesPoisonBits` and `computePoisonDstLanes`. Load folding flows through `ConstantFoldLoadThroughBitcast`, `ReadDataFromGlobal`, `FoldReinterpretLoadFromConst`, `ConstantFoldLoadFromConst`, and `ConstantFoldLoadFromConstPtr`. Instruction folding funnels through `ConstantFoldInstOperandsImpl`, `ConstantFoldInstruction`, `ConstantFoldConstant`, and opcode-specific helpers. Call folding is gated by `canConstantFoldCallTo`, `DisableFPCallFolding`, `TargetLibraryInfo`, denormal-mode helpers, and large intrinsic/libcall switch tables.
- Dependencies: heavy coupling to IR constant classes, `DataLayout`, `TargetLibraryInfo`, `KnownBits`, denormal/FP environment utilities, and target intrinsic namespaces like NVVM/AMDGPU/X86/WebAssembly/AArch64. Host libc/`fenv` are used for some math folds.
- Integration role: this is a shared semantic engine for optimizers and analyses that need compile-time evaluation of IR instructions, constant globals, GEPs, casts, intrinsics, and recognized libcalls.
- Risks: behavior is very target- and mode-sensitive. Many folds intentionally bail out for scalable types, provenance-sensitive pointer/byte cases, host-libm nondeterminism, strict FP, denorm modes, poison mixing, or large loads. Host-based FP evaluation can diverge from device/runtime semantics, which is why many target-specific exceptions and `AllowNonDeterministic` checks exist.
- Study notes: read top-down in layers: bitcast/load folding, symbolic binop/GEP simplification, instruction folding dispatcher, compare/cast/FP helpers, then call folding. The poison/byte handling and contextual FP rules are the most subtle parts.

## `sources/llvm-project/llvm/lib/Analysis/ConstraintSystem.cpp`
- Purpose: implements a small linear-constraint solver/checker used to reason about satisfiability and implication of affine inequalities.
- Important symbols/configuration: `ConstraintSystem::eliminateUsingFM` performs Fourier-Motzkin elimination on the last variable, using sparse rows of `Entry {Coefficient, Id}` and overflow-checked arithmetic via `MulOverflow`/`AddOverflow`. `mayHaveSolutionImpl` repeatedly eliminates variables until only constants remain. `isConditionImplied` checks implication by negating a row, adding it, and testing unsatisfiability.
- Dependencies: relies on `ConstraintSystem.h` data representation, LLVM ADT containers, debug printing, and `Value` naming only for diagnostics.
- Integration role: a lightweight analysis utility for proving/disproving simple linear conditions without a full SMT/polyhedral stack.
- Risks: overflow causes conservative “unknown” behavior (`true` from `mayHaveSolutionImpl` path via failed elimination). There is also an explicit system-size cutoff (`Constraints.size() > 500`) that aborts precise reasoning. This favors compile-time safety over completeness.
- Study notes: row format is “constant >= sum(coeff_i * var_i)”; `dump()` prints the equivalent `lhs <= constant`. The implementation assumes sparse rows sorted by variable id and repeatedly eliminates the highest-index variable.

## `sources/llvm-project/llvm/lib/Analysis/CostModel.cpp`
- Purpose: printer-style analysis pass that asks `TargetTransformInfo` for per-instruction cost estimates and renders them for inspection.
- Important symbols/configuration: CLI flags `-cost-kind` and `-intrinsic-cost-strategy` control output kind and whether intrinsic instructions are costed via generic `getInstructionCost` or `getIntrinsicInstrCost`. `getCost` encapsulates that selection, and `CostModelPrinterPass::run` prints either one chosen metric or all four.
- Dependencies: depends almost entirely on `TargetTransformInfo`, `IntrinsicInst`, pass-manager APIs, and `InstructionCost`.
- Integration role: analysis/debugging surface for developers validating target cost models or profitability heuristics.
- Risks: output is only as good as target TTI implementations and is explicitly unit-less/idealized. The intrinsic strategy flag can materially change reported numbers, so research notes should treat output as configurable diagnostics, not a stable semantic property.
- Study notes: there is no complex algorithm here; the file is mostly CLI plumbing plus a printer loop over IR instructions.

## `sources/llvm-project/llvm/lib/Analysis/CtxProfAnalysis.cpp`
- Purpose: loads contextual PGO profiles, associates them with IR instrumentation, reconstructs BB/edge/select counts inside functions, and exposes flattened or context-sensitive views for IPO consumers.
- Important symbols/configuration: `UseCtxProfile` selects the profile file; `ForceIsInSpecializedModule` overrides module classification; `AssignGUIDPass` stamps/reads function GUID metadata. `ProfileAnnotatorImpl` is the core propagation engine, modeling `BBInfo` and `EdgeInfo`, reconstructing unknown counts, and deriving branch/select profiles. `CtxProfAnalysis::run` loads `PGOCtxProfileReader` output, trims roots based on module naming, and populates `PGOContextualProfile::FuncInfo`. `PGOContextualProfile::{initIndex, update, visit, flatten, flattenVirtCalls}` provide indexed traversal and aggregation.
- Dependencies: strong ties to instrprof IR intrinsics (`InstrProfIncrementInst`, `InstrProfIncrementInstStep`, `InstrProfCallsite`), module/function GUIDs, CFG traversal, and profile reader YAML/binary structures.
- Integration role: this is the bridge between raw contextual-profile data and optimization passes that need per-context call/edge/counter information, including indirect call promotion candidate discovery.
- Risks: numerous assertions assume instrumentation/profile consistency. Module-root detection is currently heuristic via module filename parsing. Non-exiting CFG shapes and missing select profiles in hot blocks are treated as unsupported/assert conditions. Counter propagation assumes excluded edges only for specific coroutine suspend-exit cases.
- Study notes: follow the lifecycle in order: load raw profiles, identify applicable roots, build `FuncInfo`, construct `ProfileAnnotator` from function counters, then use flatten/visit/update helpers. The `BBInfo` unknown-edge accounting is the critical local algorithm.

## `sources/llvm-project/llvm/lib/Analysis/CycleAnalysis.cpp`
- Purpose: thin wrapper exposing `CycleInfo` as both new-PM and legacy-PM LLVM analyses, plus printer/verifier passes.
- Important symbols/configuration: `CycleAnalysis::run` calls `CI.compute(F)`, `invalidate` preserves the result when all function analyses or CFG analyses are preserved, and `CycleInfoWrapperPass` mirrors the same analysis for the legacy pass manager.
- Dependencies: depends on `CycleInfo` implementation from headers and pass-registration utilities like `INITIALIZE_PASS_BEGIN/END`.
- Integration role: adapter layer so other passes can query cycle structure uniformly across pass-manager styles.
- Risks: minimal logic here; correctness mostly lives in `CycleInfo` itself. The main maintenance concern is keeping new-PM and legacy-PM behavior aligned.
- Study notes: this file is mostly pass scaffolding rather than cycle-detection logic.

## `sources/llvm-project/llvm/lib/Analysis/DDG.cpp`
- Purpose: implementation of the data dependence graph (DDG), including node/edge classes, graph construction, node simplification, pi-block formation hooks, and loop-level analysis entry points.
- Important symbols/configuration: hidden flags `-ddg-simplify` and `-ddg-pi-blocks` control graph postprocessing. `DDGNode` supports instruction collection across simple nodes and pi-blocks. `SimpleDDGNode` stores one or more consecutive instructions; `PiBlockDDGNode` groups SCC-like cyclic regions. `DataDependenceGraph` owns nodes/edges and maps member nodes to their enclosing pi-block. `DDGBuilder::areNodesMergeable` and `mergeNodes` implement simplification by folding adjacent simple nodes in the same basic block.
- Dependencies: built on generic directed-graph templates, `DependenceInfo`, SCC iteration, loop traversal, and `LoopBlocksDFS`.
- Integration role: provides a dependence graph view for loop analyses/transformations, especially consumers needing memory/register dependency structure and cycle grouping.
- Risks: ownership is manual (`delete` for edges/nodes), so graph mutation invariants matter. Root-node timing is constrained: new nodes generally cannot be added after root linking except pi-blocks. Simplification intentionally merges only same-BB simple nodes, so graph shape depends on hidden flags and builder policy.
- Study notes: separate three layers: node/edge data structures, `DataDependenceGraph` ownership/printing, and `DDGBuilder` policy hooks. Pi-block semantics are important: member nodes remain in the graph but are hidden from some views.

## `sources/llvm-project/llvm/lib/Analysis/DDGPrinter.cpp`
- Purpose: emits DDGs in DOT form and defines DOT graph traits for simple or verbose visualization.
- Important symbols/configuration: hidden flags `-dot-ddg-only` and `-dot-ddg-filename-prefix` drive output style and file naming. `DDGDotPrinterPass::run` writes one file per loop graph. `DDGDotGraphTraits` controls node labels, edge labels, hiding of root/pi-block-contained nodes, and styling such as pi-block highlighting and dependence-color mapping.
- Dependencies: relies on `GraphWriter`, `DDGPrinter.h`, and DDG node/edge types from the analysis.
- Integration role: developer-facing visualization/debugging aid for DDG structure and dependence kinds.
- Risks: output intentionally suppresses some nodes in simple mode, especially the root and nodes already represented inside pi-blocks, so DOT is a presentation view rather than a lossless dump. File I/O errors are only reported to `errs()`.
- Study notes: the most relevant research detail is the visualization contract: red edges for memory dependences, blue for def-use, rounded orange boxes for pi-blocks, cyan fill for multi-instruction simple nodes.

## `sources/llvm-project/llvm/lib/Analysis/DXILMetadataAnalysis.cpp`
- Purpose: extracts DXIL/HLSL-related module and entry-function metadata into a structured analysis result.
- Important symbols/configuration: `collectMetadataInfo` reads target-triple-derived DXIL/shader model info, named metadata `dx.valver`, and HLSL function attributes `hlsl.shader`, `hlsl.numthreads`, and `hlsl.wavesize`. Results are stored in `dxil::ModuleMetadataInfo` and `EntryProperties`. Both new-PM (`DXILMetadataAnalysis`) and legacy-PM (`DXILMetadataAnalysisWrapperPass`) interfaces are provided.
- Dependencies: depends on DXIL-specific types/namespaces, `Triple` helpers, IR metadata/attribute APIs, and legacy pass initialization.
- Integration role: gives downstream DXIL/HLSL passes a normalized view of shader-stage and execution-property metadata without re-parsing attributes/metadata repeatedly.
- Risks: parsing is assert-heavy rather than error-reporting; malformed `numthreads`/`wavesize` strings or unexpected metadata shapes are debug-time failures. `print()` emits via `dbgs()` in the wrapper pass rather than the provided stream, which is notable behavior.
- Study notes: the analysis is purely descriptive. The main logic is mapping target triple plus HLSL attributes into `ModuleMetadataInfo`, then exposing that through pass-manager wrappers and printers.
