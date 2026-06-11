## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/PatternMatchTest.cpp`
- Purpose: unit-tests `llvm/CodeGen/GlobalISel/MIPatternMatch.h` against synthetic GlobalISel MIR on the `AArch64GISelMITest` fixture, validating matcher correctness rather than codegen output.
- Important symbols: `mi_match`, integer/FP constant matchers (`m_ICst`, `m_GCst`, `m_GFCst`, `m_ICstOrSplat`), opcode matchers (`m_GAdd`, `m_GMul`, `m_GSub`, `m_GPtrAdd`, `m_GICmp`, `m_GFCmp`), combinators (`m_all_of`, `m_any_of`), deferred binders (`m_DeferredReg`, `m_DeferredType`), semantic helpers (`m_Neg`, `m_Not`, `m_GAddLike`, `m_GDisjointOr`).
- Configuration/dependencies: relies on `GISelMITest.h` setup, `MachineIRBuilder` to synthesize instructions, and an AArch64 `TargetMachine`; most tests skip if `TM` is unavailable.
- Integration role: acts as regression coverage for pattern-match APIs used by GlobalISel combines/legalization/selection. It checks commutativity handling, nested pattern traversal, vector splat recognition, debug-use-sensitive matchers (`m_OneUse`, `m_OneNonDBGUse`), and type-aware matching.
- Risks: tests are dense and API-shaped, so failures may reflect matcher contract changes rather than backend bugs. Coverage is mostly positive-path on synthetic MIR; target-specific operand legality is not the focus.
- Study notes: `MachineInstrBuilder::getReg(N)` is frequently used to inspect defs/uses directly; several tests intentionally validate that matchers look through `G_CONCAT_VECTORS`, casts, and commuted compares while updating predicates via `CmpInst::getSwappedPredicate`.

## `sources/llvm-project/llvm/unittests/CodeGen/InstrRefLDVTest.cpp`
- Purpose: extensive white-box tests for `LiveDebugValues` instruction-reference implementation (`InstrRefBasedImpl.h`), especially machine-location SSA, PHI placement, variable-location joins, and debug-value propagation.
- Important symbols: fixture `InstrRefLDVTest`; helper setup methods `setupLDVObj`, `addMTracker`, `addVTracker`, CFG builders (`setupSingleBlock`, `setupDiamondBlocks`, `setupSimpleLoop`, `setupNestedLoops`, `setupNoDominatingLoop`, `setupBadlyNestedLoops`), MIR parser helper `readMIRBlock`, and wrappers over internals like `buildMLocValueMap`, `placeMLocPHIs`, `pickVPHILoc`, `vlocJoin`, `buildVLocValueMap`.
- Configuration/dependencies: builds a real x86_64 `TargetMachine`, `MachineFunction`, dominator tree, debug metadata (`DIBuilder`), and sometimes parses MIR text. Pulls in private implementation via `../lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.h`, so these tests are tightly coupled to internal data structures like `MLocTracker`, `VLocTracker`, `ValueIDNum`, `DbgOpID`, `DbgValue`.
- Integration role: this is regression coverage for debug-info preservation after instruction selection / register allocation style transformations. It validates register alias handling, spills/restores, call clobbers, meta-instruction filtering, CFG PHI construction, variable-location join semantics on diamonds and loops, and loop-backedge-specific VPHI elimination.
- Risks: highly implementation-aware tests can become brittle when internal numbering, PHI placement heuristics, or location-selection tie-breaks change. Some expectations explicitly document current behavior rather than semantic necessity.
- Study notes: the file is split conceptually into four layers: `produceMLocTransferFunction` tests, machine-location dataflow (`MLoc*`), variable-PHI selection/elimination (`pickVPHILoc`, `vlocJoin`), and end-to-end variable live-in construction (`buildVLocValueMap`). Comments call out known limitations, especially around badly nested loops and speculative PHI elimination.

