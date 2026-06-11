## `sources/llvm-project/llvm/include/llvm/Support/GenericDomTree.h`
Purpose: generic dominator/post-dominator tree container and query API over graph nodes, parameterized by `NodeT` and `IsPostDom`. It owns tree nodes, roots, node-indexing, DFS numbering, incremental update entrypoints, and dominance queries.

Important symbols/configuration: `DomTreeNodeBase` stores `TheBB`, `IDom`, child/sibling links, `Level`, and cached DFS intervals. `DomTreeNodeTraits` defines how to get a node’s parent and entry block. `DominatorTreeBase` exposes `dominates`, `properlyDominates`, `findNearestCommonDominator`, `applyUpdates`, `insertEdge`, `deleteEdge`, `splitBlock`, `verify`, and `recalculate`. Storage/indexing differs based on `GraphHasNodeNumbers<NodeT *>`. Postdom trees allow multiple roots plus a virtual `nullptr` root.

Dependencies/integration: depends on `GraphTraits`, `GraphDiff`, `CFGUpdate`, allocator utilities, and `DomTreeBuilder` routines declared here and implemented in `GenericDomTreeConstruction.h`. Other analyses can use DFS intervals and tree structure for fast dominance checks.

Risks: strong assumptions that graph `NodeRef` and parent types are pointers; stale block numbering is guarded by `BlockNumberEpoch` asserts. DFS numbering is lazily maintained and can be invalid after updates. Unreachable nodes are treated specially, especially for postdoms and split/update paths.

Study notes: the header is mostly the public/stateful shell; actual construction/update algorithms live elsewhere. Focus on node storage/indexing, child-list maintenance, and the fast-vs-slow dominance query path.

## `sources/llvm-project/llvm/include/llvm/Support/GenericDomTreeConstruction.h`
Purpose: implements dominator tree construction, incremental maintenance, and verification. Full rebuilds use Semi-NCA; dynamic insert/delete updates use depth-based search algorithms described in the file comment.

Important symbols/configuration: `SemiNCAInfo<DomTreeT>` is the central worker. `InfoRec` holds DFS/Semi/Label/IDom data plus reverse children. `runDFS`, `runSemiNCA`, `FindRoots`, `CalculateFromScratch`, `InsertEdge`, `DeleteEdge`, `ApplyUpdates`, and `Verify` are the core routines. `BatchUpdateInfo` tracks CFG views and whether a batch already forced a rebuild.

Dependencies/integration: tightly coupled to `DominatorTreeBase` internals via friendship. Uses `GraphDiff` snapshots for pre/post CFG views, `children`/`inverse_children`, debug logging, and verification helpers. This is the backend for the public `DomTreeBuilder::*` functions declared in `GenericDomTree.h`.

Risks: algorithmic complexity is data-dependent; worst-case rebuilds and verification can be expensive (`O(N^2)` to `O(N^3)`). Postdom roots are tricky because of infinite loops and virtual root handling; root-set mismatches can force full recalculation. Incremental update correctness depends on balanced/legalized CFG update sequences.

Study notes: separate mentally into four concerns: DFS numbering and Semidoms, root discovery, incremental insertion/deletion cases, and verification. The postdom special cases are where most subtlety lives.

## `sources/llvm-project/llvm/include/llvm/Support/GenericIteratedDominanceFrontier.h`
Purpose: computes iterated dominance frontiers (IDF), optionally pruned by live-in information, for SSA phi placement or reverse-IDF use cases.

Important symbols/configuration: `IDFCalculatorBase<NodeTy, IsPostDom>` stores a dominator tree reference, defining blocks, optional live-in blocks, and a customizable `ChildrenGetterTy`. `calculate` uses a priority queue keyed by `(dom-level, DFSNumIn)` and walks dominator subtrees plus CFG edges to accumulate frontier blocks deterministically.

