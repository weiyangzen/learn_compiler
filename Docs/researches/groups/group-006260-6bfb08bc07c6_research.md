## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp`
- Purpose: implements `SCEVAA`, an alias analysis that reasons about pointer relationships via `ScalarEvolution` instead of ad hoc pointer arithmetic checks.
- Important symbols: `canComputePointerDiff`, `SCEVAAResult::alias`, `SCEVAAResult::GetBaseValue`, `SCEVAAResult::invalidate`, new-PM `SCEVAA::run`, legacy `SCEVAAWrapperPass`.
- Dependencies/configuration: built on `ScalarEvolution`, `SCEV` node kinds (`SCEVAddRecExpr`, `SCEVAddExpr`, `SCEVUnknown`), `MemoryLocation`, `AAQueryInfo`, and legacy pass initialization macros.
- Integration role: plugs into LLVM AA chains to prove `MustAlias` on identical SCEVs and `NoAlias` when SCEV range info proves non-overlap; falls back to recursive base-object alias queries and finally `MayAlias`.
- Risks: correctness assumes SCEV base discovery does not model `inttoptr`/`ptrtoint` as underlying objects; size handling uses `UnknownSize` conservatively; pointer-difference proof relies on unsigned range reasoning, so missed folds degrade precision rather than soundness.
- Study notes: follow the two subtraction directions (`BS-AS` then `AS-BS`) and the `ptrtoint` conversion path, because that is the core precision trick.

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionDivision.cpp`
- Purpose: implements symbolic quotient/remainder decomposition for SCEV expressions.
- Important symbols: `SCEVDivision::divide`, visitors `visitConstant` / `visitAddRecExpr` / `visitAddExpr` / `visitMulExpr` / `visitVScale`, `cannotDivide`, helper `sizeOfSCEV`, and `SCEVDivisionPrinterPass`.
- Dependencies/configuration: uses `ScalarEvolution`, SCEV expression classes, `APInt::sdivrem`, `SCEVParameterRewriter`, and instruction iteration to inspect `sdiv` IR.
- Integration role: a utility layer for analyses/transforms that need algebraic factorization of SCEVs; printer pass exposes behavior on real `sdiv` instructions.
- Risks: division support is intentionally partial. Non-affine add recurrences, type mismatches, `vscale`, or simplification growth all force the conservative state `quotient=0, remainder=numerator`. Constant division uses signed semantics.
- Study notes: `visitMulExpr` has the most interesting fallback: if the denominator is an `SCEVUnknown`, it rewrites the numerator with denominator mapped to `0`/`1` to derive remainder/quotient candidates.

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionNormalization.cpp`
- Purpose: rewrites add recurrences into normalized or denormalized forms for post-increment use handling.
- Important symbols: `TransformKind`, `NormalizeDenormalizeRewriter`, `visitAddRecExpr`, `normalizeForPostIncUse`, `normalizeForPostIncUseIf`, `denormalizeForPostIncUse`.
- Dependencies/configuration: depends on `ScalarEvolution`, `SCEVRewriteVisitor`, `SCEVAddRecExpr`, and loop predicates supplied as `NormalizePredTy` / `PostIncLoopSet`.
- Integration role: provides a reusable expression transform around loop post-inc users, likely consumed by loop analyses/transforms that want a canonical “pre-inc” or “post-inc” view.
- Risks: invertibility is optional; if `CheckInvertible` is requested and denormalization does not reconstruct the original SCEV, normalization returns `nullptr`. Wrap flags are rebuilt as `FlagAnyWrap`, so exact nowrap provenance is not preserved here.
- Study notes: normalization is implemented as recursive subtraction of the normalized step recurrence; denormalization is the symmetric repeated addition.