## `sources/llvm-project/llvm/unittests/CodeGen/LexicalScopesTest.cpp`
- Purpose: validates `LexicalScopes` construction from `MachineInstr` debug locations and its block-dominance queries.
- Important symbols: fixture `LexicalScopesTest`, debug locations `OutermostLoc`, `InBlockLoc`, `NotNestedBlockLoc`, `InlinedLoc`, synthetic opcodes `BeanInst` and meta `DbgValueInst`, and tested APIs `scanFunction`, `findLexicalScope`, `getCurrentFunctionScope`, `dominates`, `getMachineBasicBlocks`, `initialize`, `getFunction`.
- Configuration/dependencies: uses `MFCommon.inc` to create a bogus `MachineFunction`, then builds a fixed diamond CFG plus DI metadata with nested lexical blocks and an inlined call site.
- Integration role: regression coverage for scope range formation, parent/child scope trees, abstract scopes for inlined functions, treatment of empty-debugloc gaps, and ignoring meta instructions when computing scope coverage.
- Risks: range expectations depend on exact scan behavior over instruction order and on `DBG_VALUE` remaining meta-only for scope purposes. Tests are synthetic and do not exercise unusual MIR constructs beyond simple branches.
- Study notes: good map of `LexicalScopes` semantics: function scope spans all real instructions; nested scopes only cover instructions explicitly carrying that scope; inlined concrete scopes get a matching abstract scope root; empty `DebugLoc` gaps are only “real” if another scope occupies the intervening region.

## `sources/llvm-project/llvm/unittests/CodeGen/LowLevelTypeTest.cpp`
- Purpose: exercises `LLT` and `LowLevelTypeUtils` behavior for scalar, token, vector, pointer, constexpr, and shape-transformation APIs used heavily by GlobalISel.
- Important symbols: constructors `LLT::scalar`, `token`, `pointer`, `vector`, `fixed_vector`, `scalable_vector`, `scalarOrVector`; mutation/query APIs `changeElementType`, `changeElementSize`, `changeElementCount`, `multiplyElements`, `divide`, `isFixedVector`, `isScalableVector`; conversion helper `getLLTForType`.
- Configuration/dependencies: uses plain `LLVMContext`, `DataLayout`, IR `Type` builders, `TypeSize`, and debug-only death tests for invalid pointer element-size mutation.
- Integration role: provides contract coverage for the low-level type abstraction that backs GlobalISel legalization and instruction builders, including address-space-sensitive pointer typing and scalable vector sizing.
- Risks: some assertions intentionally encode LLT invariants that may be surprising, e.g. `LLT::scalar(0)` being treated as token-equivalent. Pointer-size tests depend on `DataLayout`.
- Study notes: the file is a compact reference for LLT semantics: vectors preserve element type identity, pointer vectors are first-class, `changeElementCount` can move between scalar/fixed/scalable forms, and many operations are `constexpr`-validated via `static_assert`.

## `sources/llvm-project/llvm/unittests/CodeGen/MFCommon.inc`
- Purpose: shared test-only scaffolding for CodeGen unit tests that need `MachineFunction`/`MachineInstr` construction without depending on a real backend.
- Important symbols: `BogusTargetLowering`, `BogusFrameLowering`, `BogusRegisterInfo`, `BogusTargetInstrInfo`, `BogusSubtarget`, `BogusTargetMachine`, plus helpers `createTargetMachine()` and `createMachineFunction(...)`.
- Configuration/dependencies: stubs out required target interfaces with minimal implementations; `BogusTargetMachine` manually seeds `MCAsmInfo`, `MCRegisterInfo`, and `MCSubtargetInfo` because the triple is empty.
- Integration role: enables tests like `LexicalScopesTest` and `MachineBasicBlockTest` to allocate MIR objects and use `BuildMI` without target-specific setup cost.
- Risks: behavior is intentionally skeletal. Any test that accidentally relies on real register classes, frame lowering, or target lowering semantics will get misleading results.
- Study notes: `TargetOptions::EmitCallSiteInfo = true` is explicitly enabled; `MachineModuleInfo` in `createMachineFunction` is temporary, so this helper is suitable for isolated `MachineFunction` construction, not broader module/MMI interaction tests.