Dependencies/integration: relies on `DominatorTreeBase` for tree nodes, levels, DFS numbering, and node lookup; relies on `GraphTraits` children in normal or inverse direction depending on `IsPostDom`. The customization point is `IDFCalculatorDetail::ChildrenGetterTy`.

Risks: `DefBlocks` and optional `LiveInBlocks` are stored as raw pointers to external sets and must outlive the calculator. The algorithm assumes dominance tree nodes exist for defining blocks; unreachable defs are skipped. Determinism depends on valid DFS numbering.

Study notes: the key insight is that it does not build an explicit DJ-graph. Understand the role of `RootLevel` filtering and why live-in pruning happens only when a candidate frontier node is found.

## `sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfo.h`
Purpose: declares generic loop and loop-forest abstractions over CFG-like graphs, centered on natural loops with a single entry header.

Important symbols/configuration: `LoopBase<BlockT, LoopT>` stores parent loop, subloops, ordered block list, and dense membership set; exposes loop queries such as `contains`, `isLoopExiting`, `getNumBackEdges`, exit/preheader/latch queries, mutation helpers, verification, and printing. `LoopInfoBase<BlockT, LoopT>` owns top-level loops, block-to-innermost-loop mapping, allocation, and high-level analysis/update APIs.

Dependencies/integration: depends on `GenericDomTree.h` for loop discovery and dominance-based reasoning; uses `GraphTraits` traversal utilities, `BumpPtrAllocator`, and block numbering support when available.

Risks: structure assumes natural loops only, not arbitrary SCCs. Many mutators require callers to keep `LoopInfoBase` mappings and hierarchy consistent. With `GraphHasNodeNumbers`, stale numbering is guarded by `BlockNumberEpoch` asserts. Destroyed loop pointers are intentionally left address-stable, so dereferencing invalid loops is a bug.

Study notes: this header is mostly API and invariants. The actual construction and many helpers are implemented in `GenericLoopInfoImpl.h`; read both together.

## `sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfoImpl.h`
Purpose: out-of-line/template implementation for loop queries, verification, and stable loop discovery/population.

Important symbols/configuration: implements exit/preheader/latch helpers, `addBasicBlockToLoop`, `replaceChildLoopWith`, `verifyLoop`, and printing. Loop discovery uses `discoverAndMapSubloop`, then `PopulateLoopsDFS` to populate block/subloop vectors in stable order. `LoopInfoBase::analyze` performs a dominator-tree postorder walk, finds backedges via domination, builds loops, then does a forward CFG traversal to finalize ordering.

Dependencies/integration: consumes `DomTreeBase<BlockT>` and graph traversal utilities (`post_order`, `inverse_children`, `depth_first`). Verification recomputes a fresh `LoopInfoBase` and compares loop structure recursively.

Risks: correctness depends on dominance-based identification of headers/backedges; irreducible SCCs remain outside this model. Verification is debug-heavy and can be expensive. Stable ordering logic is subtle: top-level loops are stored reverse program order, then different getters re-order as needed.

Study notes: the two-phase algorithm matters: reverse traversal maps membership cheaply, forward DFS establishes deterministic block/subloop order. This file explains how LLVM keeps loop forests stable across predecessor order differences.

## `sources/llvm-project/llvm/include/llvm/Support/GlobPattern.h`
Purpose: declares a glob matcher supporting `?`, `*`, bracket classes/ranges/negation, optional brace expansion, and escaping.

Important symbols/configuration: `GlobPattern::create` parses a pattern, optionally limiting brace-expanded subpatterns via `MaxSubPatterns`; empty `MaxSubPatterns` disables brace expansion entirely. `match` tests input strings. Fast-path helpers expose `isTrivialMatchAll`, `prefix`, `suffix`, and `longest_substr`. Internal `SubGlobPattern` stores parsed pattern bytes and bracket metadata (`NextOffset`, `Bytes`).

Dependencies/integration: uses `Expected`/`Error` for parse failures, `BitVector` for bracket byte sets, `SmallVector`, and `StringRef`. This is a header declaration only; parsing/matching logic is out of line.

