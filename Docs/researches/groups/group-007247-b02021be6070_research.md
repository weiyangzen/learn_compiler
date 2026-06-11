## `sources/llvm-project/llvm/unittests/IR/DebugInfoTest.cpp`
Purpose: broad IR debug-info regression suite covering metadata flag parsing, debug-info stripping, `DbgVariableRecord`/`DbgMarker` behavior, assignment tracking, DIBuilder construction APIs, format conversion between legacy `dbg.value` intrinsics and new debug-record form, and a few metadata utility invariants.

Important symbols/configuration: local `parseIR`; `DINode::getFlag/getFlagString/splitFlags`; `stripNonLineTableDebugInfo`; `findDbgValues`, `findDVRDeclares`, `findDVRValues`; `DbgVariableRecord`, `DbgMarker`, `DbgValueInst`; assignment-tracking helpers under `at::` (`getDVRAssignmentMarkers`, `getAssignmentInsts`, `RAUW`, `deleteAssignmentMarkers`, `deleteAll`); `Instruction::mergeDIAssignID`, `dropUnknownNonDebugMetadata`; `Module::convertToNewDbgValues/convertFromNewDbgValues`; many `DIBuilder` creators for files, arrays, strings, fixed-point types, composite types, labels, etc.

Dependencies: IR parser, verifier, `DIBuilder`, `DebugInfoMetadata`, `DebugProgramInstruction`, `IRBuilder`, debug intrinsics, `Transforms/Utils/Local.h`, and internal context impl. Tests use embedded textual IR heavily, including `#dbg_value`/`#dbg_assign` records and `!DIAssignID` attachments.

Integration role: this file is effectively the behavioral contract for LLVM IR debug metadata manipulation. It ties together parsing/autoupgrade, verifier expectations, mutation helpers, metadata ownership/lifetimes, and DIBuilder front-end APIs.

Risks: many tests depend on subtle ordering and ownership semantics, especially use-list order of dbg records, marker absorption/trailing-record sinking, and destructive updates like `eraseFromParent`. These are brittle around representation changes. The strip test also assumes loop metadata rewrites correctly preserve CU reachability and verifier validity.

Study notes: useful clusters are flag parsing tests first, then `DbgVariableRecord` deletion/conversion tests, then assignment-tracking utilities, then DIBuilder construction APIs. The conversion tests are especially important because they encode compatibility expectations between intrinsic-based and record-based debug info.

## `sources/llvm-project/llvm/unittests/IR/DebugTypeODRUniquingTest.cpp`
Purpose: validates LLVMContext-controlled ODR uniquing for debug composite types and update semantics for forward declarations versus definitions.

Important symbols/configuration: `LLVMContext::enableDebugTypeODRUniquing/disableDebugTypeODRUniquing/isODRUniquingDebugTypes`; `DICompositeType::getODRType`, `getODRTypeIfExists`, `buildODRType`; `DINode::FlagFwdDecl`; UUIDs modeled as `MDString`.

Dependencies: `llvm/BinaryFormat/Dwarf.h`, `DebugInfoMetadata`, `LLVMContext`, gtest. No IR parsing; tests operate directly on metadata nodes.

Integration role: covers the metadata uniquing cache that frontends/debug type builders rely on to merge equivalent ODR types across declarations/definitions.

Risks: semantics are intentionally asymmetric. `getODRType` returns cached type regardless of changed non-key fields, while `buildODRType` only promotes a forward decl to a definition once and ignores later incompatible updates. Consumers must not expect structural re-merging after initial definition.

Study notes: `buildODRTypeFields` is the best compact reference for which fields may be populated during promotion. The tests show identifier is the stable key; flags and most payload fields are mutable only during the forward-decl-to-definition transition.

## `sources/llvm-project/llvm/unittests/IR/DemandedBitsTest.cpp`
Purpose: exhaustive property tests for demanded-bits propagation on binary arithmetic, currently addition and subtraction.

Important symbols/configuration: templated `TestBinOpExhaustive`; `DemandedBits::determineLiveOperandBitsAdd/Sub`; helpers from `KnownBitsTest.h` such as `ForeachKnownBits` and `ForeachNumInKnownBits`; 4-bit exhaustive search space.

Dependencies: demanded-bits analysis, `KnownBits`, `APInt`, custom test utilities from `../Support/KnownBitsTest.h`.

Integration role: validates that demanded-bit transfer functions are conservative and stable under redaction of irrelevant known bits, which matters for bit-tracking optimizations and simplifications.

Risks: exhaustive tests are intentionally tiny-width only; they prove transfer-function logic patterns, not performance or large-width corner cases. The “redacted known bits should not matter” check is a strong contract that can break if propagation starts depending on accidentally irrelevant facts.

