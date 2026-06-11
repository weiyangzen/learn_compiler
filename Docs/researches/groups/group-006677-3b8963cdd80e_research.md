## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp`
Purpose: loop-strengthening transform that recognizes specific scalar/memory idioms and replaces loop bodies with simpler IR such as `memset`, `memcpy`, `memmove`, `strlen`/`wcslen`, CRC table lookups, `ctpop`, `ctlz`, and `cttz` based countable forms.

Important symbols/configuration:
- `LoopIdiomRecognizePass::run` is the new-PM entry and preserves `MemorySSAAnalysis` when possible.
- `LoopIdiomRecognize` owns per-loop analyses: `AA`, `DT`, `LI`, `SE`, `TLI`, `TTI`, `DL`, `ORE`, optional `MemorySSAUpdater`.
- Hidden flags gate behavior: `disable-loop-idiom-*`, `use-lir-code-size-heurs`, `loop-idiom-force-memset-pattern-intrinsic`.
- Statistics expose effect counts: `NumMemSet`, `NumMemCpy`, `NumMemMove`, `NumStrLen`, `NumShiftUntilBitTest`, `NumShiftUntilZero`.

Dependencies/integration:
- Heavy use of `ScalarEvolution` and SCEV pattern matching to prove affine add-recurrences, strides, trip counts, and loop invariance.
- Alias and memory safety are checked via `AliasAnalysis`, `MemoryLocation`, `MemorySSA`, `MustExecute`, loop safety info, and `TargetLibraryInfo`.
- Emits optimization remarks/missed remarks through `OptimizationRemarkEmitter`.
- Integrates with loop cleanup/deletion by rewriting branches/PHIs and then calling `SE->forgetLoop(CurLoop)`.

Key implementation roles:
- Countable-loop path handles store/load idioms and some CRC recognition.
- Noncountable-loop path recognizes bit tricks and string scans, often converting them into countable loops first.
- `processLoopStridedStore` and `processLoopStoreOfLoopLoad` are the core hoisting/replacement routines.
- `StrlenVerifier`, `MemmoveVerifier`, and multiple `detect*Idiom` helpers encode exact structural preconditions.

Risks:
- Correctness depends on conservative alias/SCEV reasoning; many paths intentionally return “changed” after speculative preheader expansion even if the final transform aborts.
- Negative-stride handling, poison/undef/freeze insertion, nowrap flag preservation, and atomic-memory restrictions are all subtle.
- Code size heuristics deliberately suppress some profitable-looking transforms for multi-block top-level loops under `-Os/-Oz`.
- Many transforms assume canonical loop form, single backedge, unique exits, or single-block loops; unsupported shapes silently fall back.

Study notes:
- Read in layers: `runOnLoop` dispatch, countable/noncountable families, then the specific rewrite helpers.
- The file is both a recognizer and a legality/profitability engine; remarks/debug output are useful breadcrumbs for intended invariants.
- The memory idiom path is the densest ABI-relevant area because it materializes libcalls/intrinsics and updates AA/MemorySSA metadata.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInstSimplify.cpp`
Purpose: lightweight loop-local simplification pass that repeatedly folds instructions in loop bodies without changing CFG shape.

Important symbols/configuration:
- `simplifyLoopInst` is the whole transform.
- `NumSimplified` tracks successful replacements.
- Uses two rotating `SmallPtrSet`s (`ToSimplify`, `Next`) to restrict later iterations to instructions affected by earlier rewrites.
- Tracks `VisitedPHIs` to detect when PHI-dependent convergence requires another pass.

Dependencies/integration:
- Relies on `InstructionSimplify` via `simplifyInstruction` with `SimplifyQuery(DL, TLI, DT, AC)`.
- Requires `LoopInfo::replacementPreservesLCSSAForm` before replacing uses.
- Optionally updates MemorySSA with `MemorySSAUpdater`, including replacing memory uses when the simplified value is another instruction with a memory access.
- Uses `RecursivelyDeleteTriviallyDeadInstructions` for batched cleanup.

Key implementation roles:
- Traverses the loop in reverse postorder (`LoopBlocksRPO`) so defs are usually seen before non-PHI uses.
- First iteration attempts all instructions; later iterations only revisit touched users and already-seen PHIs.
- Dead instructions are collected lazily and deleted after each full pass over the loop.

Risks:
- It intentionally does not simplify uses outside the loop except LCSSA-safe replacement checks; that containment assumption is important.
- PHI-driven fixed-point iteration is the main subtlety; missing a requeue would cause incomplete simplification, over-queuing would cost compile time.
- MemorySSA updates only happen when both old and replacement instructions have memory accesses; other simplifications rely on later deletion/update machinery.

Study notes:
- This is a utility cleanup pass, not a structural loop transform.
- The interesting part is the convergence strategy around PHIs and selective reprocessing, not the simplification rules themselves.
- Good companion file when studying how LLVM preserves LCSSA and MemorySSA during local rewrites.

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopInterchange.cpp`
Purpose: legality/profitability/transform pipeline for interchanging tightly nested loops to improve memory locality and sometimes vectorization.

Important symbols/configuration:
- Main driver types: `LoopInterchange`, `LoopInterchangeLegality`, `LoopInterchangeProfitability`, `LoopInterchangeTransform`, `CacheCostManager`.
- Tunables: `loop-interchange-threshold`, `loop-interchange-max-mem-instr-ratio`, min/max nest depth, ordered `loop-interchange-profitabilities`, and `loop-interchange-reduction-to-mem`.
- `LoopsInterchanged` counts successful swaps.
- Dependence representation is `CharMatrix`, where each row is a direction vector plus a final forward/non-forward marker.

Dependencies/integration:
- Legality depends on `DependenceInfo`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, and loop-nest structure.
- Profitability can use cache analysis (`CacheCost`), a legacy instruction-order heuristic, and a vectorization-oriented dependence test.
- Transformation updates CFG, `LoopInfo`, dominators, LCSSA, and forgets affected loops in `ScalarEvolution`.
- Emits analysis/missed/success remarks through `OptimizationRemarkEmitter`.

Key implementation roles:
- `populateDependencyMatrix` computes pairwise memory dependences over simple loads/stores and rejects too-expensive cases by the mem-instr ratio guard.
- `isLegalToInterChangeLoops` checks lexicographic positivity of dependence vectors after swapping columns.
- `currentLimitations`, `tightlyNested`, and multiple PHI/LCSSA helpers encode the supported loop-shape subset.
- `transform` rewires branches/preheaders/latches, restructures loop hierarchy, handles LCSSA PHIs, and may lower an inner reduction to memory to preserve semantics.

Risks:
- The transform is shape-sensitive: unique exits, latch-as-exiting-block, tightly nested single-subloop chains, supported induction/reduction PHIs, and restricted call/memory behavior.
- Dependence precision is intentionally coarse in places (`*`, `I`, forward summary marker), so legality is conservative and compile-time bound by O(mem²).
- Interchangeing reductions can invalidate nowrap/ninf assumptions; the pass explicitly drops those flags after transform.
- PHI/LCSSA motion is the hardest correctness area, especially for multi-level nests and exit/latch corner cases.

Study notes:
- The file is easiest to follow as three stages: build dependence matrix, decide profitability, then rewire CFG/loop metadata.
- The profitability stack is ordered and short-circuits; default behavior prefers instruction-order cost then vectorization unless CLI changes it.
- `reduction2Memory`, `moveLCSSAPhis`, and `adjustLoopBranches` are the most transformation-heavy routines and worth reading with a CFG sketch.