Risks: parsing semantics intentionally differ from shell path globs because `*` matches path separators too. Several edge cases are explicitly invalid (`[]`, `{}`, `{a}`), and brace nesting is unsupported. Callers must choose whether brace expansion is enabled and bound expansion count to avoid blowups.

Study notes: the fast helpers suggest the implementation optimizes around plain prefix/suffix and literal substrings before full matching. The bracket representation implies character-class matching is byte-oriented.

## `sources/llvm-project/llvm/include/llvm/Support/GraphWriter.h`
Purpose: generic DOT graph emission framework built on `GraphTraits` plus optional `DOTGraphTraits` customization.

Important symbols/configuration: `GraphWriterBase<GraphType, Derived>` writes graph headers, nodes, edge ports, HTML or record labels, and edges. `DOT::EscapeString`, `DOT::getColorString`, `DisplayGraph`, `GraphProgram::Name`, `WriteGraph`, `dumpDotGraphToFile`, and `ViewGraph` form the public utility surface. `NodeRef` is required to be a pointer.

Dependencies/integration: integrates with `DOTGraphTraits` for graph/node labels, attributes, hidden-node filtering, edge label semantics, bottom-up rendering, and custom graph features. Uses filesystem APIs to open output files and optional external Graphviz programs to display graphs.

Risks: heavy trait-driven behavior means incorrect `DOTGraphTraits` specializations can break output shape or port numbering. Node IDs are raw pointer addresses, so output identity is process-specific. Edge label handling truncates after 64 ports; HTML/record rendering paths differ.

Study notes: this is a reusable printer scaffold, not graph logic itself. The most important extension points are `DOTGraphTraits` hooks and `emitEdge`/`writeNode` behavior around source/destination ports.

## `sources/llvm-project/llvm/include/llvm/Support/HashBuilder.h`
Purpose: generic, endianness-aware hash composition layer that lets callers hash structured values without teaching the hasher about those types.

Important symbols/configuration: `HashBuilderBase` forwards `update`, `final`, and `result` to an owned or referenced hasher. `HashBuilder<HasherT, Endianness>` adds overloads for integral/enum values, `ArrayRef`, `StringRef`, pairs, tuples, ranges, and ADL-discovered `addHash` for user types. Range APIs distinguish `addRange` (includes size) from `addRangeElements` (size ignored). `adjustForEndiannessAndAdd` uses `support::endian::byte_swap`.

Dependencies/integration: builds on `ArrayRef`, `StringRef`, endian helpers, detection idioms, and LLVM hashing primitives. Also provides a default `hash_value` for types supporting `addHash` via an internal `HashCodeHasher`.

Risks: callers must understand collision boundaries: variable-size types need explicit size encoding unless intentionally omitted. Performance fast paths only apply for pointer iterators/native endianness/hashable data. `addHash` implementations that call `update` directly must handle endianness and size framing themselves.

Study notes: this is a compositional API rather than a specific hash algorithm. The key design idea is separating serialization/framing policy from the underlying hasher.

## `sources/llvm-project/llvm/include/llvm/Support/HashingOutputBackend.h`
Purpose: virtual output backend that does not persist files; it hashes emitted output content and records per-path hashes, useful for determinism checks.

Important symbols/configuration: `HashingStream<HasherT>` is a `raw_pwrite_stream` backed by an in-memory `SmallVector<char>` and a `HashBuilder`. `final()` hashes the full buffer. `HashingOutputBackend<HasherT>` implements `OutputBackend`, storing output hashes in a `StringMap` guarded by `std::mutex`. `HashingOutputFile<HasherT>` finalizes hash on `keep()` and discards trivially on `discard()`.

Dependencies/integration: plugs into `VirtualOutputBackend` / `VirtualOutputConfig` infrastructure. Uses `toStringRef` and `toHex` for result storage and presentation, and `raw_pwrite_stream` so clients can write as though targeting a file.