Study notes: the reference condition is `EvalFn(Value1, Value2) & AOut == EvalFn(Value1 & AB1, Value2 & AB2) & AOut`. That is the core demanded-bits invariant.

## `sources/llvm-project/llvm/unittests/IR/DominatorTreeBatchUpdatesTest.cpp`
Purpose: checks batched dominator/postdominator update legalization and correctness after applying grouped CFG edits.

Important symbols/configuration: aliases `CFGInsert/CFGDelete`, `Insert/Delete`, `DomUpdate`; helper `ToDomUpdates`; `cfg::LegalizeUpdates`; `DominatorTree::applyUpdates`, `PostDominatorTree::applyUpdates`; `CFGBuilder`/`CFGHolder` scaffolding; randomized update-order coverage via `std::shuffle`.

Dependencies: custom `CFGBuilder.h`, `llvm/IR/Dominators.h`, `llvm/Analysis/PostDominators.h`, `GenericDomTreeConstruction.h`, gtest, `<random>`.

Integration role: exercises the batch-update pathway rather than per-edge incremental APIs. It ensures update normalization, postdom reversal handling, and correctness on awkward CFGs such as infinite loops and dead/unreachable regions.

Risks: correctness depends on the mapping between textual CFG updates and real `BasicBlock*` identities created by `CFGBuilder`. Postdom legalization intentionally reverses edges; that semantic difference is easy to mishandle. Randomized tests are deterministic only because the generator seed is fixed.

Study notes: compare `LegalizeDomUpdates` and `LegalizePostDomUpdates` first to see the update canonicalization contract. Then read the “InfiniteLoop” and “DeadBlocks” cases for the hard CFG patterns this path is expected to survive.

## `sources/llvm-project/llvm/unittests/IR/DominatorTreeTest.cpp`
Purpose: comprehensive dominator/postdominator API regression suite covering dominance semantics on reachable/unreachable code, PHIs, edge domination, incremental edge insertion/deletion, IDF determinism, and special terminators like `callbr`.

Important symbols/configuration: helpers `runWithDomTree` and `makeLLVMModule`; APIs under test include `dominates`, `properlyDominates`, `isReachableFromEntry`, `getDescendants`, `updateDFSNumbers`, `recalculate`, `setNewRoot`, `insertEdge`, `deleteEdge`, `compare`; `ForwardIDFCalculator`; `BasicBlockEdge`; incremental CFG editing via `CFGBuilder`.

Dependencies: asm parser, dominator/postdominator analyses, iterated dominance frontier, CFGBuilder helper, LLVM IR instruction classes like `SwitchInst`, `CondBrInst`, `CallBrInst`.

Integration role: this file defines much of the expected public behavior of dominance queries, especially tricky cases involving unreachable blocks, invoke exceptional edges, PHIs, duplicated switch successors, and PDT roots when edges disappear.

Risks: some expectations are non-intuitive, especially “anything dominates unreachable” for instruction queries and PHI mutual dominance within the same block. Incremental edit tests assume verifier-equivalent results compared with full recomputation. There is also manual CFG surgery (`eraseFromParent`, replacing terminators) that can easily invalidate assumptions if surrounding APIs change.

Study notes: `Unreachable` is the densest semantic test; `DeletingEdgesIntroducesUnreachables` and the infinite-loop variants explain PDT root behavior; `IDFDeterminismTest` captures output ordering guarantees, which are often easy to overlook.

## `sources/llvm-project/llvm/unittests/IR/DroppedVariableStatsIRTest.cpp`
Purpose: validates `DroppedVariableStatsIR` heuristics for deciding whether an optimization pass truly dropped variable location info.

Important symbols/configuration: local `parseIR`; `PassInstrumentationCallbacks`, `PassInstrumentation`; `DroppedVariableStatsIR Stats(true)` with `runBeforePass`/`runAfterPass`; debug records removed with `I.dropDbgRecords()`, optionally followed by `eraseFromParent()`.

Dependencies: asm parser, pass instrumentation, legacy/new pass manager headers, inst iteration, debug-record support on instructions. Tests rely on `#dbg_value` record syntax and debug scopes/inlined-at metadata in embedded IR.

Integration role: acts as a policy test for LLVM’s debug-info quality instrumentation, distinguishing acceptable disappearance of debug records from real regressions based on surviving instructions in same/child/inlined scopes.

Risks: scope reasoning is subtle. Results differ for unrelated scopes, child lexical scopes, and shared/non-shared `inlinedAt` chains. The tests simulate passes crudely by deleting the first instruction only, so they validate the scope-matching heuristic more than any real transform.