## `sources/llvm-project/llvm/lib/Analysis/ScopedNoAliasAA.cpp`
- Purpose: implements metadata-driven alias and mod/ref disambiguation for `!alias.scope` / `!noalias`.
- Important symbols: `EnableScopedNoAlias` CLI flag, `ScopedNoAliasAAResult::alias`, `getModRefInfo` overloads, `collectScopedDomains`, `mayAliasInScopes`, `collectMDInDomain`, plus new/legacy pass wrappers.
- Dependencies/configuration: reads `MemoryLocation` AA tags and instruction metadata via `LLVMContext::MD_alias_scope` / `MD_noalias`; uses `SmallPtrSet` and `set_is_subset`.
- Integration role: a lightweight AA result that can return `NoAlias` or `NoModRef` when one side’s noalias scopes are a superset of the other side’s alias scopes within a domain.
- Risks: precision depends entirely on correct metadata attachment. If metadata is absent, malformed, or disabled via `-enable-scoped-noalias=false`, everything collapses to conservative answers.
- Study notes: the key rule is domain-local superset checking, not raw metadata equality.

## `sources/llvm-project/llvm/lib/Analysis/StackLifetime.cpp`
- Purpose: computes per-alloca liveness intervals from `llvm.lifetime.start/end` markers and CFG reachability.
- Important symbols: `StackLifetime::collectMarkers`, `calculateLocalLiveness`, `calculateLiveIntervals`, `isAliveAfter`, `getLiveRange`, printer support via `LifetimeAnnotationWriter`, and `StackLifetimePrinterPass`.
- Dependencies/configuration: uses DFS over reachable basic blocks, instruction numbering, `BitVector`-based block facts, and `IntrinsicInst::isLifetimeStartOrEnd`.
- Integration role: foundational analysis for stack-oriented passes; it can answer whether an alloca is alive after a given instruction and print IR annotated with alive allocas.
- Risks: only reachable blocks are modeled; allocas without start markers are treated as fully live; same-block marker ordering is critical and reconstructed explicitly. The fixed-point liveness solver is whole-graph iterative, not worklist-driven.
- Study notes: there are two liveness modes, `May` and `Must`; `Must` is implemented via “may be dead” propagation then bit-flipped at the end.

## `sources/llvm-project/llvm/lib/Analysis/StackSafetyAnalysis.cpp`
- Purpose: performs local and interprocedural stack access safety analysis for allocas and pointer parameters.
- Important symbols: `UseInfo`, `FunctionInfo`, `StackSafetyLocalAnalysis`, `analyzeAllUses`, `isSafeAccess`, `getStaticAllocaSizeRange`, `StackSafetyDataFlowAnalysis`, `createGlobalStackSafetyInfo`, `generateParamAccessSummary`, new/legacy pass wrappers.
- Dependencies/configuration: relies on `ScalarEvolution`, `ConstantRange`, `StackLifetime`, module summary/index types, ThinLTO summaries, and several hidden CLI flags/stats such as `stack-safety-max-iterations`, `stack-safety-run`, `stack-safety-print`.
- Integration role: locally summarizes access ranges and escapes, then propagates parameter effects through direct-call graphs and summary indexes to identify safe allocas and emit parameter-access summaries for ThinLTO.
- Risks: many conservative bailouts: unknown address spaces, non-SCEVable values, scalable sizes, indirect calls, interposable/declaration callees, unsafe/wrapped ranges, or expired lifetimes all degrade to unknown/full-set. Dataflow iteration caps out by forcing full-set after too many updates.
- Study notes: separate “safe memory range” reasoning from “unsafe access site” tracking. `UnsafeAccesses` is instruction-granular, while `Range` is a summary. The ThinLTO path rewrites summary calls to prevailing DSOLocal functions only.

## `sources/llvm-project/llvm/lib/Analysis/StaticDataProfileInfo.cpp`
- Purpose: classifies constants/global data as hot/cold/lukewarm using profile counts and optional data-access profiling/section prefixes.
- Important symbols: `AnnotateStringLiteralSectionPrefix`, `memprof::hasExplicitSectionName`, `memprof::getAnnotationKind`, `StaticDataProfileInfo::addConstantProfileCount`, `getConstantHotnessUsingProfileCount`, `getConstantSectionPrefix`, and the immutable wrapper pass.
- Dependencies/configuration: uses `ProfileSummaryInfo`, instruction-profile max-count clamping, module flag `EnableDataAccessProf`, and global variable section metadata/attributes.
- Integration role: helps downstream placement/annotation logic choose section prefixes like `"hot"` or `"unlikely"` for static data.
- Risks: deliberately avoids annotating declarations-for-linker, `llvm.`-prefixed globals, and user-sectioned globals. Private string literals may lack symbol-table coverage, making data-access profiling incomplete. Mixed PGO/data-access signals resolve to the hotter outcome conservatively.
- Study notes: hotness is represented as section-prefix strings, not just enums, and empty string means “no special section”.