Risks: despite “no disk” behavior, content is still buffered entirely in memory before hashing; this is not streaming hashing of writes. `outputFiles()` and `getHashValueForFile()` are documented as not thread-safe during concurrent writes. Hash string storage depends on `HasherT::final()` returning something compatible with `toStringRef`.

Study notes: good example of adapting LLVM’s output abstraction layer for testing. The backend records raw hash bytes internally, returning hex only on query.

## `sources/llvm-project/llvm/include/llvm/Support/HexagonAttributeParser.h`
Purpose: declares a Hexagon-specific ELF compact attribute parser.

Important symbols/configuration: `HexagonAttributeParser` derives from `ELFCompactAttrParser`. `DisplayHandler` maps `HexagonAttrs::AttrType` tags to member parsing/display routines. `handler(uint64_t Tag, bool &Handled)` is overridden; `DisplayRoutines[]` is the static dispatch table. Constructors bind the Hexagon tag-name map and vendor string `"hexagon"`.

Dependencies/integration: depends on `ELFAttrParserCompact.h` base behavior and `HexagonAttributes.h` tag definitions. Optional `ScopedPrinter` integration suggests this parser formats decoded attributes for tools like object-file inspectors.

Risks: actual attribute-specific handlers are not visible here, so behavior for unsupported tags is determined out of line. The dispatch table must stay aligned with `HexagonAttributes` enumerators and underlying ELF attribute encoding.

Study notes: this header is mostly wiring. The important relationship is parser subclass + target tag registry.

## `sources/llvm-project/llvm/include/llvm/Support/HexagonAttributes.h`
Purpose: defines Hexagon ELF attribute tag identifiers and exposes a tag-name map lookup.

Important symbols/configuration: `HexagonAttrs::getHexagonAttributeTags()` returns the `TagNameMap`. `AttrType` enumerates known tags: `ARCH`, `HVXARCH`, `HVXIEEEFP`, `HVXQFLOAT`, `ZREG`, `AUDIO`, `CABAC`.

Dependencies/integration: used by `HexagonAttributeParser` and likely ELF/object tooling that needs symbolic names for Hexagon-specific attributes.

Risks: the enum values are ABI/protocol-facing and must match actual Hexagon ELF attribute encodings. The header alone does not document semantics of each tag value.

Study notes: small but target-specific ABI metadata surface; useful when tracing how LLVM decodes architecture attributes from object files.

## `sources/llvm-project/llvm/include/llvm/Support/IOSandbox.h`
Purpose: lightweight compile-time-optional guard for detecting forbidden I/O in sandboxed contexts.

Important symbols/configuration: when `LLVM_ENABLE_IO_SANDBOX` is enabled, `llvm::sys::sandbox::Enabled` is a thread-local flag manipulated via RAII `ScopedSetting`, `scopedEnable()`, and `scopedDisable()`. `violationIfEnabled()` raises `reportFatalInternalError("IO sandbox violation")`. When disabled, the API becomes no-op stubs.

Dependencies/integration: uses `SaveAndRestore<bool>` and fatal error handling. Intended for code paths that want to enforce “no I/O” dynamically while keeping call sites cheap when the feature is off.

Risks: enforcement is cooperative; only code that explicitly calls `violationIfEnabled()` is checked. State is thread-local, so cross-thread behavior depends on each thread’s flag. Fatal termination is hard failure, not recoverable error propagation.

Study notes: this is an instrumentation/safety hook, not OS sandboxing. The dual-mode stub design keeps callers source-compatible regardless of build configuration.

## `sources/llvm-project/llvm/include/llvm/Support/InitLLVM.h`
Purpose: RAII bootstrap helper for LLVM tools’ `main`, handling process-wide initialization and teardown.

Important symbols/configuration: `InitLLVM` constructor takes `Argc`/`Argv` plus booleans for pipe-signal exit handling and POSIX utility signal handling. Destructor calls `llvm_shutdown()` per comment. Members include `BumpPtrAllocator Alloc`, UTF-8-normalized `Args`, and optional `PrettyStackTraceProgram`.

