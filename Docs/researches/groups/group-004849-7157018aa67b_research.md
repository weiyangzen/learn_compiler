## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyCommon.cpp`
Purpose: translates Clang AST/CFG constructs into thread-safety TIL (`til::SExpr`) and builds an SCFG used by the thread-safety analysis pipeline.

Important symbols/configuration:
- `getSourceLiteralString` stringifies a narrow set of literals for diagnostics and falls back to `"#lit"` for unsupported literal kinds.
- `classifyCapability(TypeDecl|QualType)` extracts `CapabilityAttr` / `ReentrantCapabilityAttr`, defaulting to `{ "mutex", false }`.
- `SExprBuilder::translateAttrExpr` is the core attribute-expression translator. It builds a `CallingContext`, substitutes `this` / arguments, handles negation (`!`) and the special `"*"` wildcard lock expression.
- `SExprBuilder::translate*` methods cover AST lowering for refs, member access, calls, unary/binary ops, casts, array subscripts, conditional expressions, declarations, and GNU stmt-exprs. Unsupported constructs become `til::Undefined`.
- Local SSA-ish state is tracked with `LVarIdxMap`, `CurrentLVarMap`, `addVarDecl`, `updateVarDecl`, and Phi helpers (`makePhiNodeVar`, `mergeEntryMap`, `mergePhiNodesBackEdge`).
- CFG construction hooks (`enterCFG`, `enterCFGBlock`, `handlePredecessor`, `exitCFGBlockBody`, etc.) populate `til::BasicBlock`, instructions, arguments, and terminators.

Dependencies:
- Heavy dependence on Clang AST node classes, `CFG`, thread-safety attrs, and TIL node classes from `ThreadSafetyTIL.h`.
- Uses `llvm::scope_exit` for recursion-guard cleanup and LLVM string helpers for literal formatting.

Integration role:
- This is the bridge from parsed C/C++/ObjC code plus thread-safety attributes into the intermediate representation consumed by later lock/capability reasoning.
- It also canonicalizes some high-level constructs for the analysis, such as smart-pointer `.get()`, `operator*`, and `operator->` in `CapabilityExprMode`.

Risks:
- Several explicit approximations: unsupported expressions yield `til::Undefined`; nontrivial locals are mostly ignored in `translateDeclStmt`; smart-pointer handling is heuristic.
- `getFirstVirtualDecl` notes multiple inheritance is not handled correctly.
- `translateDeclRefExpr` contains a FIXME for implicit field references in C / attribute contexts, using synthetic projection on `SelfArg`.
- Back-edge Phi handling is conservative and later simplified; correctness depends on `simplifyIncompleteArg`.
- Literal capability expressions like `nullptr`/`0` are silently rejected as nonsense.

Study notes:
- Read `translateAttrExpr`, `translateDeclRefExpr`, and the CFG enter/exit methods first; they explain most of the representation choices.
- The local-variable alias resolution path (`LookupLocalVarExpr`, `VarsBeingTranslated`) is important for stable capability identity.
- The file mixes AST lowering and CFG SSA construction; understanding `addStatement` plus Phi creation is key.

## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyLogical.cpp`
Purpose: implements implication checking over logical expressions (`LExpr`) used in fact-checking capability expressions.

Important symbols/configuration:
- Internal `implies(const LExpr *LHS, bool LNeg, const LExpr *RHS, bool RNeg)` recursively evaluates implication while carrying negation state instead of normalizing the tree up front.
- Handles `And`, `Or`, and `Not` via De Morgan-style recursion; `Terminal` nodes end recursion.
- Public entrypoint: `clang::threadSafety::lexpr::implies(const LExpr *LHS, const LExpr *RHS)` initializes with both sides unnegated.

Dependencies:
- Depends on `ThreadSafetyLogical.h`’s logical expression hierarchy and LLVM RTTI helpers (`cast`).

Integration role:
- Provides the logical entailment primitive used when thread-safety facts are expressed as boolean compositions of capability predicates.

Risks:
- Terminal equality uses pointer equality on `SExpr` leaves, with an explicit FIXME saying semantic equality should be used instead. That can miss logically identical but separately allocated terms.
- The implementation is purely structural and recursive; complex expressions may be sensitive to canonicalization quality done elsewhere.

Study notes:
- The key idea is asymmetric recursion: recurse RHS until terminal, then recurse LHS, then compare terminals.
- The negation flags are the important simplification device; this code avoids explicit rewriting of the expression tree.

## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyTIL.cpp`
Purpose: implements core utilities for the Thread-safety Intermediate Language: opcode printing, thunk forcing, CFG normalization, dominator/post-dominator computation, Phi simplification, and instruction numbering.