Study notes: read as a decision table. `BothDeleted` means no drop; `DbgValLost` means drop; `UnrelatedScopes` cancels the drop; `ChildScopes` reintroduces it; the last three tests refine behavior for `inlinedAt` relationships.

## `sources/llvm-project/llvm/unittests/IR/FunctionTest.cpp`
Purpose: unit tests for `llvm::Function` container and attribute behaviors, including lazy arguments, section/alignment/personality metadata, basic-block insertion/splicing/erasure, numbering, and a small C API surface.

Important symbols/configuration: local `parseIR`, `getBBWithName`; `Function::hasLazyArguments`, `stealArgumentListFrom`; `setSection`; `getPointerAlignment(DataLayout)`; block list APIs `insert`, `splice`, `erase`; block numbering via `getBlockNumberEpoch`, `getMaxBlockNumber`, `renumberBlocks`; unwind table APIs `hasUWTable`, `setUWTableKind`; personality APIs including C wrappers `LLVMHasPersonalityFn`, `LLVMSetPersonalityFn`, `LLVMGetOrInsertFunction`.

Dependencies: LLVM IR `Function`, `Module`, asm parser, LLVM C Core API, `DataLayout`, gtest.

Integration role: covers both semantic APIs and intrusive-list behavior for moving `BasicBlock`s within and across functions. Also guards ABI-facing C API wrappers for personality and get-or-insert behavior.

Risks: splice/move tests are sensitive to parentage and use-def cleanup; several tests manually move CFG blocks between functions and include cleanup comments to avoid dangling uses. Block numbering semantics are intentionally monotonic until explicit renumbering, which is easy for consumers to misunderstand.

Study notes: the lazy-argument and numbering tests are the most conceptually important. The splicing tests are mainly container-contract coverage for `Function` as an ilist owner.

## `sources/llvm-project/llvm/unittests/IR/GlobalObjectTest.cpp`
Purpose: verifies `GlobalObject` section-prefix metadata accessors and mutation semantics.

Important symbols/configuration: test fixture initializes a module with `!section_prefix` metadata; APIs under test are `getSectionPrefix()` and `setSectionPrefix()` returning `std::optional<StringRef>`/`bool`.

Dependencies: asm parser, `GlobalObject`, `Module`, gtest/gmock matchers (`Optional`, `StrEq`, `Eq`).

Integration role: covers a narrow metadata feature that influences object-section naming/classification on globals without going through full codegen.

Risks: `setSectionPrefix`’s boolean reports whether metadata presence changed, not simply whether text changed; tests distinguish “already same”, “add metadata”, and “clear metadata”. Consumers can misread that contract.

Study notes: small file, but it cleanly demonstrates the metadata lifecycle: absent -> set -> replace -> clear.

## `sources/llvm-project/llvm/unittests/IR/IRBuilderTest.cpp`
Purpose: large regression suite for `IRBuilder` instruction creation, intrinsic mangling/typing, scalable vector helpers, constrained FP generation, metadata/fast-math propagation, debug-info insertion via `DIBuilder`, and assorted convenience APIs.

Important symbols/configuration: fixture builds `Module`, `Function`, `BasicBlock`, `GlobalVariable`; major APIs include `CreateIntrinsic`, `CreateUnaryIntrinsic`, `CreateFMA`, `CreateStepVector`, `CreateVectorSpliceLeft/Right`, constrained FP controls (`setIsFPConstrained`, `setDefaultConstrainedExcept/Rounding`, `CreateConstrainedFP*`), lifetime intrinsics, `CreateCondBr` with branch weights, `CreateAggregateRet`, fast-math flag APIs and RAII guards, `CreateGlobalString`, debug-location propagation, `DIBuilder` insertion of labels/value/declare/assign records, `createArtificialSubprogram`, append-mode `DIBuilder`, macros/imported entities/finalization behavior.

Dependencies: `IRBuilder`, `DIBuilder`, debug metadata, many intrinsic headers including AArch64, `MDBuilder`, verifier, pattern matching, both `NoFolder` and `InstSimplifyFolder`.

Integration role: this is the main public-contract testbed for IRBuilder ergonomics and correctness, including how it threads type mangling, fast-math state, constrained-FP policy, and debug-info representation through emitted IR.

Risks: highly representation-sensitive. Many tests assume exact emitted opcode/intrinsic choice, exact fast-math flag copying rules, exact debug-record insertion order, and verifier expectations after DI mutations. The scalable-vector and intrinsic-mangling cases are especially important for ABI/tooling stability.

Study notes: break it into themes when reading: intrinsic emission, vector helpers, constrained FP, fast-math/wrap flags, then debug-info/DIBuilder integration. The `DIBuilder` test is especially useful because it shows how end-of-block debug record insertion is expected to behave in the new debug-info model.