Dependencies/integration: ties into pretty stack traces, allocator support, and platform-specific argument normalization. Intended as a one-liner at tool startup.

Risks: the significant behavior is mostly out of line, so callers rely on documented side effects. The class mutates argv storage/representation on some platforms. Lifetime matters: shutdown occurs in destructor, so accidental early destruction would change global LLVM static cleanup timing.

Study notes: this is infrastructure glue for command-line tools. The comments are the main contract: crash reporting, allocation-failure handling, Windows UTF-8 argv normalization, and managed-static cleanup.

## `sources/llvm-project/llvm/include/llvm/Support/InstructionCost.h`
Purpose: represents instruction cost values with saturation arithmetic and an explicit validity state.

Important symbols/configuration: `InstructionCost` stores scaled `Value` and `CostState` (`Valid` or `Invalid`). Constructor multiplies external cost units by `CostGranularity = 4`. Arithmetic operators propagate `Invalid` and saturate on overflow using `MathExtras` helpers. Comparisons are lexicographic on `(State, Value)`, making all valid costs sort before invalid ones. `map` applies a function only when valid.

Dependencies/integration: designed for cost models and transformation heuristics; depends on overflow helpers and `raw_ostream` printing defined out of line.

Risks: `getValue()` asserts validity, so callers must not treat invalid as “unknown but usable.” Internal scaling means raw stored `Value` is not user-facing; direct transformations must preserve granularity semantics. Division by `InstructionCost` relies on RHS internal scaled value and does not guard here against zero-cost RHS.

Study notes: the main design choice is distinguishing “very expensive but valid” from “invalid/unrepresentable.” Saturation avoids overflow explosions when aggregating many costs.

## `sources/llvm-project/llvm/include/llvm/Support/IntegerInclusiveInterval.h`
Purpose: inclusive integer interval value type plus utilities for parsing, containment checks, printing, and interval merging.

Important symbols/configuration: `IntegerInclusiveInterval` stores `Begin`/`End` with assertions enforcing `Begin <= End`; supports singleton construction, `contains`, `overlaps`, `print`, and equality. `IntegerInclusiveIntervalUtils` declares `IntervalList`, `parseIntervals`, `contains`, `printIntervals`, and `mergeAdjacentIntervals`.

Dependencies/integration: uses `Expected`/`Error` for parse failures and `SmallVector`/`ArrayRef` containers. Suitable for debug/bisection-style interval specifications mentioned in the comment.

Risks: ordering/non-overlap requirements for parsed interval strings are documented but implementation is out of line. Assertions protect setters/constructors only in checked builds. Semantics are inclusive, which is easy to misuse if callers expect half-open ranges.

Study notes: clean utility header with an explicit textual format contract (`1-10,20-30,45` or alternate separator). Adjacent merging is a separate utility, not automatic normalization.

## `sources/llvm-project/llvm/include/llvm/Support/InterleavedRange.h`
Purpose: lightweight formatting wrapper for printing ranges with separators and optional surrounding delimiters.

Important symbols/configuration: `InterleavedRange<Range>` stores range reference plus `Separator`, `Prefix`, `Suffix`; `operator<<` uses `llvm::interleave` to print elements. Convenience helpers `interleaved` and `interleaved_array` produce common formatting shapes. `str()` and implicit `std::string` conversion materialize formatted output.

Dependencies/integration: depends on `STLExtras` interleave helper, `StringRef`, and `raw_ostream`. Works with any range whose elements are stream-printable; the range type itself need not define `operator<<`.

Risks: stores the range by reference, so temporaries/lifetime mistakes would be unsafe if the formatter object outlives the source range. Implicit `std::string` conversion can allocate unexpectedly in performance-sensitive paths.

Study notes: purely ergonomic output utility. The design mirrors LLVM’s broader formatter pattern: create a small wrapper object and let stream insertion do the work.