## `sources/llvm-project/llvm/lib/Analysis/StructuralHash.cpp`
- Purpose: printer pass for structural hashes of modules and functions.
- Important symbols: `StructuralHashPrinterPass::run`, `StructuralHash`, `StructuralHashWithDifferences`, and `StructuralHashOptions`.
- Dependencies/configuration: depends on IR-level structural hash utilities and `format("%016" PRIx64, ...)` formatting.
- Integration role: diagnostic/reporting pass, especially useful for equivalence/diff workflows. In `CallTargetIgnored` mode it also emits hashes for ignored constant call operands indexed by `(instruction, operand)`.
- Risks: analysis-only output; precision/meaning depends on the chosen hash mode. `CallTargetIgnored` intentionally erases some call-target distinctions.
- Study notes: the file is thin by design; most real logic lives in `llvm/IR/StructuralHash.h` implementation.

## `sources/llvm-project/llvm/lib/Analysis/SyntheticCountsUtils.cpp`
- Purpose: generic SCC-aware propagation of synthetic entry counts across call graphs.
- Important symbols: `SyntheticCountsUtils<CallGraphType>::propagateFromSCC`, `propagate`, and explicit instantiations for `const CallGraph *` and `ModuleSummaryIndex *`.
- Dependencies/configuration: uses `DenseSet`, `DenseMap`, SCC iteration, graph traits (`children_edges`, `edge_dest`), and callback types `GetProfCountTy` / `AddCountTy`.
- Integration role: shared utility for count propagation on both IR call graphs and summary indexes.
- Risks: only propagates when `GetProfCount` returns a value; SCC-internal updates are batched to avoid order dependence, but semantics still depend on caller-provided count extraction/addition logic.
- Study notes: traversal is reverse of `scc_iterator` output so propagation runs top-down on SCC DAGs.

## `sources/llvm-project/llvm/lib/Analysis/TFLiteUtils.cpp`
- Purpose: bridges LLVM ML utilities to a TFLite model evaluator when `LLVM_HAVE_TFLITE` is enabled.
- Important symbols: `TFModelEvaluatorImpl`, `EvaluationResultImpl`, `TFModelEvaluator::evaluate`, `getUntypedInput`, `EvaluationResult::getUntypedTensorValue`, `checkReportAndInvalidate`.
- Dependencies/configuration: gated by `#if defined(LLVM_HAVE_TFLITE)`, uses TFLite model/interpreter APIs, `TensorSpec`, and assumes a `model.tflite` file under the provided model path.
- Integration role: runtime inference backend for LLVM training/advisor utilities that operate on tensor specs.
- Risks: validation is shallow. `Interpreter->Invoke()` return status is ignored; tensor shape mismatches beyond total byte size are ignored; output lookup uses `OutputsMap[...]`, which can silently default missing names to index `0`. The `Tags` parameter is accepted but unused here.
- Study notes: inputs are marked `kTfLiteArenaRwPersistent` so caller-held input buffers remain stable across evaluations.

## `sources/llvm-project/llvm/lib/Analysis/TargetLibraryInfo.cpp`
- Purpose: encodes target/runtime-library knowledge: available libc/libm/libc++ entry points, alternate names, vector-library mappings, and prototype validation.
- Important symbols: `TargetLibraryInfoImpl`, `initializeBase`, `initializeLibCalls`, `getLibFunc` overloads, `isValidProtoForLibFunc`, vector mapping helpers (`addVectorizableFunctionsFromVecLib`, `getVectorMappingInfo`, `getWidestVF`), and wrapper/new-PM analysis classes.
- Dependencies/configuration: driven heavily by `Triple`, generated tables from `TargetLibraryInfo.inc`, `VecFuncs.def`, module flags like `wchar_size`, and selected `VectorLibrary`.
- Integration role: a core target-analysis service consumed by optimizations that want to recognize/simplify library calls or substitute vector library variants safely.
- Risks: logic is large and policy-heavy; correctness depends on exhaustive per-platform availability tables and prototype validation. Global assumptions like address-space-0 `size_t` sizing or C-compatible calling conventions are explicit compromises.
- Study notes: separate three concerns when reading: availability bits, name remapping, and prototype checking. The per-OS `setUnavailable` policy dominates this file.