Important symbols/configuration:
- `getUnaryOpcodeString` / `getBinaryOpcodeString` map TIL enums to display strings.
- `Future::force` computes deferred expressions and updates `Status`.
- `BasicBlock::addPredecessor` / `reservePredecessors` keep predecessor lists and Phi argument arrays in sync.
- `getCanonicalVal`, `simplifyToCanonicalVal`, and `simplifyIncompleteArg` collapse trivial aliases and redundant/incomplete Phi nodes.
- `BasicBlock::topologicalSort` and `topologicalFinalSort` reorder blocks; `computeDominator` / `computePostDominator` compute tree parents.
- `SCFG::computeNormalForm` performs unreachable-block elimination, dominator/post-dominator setup, final ordering, and instruction renumbering.

Dependencies:
- Depends on the TIL class model from `ThreadSafetyTIL.h` and LLVM/Clang support types like `StringRef`.

Integration role:
- This file is the normalization/runtime support layer for the TIL structures produced by `ThreadSafetyCommon.cpp`.
- Later analyses can rely on stable block order, dominator metadata, and simplified canonical values.

Risks:
- `Future::force` has no visible guard against re-entrancy beyond status mutation.
- CFG normalization assumes no critical edges and that exit-based reverse traversal can reach all relevant blocks; those assumptions are documented in comments, not enforced here.
- Unreachable-block cleanup notes a FIXME about predecessor pointers still referencing dropped blocks.
- Phi simplification is pointer-identity based and conservative around recursion.

Study notes:
- `SCFG::computeNormalForm` is the best entrypoint for understanding block ordering invariants.
- The distinction between initial forward topological sort and final dominator-respecting reverse sort matters for later serialization and analysis passes.
- Phi simplification logic is small but central to keeping the SSA-like IR manageable.

## `sources/llvm-project/clang/lib/Analysis/UninitializedValues.cpp`
Purpose: implements Clang’s source-level uninitialized-variable dataflow analysis over CFG blocks, including classification of uses vs initializations and diagnostic path reconstruction.

Important symbols/configuration:
- `recordIsNotEmpty` and `isTrackedVar` define which locals are analyzed: local non-global, non-exception, non-init-capture, non-implicit variables of scalar/vector/RVV sizeless builtin type, plus non-empty records.
- `DeclToIndex` maps tracked `VarDecl*` to bitvector slots.
- `Value` lattice: `Unknown`, `Initialized`, `Uninitialized`, `MayUninitialized`; merge is bitwise OR.
- `CFGBlockValues` stores per-block dataflow vectors plus scratch merge state.
- `ClassifyRefs` preclassifies `DeclRefExpr`s as `Init`, `Use`, `SelfInit`, `ConstRefUse`, `ConstPtrUse`, or `Ignore`.
- `TransferFunctions` applies block-local effects, reports through `UninitVariablesHandler`, and reconstructs stronger diagnostics with `getUninitUse`.
- `runUninitializedVariablesAnalysis` drives a forward worklist pass, a pruning prepass (`PruneBlocksHandler`), then a reporting pass over only relevant blocks.

Dependencies:
- Uses Clang AST/CFG/analysis infrastructure, `ForwardDataflowWorklist`, Objective-C no-return modeling, OpenMP directive handling, and LLVM bit/paked vector containers.

Integration role:
- This is the main implementation behind warnings/clients that need definite or possible uninitialized-use information in source CFGs.
- It separates classification, transfer, and reporting so diagnostics can be more precise without paying full reporting cost on all blocks.

Risks:
- Tracking is intentionally limited; many types and escape patterns are excluded.
- Unknown effects are modeled conservatively but unevenly: `returns_twice` initializes everything, `analyzer_noreturn` / implicit ObjC no-return set everything to `Unknown`.
- `VisitDeclStmt` notes a FIXME: variables are not explicitly reset to uninitialized when scope is left and re-entered via jumps.
- Trivial callees can suppress some const-ref/const-ptr use classification (`hasTrivialBody` heuristic).
- Diagnostic strengthening in `getUninitUse` depends on CFG structure and successor visitation; edge cases around loops and unreachable labels are handled conservatively.

Study notes:
- The analysis has three separable layers: tracked-variable selection, ref classification, then block dataflow.
- `ClassifyRefs` is essential because plain AST visitation would mis-handle writes, self-init, const-reference passing, and lvalue contexts.
- `getUninitUse` is the most diagnostic-specific logic: it walks backward over predecessors to distinguish “maybe” from “unavoidable unless dead code.”
