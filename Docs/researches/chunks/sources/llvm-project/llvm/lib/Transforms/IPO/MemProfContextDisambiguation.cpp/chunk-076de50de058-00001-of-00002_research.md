## `sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp`

Partial view: bytes 0-262144, ending mid-`MemProfContextDisambiguation::applyImport`.

**Purpose:** Implements LLVM MemProf context disambiguation for profile-guided heap optimization. It builds a callsite context graph from MemProf metadata or ThinLTO summaries, clones callsites/functions to separate cold vs not-cold allocation contexts, and annotates or records allocation behavior for later optimization.

**Important symbols/configuration:**
- `CallsiteContextGraph<DerivedCCG, FuncTy, CallTy>`: CRTP graph core shared by regular LTO IR and ThinLTO summary workflows.
- `ContextNode`, `ContextEdge`: graph nodes/edges carrying allocation type bits and context IDs.
- `ModuleCallsiteContextGraph`: IR-backed implementation using `Function` and `Instruction *`.
- `IndexCallsiteContextGraph`: ThinLTO summary-backed implementation using `FunctionSummary` and `IndexCall`.
- `IndexCall`: `PointerUnion<CallsiteInfo *, AllocInfo *>` wrapper for summary graph calls/allocations.
- Main graph phases visible: `addAllocNode`, `addStackNodesForMIB`, `updateStackNodes`, `handleCallsitesWithMultipleTargets`, `markBackedges`, `identifyClones`, `mergeClones`, `assignFunctions`.
- Clone naming uses `.memprof.` via `getMemProfFuncName`, `isMemProfClone`, `getMemProfCloneNum`.
- Key hidden options include graph dumping/export (`memprof-export-to-dot`, `memprof-dump-ccg`, `memprof-dot-*`), verification (`memprof-verify-ccg`, `memprof-verify-nodes`), recursion handling, tail-call search depth, clone merging, important-context fixup, and hot/cold allocator support.
- Statistics track clone counts, allocation classification, merge behavior, tail-call recovery, fixups, mismatches, and ThinLTO backend clone duplication.

**Dependencies:** Uses LLVM ADTs (`DenseMap`, `DenseSet`, `MapVector`, `SmallVector`, set helpers), IR types, metadata APIs, ModuleSummaryIndex summaries, GraphWriter/DOT traits, SHA1 hashing, cloning utilities, call promotion utilities, instrumentation/memprof analysis helpers, optimization remarks, and command-line option infrastructure.

**Integration role:** This file bridges MemProf metadata/summaries into concrete cloning decisions. In regular LTO it mutates IR directly: removes memprof/callsite metadata, clones functions, rewrites calls, and adds `"memprof"` allocation attributes. In ThinLTO it records decisions into summary structures (`AllocInfo::Versions`, `CallsiteInfo::Clones`) and later `applyImport` materializes clones and rewrites imported/backend IR. It also emits optimization remarks and optional DOT graph dumps for analysis.

**Key implementation notes:**
- Context IDs are assigned per MIB context and propagated through graph edges.
- Allocation type is stored as bitwise `AllocationType` combinations; ambiguous cold+not-cold falls back to not-cold unless cold-byte threshold logic later chooses cold.
- `updateStackNodes` maps callsite metadata onto graph stack nodes, handles inlining by synthesizing new context nodes, duplicates context IDs when identical stack paths need separate callsite instances, and optionally fixes important cold contexts.
- Tail-call mismatch recovery searches for unique tail-call chains up to `memprof-tail-call-search-depth` and synthesizes missing graph nodes.
- Recursive contexts are handled through configurable callsite/context recursion flags, backedge marking, and deferred cloning.
- `mergeClones` tries to prevent one callsite from calling multiple clones of the same callee by merging compatible callee clone nodes before function assignment.
- ThinLTO backend clone materialization hashes summary clone behavior via `ComputeHash` to avoid duplicate clone bodies, sometimes replacing duplicates with aliases or declarations.

**Risks / sharp edges:**
- Heavy reliance on graph invariants enforced mostly by `assert`; comments note release-build verification gaps.
- Recursive context handling is complex and explicitly contains TODO/FIXME comments around incomplete clone/backedge behavior and imperfect context-id tracking.
- Tail-call chain discovery must be unique; multiple possible chains disable the match to avoid incorrect cloning.
- Indirect/multi-target calls are only conservatively partitioned or skipped in visible code; TODOs mention better ICP/speculative devirtualization handling.
- Alias handling is delicate in ThinLTO, especially weak aliasees prevailing in different modules.
- Function summary clone arrays must stay aligned across callsites/allocs; duplicate clone hashing includes defensive handling for NDEBUG.
- `applyImport` call rewriting avoids `setCalledFunction` to preserve callee type, indicating possible cross-module type mismatch sensitivity.

**Study notes:**
- Start with `CallsiteContextGraph::process` in the unseen portion to understand the top-level phase order.
- Then trace constructor flow for `ModuleCallsiteContextGraph` and `IndexCallsiteContextGraph`; these build the graph and normalize metadata/summary data.
- For correctness, focus on context ID movement helpers: `connectNewNode`, `moveEdgeToExistingCalleeClone`, `moveCalleeEdgeToNewCaller`, and `removeEdgeFromGraph`.
- For cloning behavior, read `identifyClones`, then `mergeClones`, then `assignFunctions`.
- For ThinLTO, pair this file with `ModuleSummaryAnalysis` data structures (`AllocInfo`, `CallsiteInfo`, `MIBInfo`) and the remaining `applyImport` implementation beyond this chunk.