## `sources/llvm-project/llvm/lib/Analysis/TargetTransformInfo.cpp`
- Purpose: provides the public `TargetTransformInfo` facade, default no-op implementation, utility helpers, hardware-loop candidate logic, and legacy/new-PM plumbing.
- Important symbols: `NoTTIImpl`, `HardwareLoopInfo::{canAnalyze,isHardwareLoopCandidate}`, `IntrinsicCostAttributes`, `TargetTransformInfo` forwarding methods, `TargetIRAnalysis`, `TargetTransformInfoWrapperPass`, and CLI overrides such as `cache-line-size`, `min-page-size`, `predictable-branch-threshold`.
- Dependencies/configuration: depends on `TargetTransformInfoImplBase` implementations supplied by targets, plus `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `TargetLibraryInfo`, and many IR classes.
- Integration role: this is the central optimizer-facing interface for cost modeling, legality queries, vectorization preferences, memory behavior, ABI quirks, and more.
- Risks: most methods assert that target costs are non-negative, so bad target backends fail hard in debug builds. CLI overrides globally replace target-provided values. `HardwareLoopInfo` selection is conservative and sensitive to loop shape/dominance assumptions.
- Study notes: the file mostly forwards to `TTIImpl`; the highest-value local logic is in helper classification utilities (`getOperandInfo`, cast/vector context hints) and hardware-loop exit selection.

## `sources/llvm-project/llvm/lib/Analysis/TensorSpec.cpp`
- Purpose: implements tensor-type metadata, JSON serialization/deserialization, and debug stringification for tensor contents.
- Important symbols: `TensorSpec::getDataType<T>` specializations, `TensorTypeNames`, `toString`, `TensorSpec::toJSON`, `getTensorSpecFromJSON`, `tensorValueToString`.
- Dependencies/configuration: uses `SUPPORTED_TENSOR_TYPES` macro expansion, LLVM JSON utilities, and `LLVMContext::emitError` for parse failures.
- Integration role: shared schema type for ML logging/evaluation utilities, including TFLite input/output contracts.
- Risks: JSON parsing returns `nullopt` silently for unknown `"type"` values after emitting no explicit custom error beyond mapper checks; `ElementCount` is computed by multiplying shape dimensions without overflow handling. `tensorValueToString` trusts buffer layout to match the spec.
- Study notes: parsed JSON format is fixed to `{name,type,port,shape}`; type parsing is macro-generated and compile-time-limited to supported tensor types.

## `sources/llvm-project/llvm/lib/Analysis/Trace.cpp`
- Purpose: tiny implementation of `Trace` helpers for trace-based analysis/debug output.
- Important symbols: `Trace::getFunction`, `Trace::getModule`, `Trace::print`, `Trace::dump`.
- Dependencies/configuration: uses only basic IR ownership relations and debug printing helpers.
- Integration role: utility container support for representing and printing a trace as an ordered block sequence plus its parent function IR.
- Risks: essentially none beyond assuming the trace has a valid entry block and parent links.
- Study notes: this file is purely representational; no trace construction logic appears here.

## `sources/llvm-project/llvm/lib/Analysis/TrainingLogger.cpp`
- Purpose: emits JSON lines for MLGO-style feature, advice, context, observation, and reward logging.
- Important symbols: `Logger::writeHeader`, `switchContext`, `startObservation`, `endObservation`, `logRewardImpl`, and the constructor.
- Dependencies/configuration: uses `TensorSpec` JSON emission and writes directly to a `raw_ostream`.
- Integration role: serializes the schema header once, then observation-scoped records keyed by context and monotonically increasing per-context observation IDs.
- Risks: logging state is context-sensitive; calling reward logging without a started observation would rely on `ObservationIDs.find(CurrentContext)`. Output format is newline-delimited JSON plus tensor payload writes, so consumers must understand that mixed structure.
- Study notes: this file only handles metadata framing; actual tensor payload emission is elsewhere (`writeTensor`/base logger utilities).