## `sources/llvm-project/llvm/unittests/CodeGen/MIR2VecTest.cpp`
- Purpose: tests MIR embedding vocabulary construction and symbolic embedding generation for `llvm/CodeGen/MIR2Vec.h`.
- Important symbols: `MIRVocabulary::extractBaseOpcodeName`, `MIRVocabulary::create`, `createDummyVocabForTest`, canonical index/key queries (`getCanonicalIndexForBaseName`, `getStringKey`, `getCanonicalSize`), `MIREmbedder::create`, `SymbolicMIREmbedder::create`, and per-IR-unit embedding APIs `getMInstVector`, `getMBBVector`, `getMFunctionVector`.
- Configuration/dependencies: real x86_64 `TargetMachine`, `TargetInstrInfo`, `TargetRegisterInfo`, and `MachineFunction`; helper fixtures synthesize a vocabulary from simple `Embedding` maps and create real machine instructions by opcode name.
- Integration role: validates opcode canonicalization, deterministic vocab indexing, required non-empty vocab sections, handling of unknown opcodes, physical vs virtual register operand lookup, and reachability-sensitive function embedding.
- Risks: some expectations are target-specific and intentionally loose (`canonical size > 6880` for X86). Tests assume opcode names like `NOOP`, `RET64`, `MOV32rr`, and register-class names such as `GR32`.
- Study notes: the embedding math is additive and weight-scaled by global MIR2Vec weights (`OpcWeight`, `RegOperandWeight`, `CommonOperandWeight`). Function embeddings only include reachable blocks, which is explicitly exercised.

## `sources/llvm-project/llvm/unittests/CodeGen/MachineBasicBlockTest.cpp`
- Purpose: narrowly tests `MachineBasicBlock` debug-location search helpers across forward/reverse iterators and around meta instructions.
- Important symbols: `findDebugLoc`, `rfindDebugLoc`, `findPrevDebugLoc`, `rfindPrevDebugLoc`; synthetic `COPY` and `DBG_VALUE` instructions inserted into one `MachineBasicBlock`.
- Configuration/dependencies: uses `MFCommon.inc` for a dummy machine function and builds minimal DI metadata to create several `DebugLoc` instances.
- Integration role: regression coverage for APIs that passes use when assigning or preserving instruction locations while skipping debug-only instructions.
- Risks: very small-scope test; it assumes `DBG_VALUE` remains a debug/meta instruction excluded from normal debug-loc traversal.
- Study notes: the test clarifies exact semantics: `findDebugLoc` searches forward for the next non-debug instruction loc, `findPrevDebugLoc` searches backward, and empty blocks return default `DebugLoc()`.

## `sources/llvm-project/llvm/unittests/CodeGen/MachineDomTreeUpdaterTest.cpp`
- Purpose: sanity-tests `MachineDomTreeUpdater` in both eager and lazy modes on parsed MIR with real dominator and post-dominator trees.
- Important symbols: fixture `MachineDomTreeUpdaterTest` deriving from `CodeGenTestBase`; APIs `hasDomTree`, `hasPostDomTree`, `isEager`, `isLazy`, `hasPendingUpdates`, `hasPendingDeletedBB`, `deleteBB`, `flush`.
- Configuration/dependencies: parses embedded x86_64 MIR with `parseMIR`, builds `MachineDominatorTree` and `MachinePostDominatorTree`, and uses a switch-like CFG with five blocks.
- Integration role: verifies that structural CFG edits (`removeSuccessor`, `deleteBB`) are reflected immediately in eager mode and deferred in lazy mode while preserving tree validity.
- Risks: coverage is minimal and only exercises block deletion after edge removal; more complex update batches or insertions are not covered here.
- Study notes: useful as a behavioral contrast file: in lazy mode the deleted block still has a dom-tree node until `flush()`, and `hasPendingDeletedBB()` is the observable state transition.

## `sources/llvm-project/llvm/unittests/CodeGen/MachineInstrBundleIteratorTest.cpp`
- Purpose: validates construction and comparison behavior of `MachineInstrBundleIterator` for bundled and unbundled ilist nodes, including reverse iterator conversions.
- Important symbols: synthetic node types `MyBundledInstr` and `MyUnbundledInstr`; iterator aliases for forward/reverse and const/non-const bundle iterators; tests for constructor death conditions and comparison operators.
- Configuration/dependencies: no target setup; relies only on `MachineInstrBundleIterator.h`, `ilist_node`, `simple_ilist`, and gtest death tests.
- Integration role: regression coverage for iterator API safety: bundled iterators must not be initialized from already-bundled nodes/iterators, comparison operators must avoid accidental converting constructors, and reverse/forward explicit conversions must preserve positions.
- Risks: debug-only death tests mean some safety checks only run under assertions; release builds only exercise non-fatal semantics.
- Study notes: the file is mostly about type/iterator law, not machine instructions themselves. The `static_assert(!std::is_convertible_v<...>)` checks are especially relevant for preventing subtle implicit-conversion bugs in iterator code.
