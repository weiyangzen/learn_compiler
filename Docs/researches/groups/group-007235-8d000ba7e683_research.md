## `sources/llvm-project/llvm/unittests/CodeGen/MachineInstrTest.cpp`
- Purpose: exercises `MachineInstr` identity, hashing, printing, span/iterator behavior, extra-info storage, debug operand marking, `BuildMI` metadata propagation, operand splicing, and bundle-aware erasure semantics.
- Important symbols/config: `createMCContext()` builds a minimal ELF `MCContext`; `checkHashAndIsEqualMatch()` asserts `MachineInstrExpressionTrait::isEqual` stays symmetric and consistent with `getHashValue`; `HasMIMetadata` matcher checks `DebugLoc` plus `PCSections`.
- Dependencies: heavy CodeGen/MC/IR test scaffolding plus `MFCommon.inc` for `MachineFunction` creation; uses raw `MCInstrDesc`/`MCOperandInfo` literals instead of target tables.
- Integration role: protects low-level invariants relied on by CSE-like MI hashing, debug printing, extra metadata transport, builder overloads, operand list mutation, and bundle editing in machine IR passes.
- Risks: tests rely on synthetic descriptors and sentinel register values (`0`, negative-cast virtual regs), so failures usually indicate semantic changes in generic `MachineInstr` helpers rather than target behavior; string-based print checks are brittle to formatting changes.
- Study notes: the extra-info tests are the clearest map of which side-channel fields live on `MachineInstr` (`MMOs`, pre/post symbols, heap alloc marker, `PCSections`, MMRA metadata) and how setters preserve unrelated payload.

## `sources/llvm-project/llvm/unittests/CodeGen/MachineOperandTest.cpp`
- Purpose: validates `MachineOperand` mutation, printing, hashing, and identity across many operand kinds.
- Important symbols/config: `ChangeToTargetIndexTest` covers in-place kind mutation; print tests cover reg masks, subregs, constant ints, CPIs, target indices, JTIs, external symbols, globals, lane masks, live-outs, metadata, `MCSymbol`, CFI, intrinsic IDs, and predicates; `HashValue` checks semantic rather than pointer-based hashing.
- Dependencies: `MFCommon.inc` for `MachineFunction` allocation, `ModuleSlotTracker` for metadata printing, and lightweight MC context setup for `MCSymbol` cases.
- Integration role: anchors assembly/debug formatting and equality semantics for machine operands, which affect MIR dumps, diagnostics, caches, and tests across CodeGen.
- Risks: most assertions compare exact printed strings, so legitimate presentation changes will break tests; metadata/live-out cases depend on printing fallback paths when no TRI or machine function context is supplied.
- Study notes: this file is a compact reference for the human-readable syntax LLVM uses for each operand class when target metadata is unavailable.

## `sources/llvm-project/llvm/unittests/CodeGen/PassManagerTest.cpp`
- Purpose: tests the new-pass-manager integration for machine-function analyses and pass adaptors, including cross-registration with IR analyses and diagnostic forwarding.
- Important symbols/config: `TestFunctionAnalysis` counts IR instructions; `TestMachineFunctionAnalysis` retrieves the function-analysis result through `FunctionAnalysisManagerMachineFunctionProxy`; `TestMachineFunctionPass` and `TestMachineModulePass` accumulate counts to prove execution order; `ReportWarningPass` emits a context warning.
- Dependencies: `PassBuilder`, `MachinePassManager`, `MachineModuleAnalysis`, `FunctionAnalysisManagerModuleProxy`, `MachineFunctionAnalysisManagerModuleProxy`, and parsed inline IR.
- Integration role: verifies that module/function/machine-function managers and adaptors compose correctly, that machine passes can see IR analyses, and that machine-pass diagnostics surface through the normal LLVM diagnostic path.
- Risks: test expectations are sequence-sensitive; changes in pass invalidation or adaptor traversal order can trip count vectors without indicating a deep correctness regression.
- Study notes: the `Basic` test is a good minimal example of wiring `MFAM` into the new PM, including the requirement to register `MachineModuleAnalysis(MMI)` explicitly.

## `sources/llvm-project/llvm/unittests/CodeGen/RegAllocBasicTest.cpp`
- Purpose: regression test for deterministic `CompSpillWeight` ordering in the basic register allocator.
- Important symbols/config: constructs three `LiveInterval`s with controlled weights/register numbers and checks both pairwise comparator outcomes and `std::priority_queue` ordering.
- Dependencies: private allocator header `../../lib/CodeGen/RegAllocBasic.h`, `LiveInterval`, and standard `priority_queue`.
- Integration role: protects allocator determinism when spill weights tie, preventing heap-layout-dependent behavior across ASAN or unrelated memory perturbations.
- Risks: this targets comparator semantics only; it does not validate broader allocator behavior or tie-break policy desirability.
- Study notes: the intended priority rule is “higher spill weight first, then higher virtual register number for equal weights.”

## `sources/llvm-project/llvm/unittests/CodeGen/RegAllocScoreTest.cpp`
- Purpose: validates `calculateRegAllocScore()` counting and weighting logic.
- Important symbols/config: imports global CLI weights (`CopyWeight`, `LoadWeight`, `StoreWeight`, `CheapRematWeight`, `ExpensiveRematWeight`); builds a static table of mock `MCInstrDesc`s with opcode/flag combinations for copy/load/store/remat/debug/inlineasm/kill.
- Dependencies: private header `../lib/CodeGen/RegAllocScore.h`, `MFCommon.inc`, synthetic `MachineBasicBlock` frequency lambda, and a caller-supplied remat classifier.
- Integration role: ensures score accumulation ignores debug/kill/inline-asm noise, counts mixed `MayLoad`/`MayStore` cases correctly, and computes the weighted scalar score from per-class counts.
- Risks: test couples directly to descriptor-flag interpretation and externally defined `cl::opt` defaults; CLI default changes or scoring-category refactors will shift expectations.
- Study notes: useful for understanding that rematerialization classification is external to instruction flags, while load/store/copy classification is descriptor-driven.

## `sources/llvm-project/llvm/unittests/CodeGen/RegisterTest.cpp`
- Purpose: checks encoding/decoding of stack-slot pseudo-registers in `Register`.
- Important symbols/config: covers `Register::index2StackSlot`, `Register::StackSlotZero`, `Register::StackSlotMask`, `Register::MaxFrameIndexBitwidth`, and `stackSlotIndex()`.
- Dependencies: only `llvm/CodeGen/Register.h` and gtest.
- Integration role: protects the bit-level ABI for representing frame indices as `Register` values, which matters anywhere stack slots flow through generic register APIs.
- Risks: boundary math assumes current bit-width constants; any encoding redesign will require coordinated updates here and in consumers.
- Study notes: the tests emphasize signed range handling, especially the most negative encodable frame index.

## `sources/llvm-project/llvm/unittests/CodeGen/RematerializerTest.cpp`
- Purpose: extensive behavioral coverage for `Rematerializer`, including dependency ordering, region partitioning, reuse, user transfer, live-interval updates, subregister handling, and rollback.
- Important symbols/config: `RematerializerTest` derives from `CodeGenTestBase`; `parseMIRAndInit()` parses MIR, builds rematerialization regions from basic-block and terminator boundaries, initializes `LiveIntervals`, runs `Rematerializer::analyze()`, and exposes helpers/macros like `EXPECT_REMAT` and `ASSERT_REGION_SIZES`.
- Dependencies: `Rematerializer`, `LiveIntervalsAnalysis`, `RegisterPressure`, MIR snippets targeting AMDGPU (`amdgcn--`, `gfx950`), and `Rollbacker` listener support.
- Integration role: this is effectively a specification suite for region-based rematerialization APIs (`rematerializeToRegion`, `rematerializeToPos`, `transferUser`, `transferRegionUsers`, `updateLiveIntervals`, rollback listeners).
- Risks: highly stateful tests depend on exact region construction and register indexing order; small analysis changes can cascade through size/user-count expectations. MIR snippets also encode target-specific rematerializability assumptions.
- Study notes: the most instructive cases are `TreeRematRollback`, `MultiplePathsRematOrder`, `SplitSubRegDeadDef`, and the rollback tests; together they show the invariants around origin tracking, dependency ordering, and safe LIS repair.

## `sources/llvm-project/llvm/unittests/CodeGen/ScalableVectorMVTsTest.cpp`
- Purpose: validates scalable vector `MVT`/`EVT` classification, construction helpers, IR translation, and size arithmetic.
- Important symbols/config: uses `MVT::integer_scalable_vector_valuetypes()`, `fp_scalable_vector_valuetypes()`, `EVT::getVectorVT`, `ElementCount::getScalable/getFixed`, `changeTypeToInteger`, and size queries like `getSizeInBits()` / `getFixedSizeInBits()`.
- Dependencies: `ValueTypes.h`, `MachineValueType.h`, LLVM IR type builders, and `TypeSize`.
- Integration role: protects target-independent value-type semantics for scalable vectors, especially SVE-style types and conversions between IR `VectorType` and backend `MVT`/`EVT`.
- Risks: tests cover API contracts, not legalization behavior; exact membership of helper iterators or convenience methods may change as LLVM adds scalable vector types.
- Study notes: the file cleanly distinguishes scalable-vs-fixed equality semantics: equal known minimum size does not imply equal `TypeSize`.

## `sources/llvm-project/llvm/unittests/CodeGen/SchedBoundary.cpp`
- Purpose: unit-tests `ResourceSegments`, the interval container used by machine scheduling resource tracking.
- Important symbols/config: covers insertion/merge rules, debug-mode death checks for overwrites and invalid history cutoff, `intersects`, and placement search APIs `getFirstAvailableAtFromTop` / `getFirstAvailableAtFromBottom`.
- Dependencies: `llvm/CodeGen/MachineScheduler.h` for `ResourceSegments`; gtest death tests are gated on `#ifndef NDEBUG`.
- Integration role: protects the segment algebra underlying scheduler hazard/resource reservation, especially adjacent-interval merging and search behavior in top-down vs bottom-up scheduling.
- Risks: comments encode half-open/closed interval intuition that must stay aligned with implementation; subtle off-by-one policy changes will invalidate many expectations.
- Study notes: the top/bottom search tests double as executable documentation for scheduler cycle conventions and the meaning of shifted multi-cycle placements.

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGAddressAnalysisTest.cpp`
- Purpose: tests `BaseIndexOffset::computeAliasing()` on SelectionDAG memory ops.
- Important symbols/config: constructs stack temporaries and stores via `SelectionDAG`, then compares alias results across same frame object, disjoint offsets, unknown scalable sizes, globals vs frame objects, aliased globals, and mixed fixed/scalable accesses.
- Dependencies: `SelectionDAGAddressAnalysis.h`, `SelectionDAGTestBase`, `MemoryLocation`, DAG store nodes, `MachinePointerInfo`, and scalable vector `EVT`s.
- Integration role: validates conservative vs precise alias answers used during DAG-level memory reasoning.
- Risks: many cases hinge on `LocationSize` precision and scalable `TypeSize` conservatism; alias-validity semantics may shift if analysis grows stronger.
- Study notes: a returned `IsValid=false` here means “analysis cannot decide safely,” not “must alias.”

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGNodeConstructionTest.cpp`
- Purpose: verifies canonical poison/undef folding and some constant folding in `SelectionDAG::getNode`.
- Important symbols/config: each test builds a small DAG and checks result collapsing for opcodes like `ADD`, `AND`, `MUL`, `OR`, saturating ops, div/rem, min/max, `XOR`, and `CTLS`.
- Dependencies: `SelectionDAGTestBase`; uses `getPOISON`, `getUNDEF`, `getConstant`, `getAllOnesConstant`, `getCopyFromReg`, and `ConstantSDNode` introspection.
- Integration role: guards DAG-builder semantics before legalization/combines, especially poison dominance and opcode-specific undef identities.
- Risks: these are semantic-policy tests; if LLVM intentionally changes poison/undef treatment, many cases will flip together.
- Study notes: `SDIV`/`UDIV`/`REM` cases are the clearest examples where undef is not symmetric and may become poison on the divisor side.

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGPatternMatchTest.cpp`
- Purpose: comprehensive matcher-suite coverage for `llvm/CodeGen/SDPatternMatch.h`.
- Important symbols/config: tests VT matchers, shuffle masks, setcc/select/selectcc forms, binary/unary/ternary op matchers, intrinsic matchers, VP-aware matching via custom `VPMatchContext`, legality-aware matchers, reassociation matchers, sign/zero/all-ones predicates, optional extend/trunc matchers, and pattern combinators (`m_AnyOf`, `m_AllOf`, `m_NoneOf`).
- Dependencies: `SelectionDAGTestBase`, `SDPatternMatch`, and some intrinsic IDs from WebAssembly/X86 headers.
- Integration role: this file is the behavioral contract for DAG pattern combinators used in combines/isel code. It checks both syntactic matching and semantic helpers that consult DAG knowledge.
- Risks: breadth is high but still matcher-local; many tests depend on exact canonical DAG node forms. Any change in DAG construction or matcher interpretation can cause large fallout.
- Study notes: the tests using `sd_match(..., DAG.get(), ...)` are important because several semantic predicates (`m_Negative`, `m_NonZero`, legality, sign reasoning) require a match context, not just the node.

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGTestBase.h`
- Purpose: shared fixture for SelectionDAG unit tests.
- Important symbols/config: `SetUpTestCase()` initializes targets/MCs; `SetUp()` creates a tiny AArch64 module with global `@g` and alias `@g_alias`, builds an AArch64 `TargetMachine` with `+sve`, parses IR, creates `MachineFunction`, then initializes a `SelectionDAG` with `OptimizationRemarkEmitter`.
- Dependencies: LLVM parser, `MachineModuleInfo`, `TargetLowering`, target registry, and gtest `Test`.
- Integration role: centralizes reproducible DAG-test setup, especially access to a valid `TargetMachine`, data layout, global/alias symbols, and helper accessors for legalization actions.
- Risks: fixture is target-dependent despite not testing AArch64 specifically; missing AArch64 support causes graceful skips. `MachineModuleInfo` is stack-local during setup but only used to initialize owned objects.
- Study notes: this header explains why many DAG tests can rely on scalable vector support and alias/global fixtures without repeating boilerplate.

## `sources/llvm-project/llvm/unittests/CodeGen/TargetOptionsTest.cpp`
- Purpose: verifies that `TargetOptions.EnableIPRA` is preserved when constructing an X86 `TargetMachine` and `TargetPassConfig`.
- Important symbols/config: `initLLVM()` initializes targets, MCs, asm backends, and core/codegen passes; `createTargetMachine(bool EnableIPRA)` hardcodes `x86_64--`; `targetOptionsTest()` instantiates a legacy pass manager and pass config.
- Dependencies: `TargetOptions`, `TargetPassConfig`, legacy pass manager, pass registry initialization, and X86 target availability.
- Integration role: regression guard for target-option plumbing into codegen configuration.
- Risks: very narrow coverage; it proves option retention, not that IPRA is actually used or disabled in later passes.
- Study notes: notable because it provides its own `main()`, unlike most gtest files in this directory.

## `sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.cpp`
- Purpose: helper implementation for tests that need a real `AsmPrinter` wired to a mocked `MCStreamer`.
- Important symbols/config: `TestAsmPrinter::create()` looks up the target and delegates to `init()`; `init()` creates `TargetMachine`, `MCContext`, initializes object-file lowering, installs `StrictMock<MockMCStreamer>`, creates the target `AsmPrinter`, and sets DWARF version/format.
- Dependencies: `AsmPrinter`, MC context/streamer infrastructure, target registry, object-file lowering, and the mock class declared in `TestAsmPrinter.h`.
- Integration role: reusable test harness for CodeGen/DWARF emission tests that need to inspect streamer calls without running a full assembler pipeline.
- Risks: ownership is subtle: `MS` is raw but transferred into `AsmPrinter` ownership via `unique_ptr<MockMCStreamer>`; tests must not outlive the printer or assume direct `MCStreamer` lifetime control.
- Study notes: the helper intentionally mirrors DWARF generator setup and exposes `setDwarfUsesRelocationsAcrossSections()` for emission-mode toggles.

## `sources/llvm-project/llvm/unittests/CodeGen/TestAsmPrinter.h`
- Purpose: declares the reusable mocked streamer and `TestAsmPrinter` harness.
- Important symbols/config: `MockMCStreamer` overrides pure-virtual `MCStreamer` methods (`emitSymbolAttribute`, `emitCommonSymbol`, `emitZerofill`) and adds gmock hooks for label/value/relocation emissions; `TestAsmPrinter` exposes `create`, `getAP`, `releaseAP`, `getCtx`, `getMS`.
- Dependencies: DWARF enum definitions, `MCStreamer`, gmock, and forward declarations for `AsmPrinter`, `MCContext`, `Target`, `TargetMachine`.
- Integration role: provides the ABI surface other tests consume to observe asm emission behavior without subclassing backend printers directly.
- Risks: mocked surface is partial by design; tests depending on unmocked `MCStreamer` APIs would need extension here.
- Study notes: `create()` returns an `Expected<std::unique_ptr<TestAsmPrinter>>` and uses “empty success means unsupported target” as a skip-friendly convention.

## `sources/llvm-project/llvm/unittests/CodeGen/TypeTraitsTest.cpp`
- Purpose: compile-time trait checks for several CodeGen data structures and standard comparator specializations.
- Important symbols/config: `static_assert(std::is_trivially_copyable_v<...>)` for `PressureChange`, `SDep`, `SDValue`, `SlotIndex`, `IdentifyingPassPtr`; `CheckStdCmpRequirements()` validates `std::less<rdf::RegisterRef>` and `std::equal_to<rdf::RegisterRef>` remain standard-library-like.
- Dependencies: multiple CodeGen headers plus `<type_traits>`, `<functional>`, and `<utility>`.
- Integration role: catches ABI/performance regressions and illegal comparator specializations at compile time rather than runtime.
- Risks: these asserts are intentionally rigid; innocuous-looking field additions that break trivial copyability will fail the build.
- Study notes: the comparator checks explicitly reference LLVM PR105169 and are about standards conformance, not just behavior.

## `sources/llvm-project/llvm/unittests/CodeGen/X86MCInstLowerTest.cpp`
- Purpose: regression test that GOT `MCSymbol` lookup for an external symbol during X86 asm lowering uses the `AsmPrinter` output context, not the `MachineFunction` context.
- Important symbols/config: fixture initializes X86 target machinery, parses a small PIC/large-code-model module, creates separate `MCContext`s for codegen and printer, and builds a manual legacy codegen pipeline in `addPassesToEmitFile()`.
- Dependencies: `TestAsmPrinter`-adjacent concepts but uses a real `MCStreamer`, `MachineModuleInfoWrapperPass`, legacy pass manager, `TargetPassConfig`, and X86 target setup.
- Integration role: guards context separation assumptions in MC lowering, specifically for `MO_ExternalSymbol`/GOT symbol materialization.
- Risks: tightly coupled to X86 PIC large-model codegen and legacy pass-pipeline sequencing; if GOT emission strategy changes, the observable symbol/context behavior may change too.
- Study notes: the key assertion is not about emitted text, but pointer identity across two different `MCContext` instances.

## `sources/llvm-project/llvm/unittests/DWARFLinkerParallel/CMakeLists.txt`
- Purpose: build definition for `DWARFLinkerParallelTests`.
- Important symbols/config: links LLVM components `DebugInfoDWARF`, `DWARFLinker`, `DWARFLinkerParallel`, `Support`; test sources are `DWARFLinkerTest.cpp` and `StringPoolTest.cpp`; links `LLVMTestingSupport`; depends on `intrinsics_gen`.
- Dependencies: LLVM unittest CMake helpers and generated intrinsics.
- Integration role: declares the test target and required link surface for the DWARF linker parallel test subset.
- Risks: component list is explicit; library refactors can break linkage here even if test code is unchanged.
- Study notes: there is no custom runner logic; this is a standard `add_llvm_unittest` target.

## `sources/llvm-project/llvm/unittests/DWARFLinkerParallel/DWARFLinkerTest.cpp`
- Purpose: tests small utility behavior in DWARF linker parallel support, mainly path heuristics and statement-sequence recovery.
- Important symbols/config: path tests cover `guessDeveloperDir()` and `isInToolchainDir()`; helper builders `addRows()` and `addParsedSequence()` create minimal `DWARFDebugLine::LineTable` fixtures; multiple tests cover `buildStmtSeqOffsetToFirstRowIndex()`.
- Dependencies: `DenseMap`, `llvm/DWARFLinker/Utils.h`, `DWARFDebugLine`, and gtest.
- Integration role: protects logic that maps stmt-seq offsets back to first row indices, including parser-truth cases, fallback reconstruction from `end_sequence`, stale-row realignment, and empty-row behavior.
- Risks: comments describe specific walk/realignment logic, so implementation changes in fallback policy will require test rewrites; `DEVELOPER_DIR` is hardcoded to an Xcode path shape.
- Study notes: the row/sequence helpers intentionally populate only fields the utility reads, which makes this a focused spec for the recovery algorithm.

## `sources/llvm-project/llvm/unittests/DWARFLinkerParallel/StringPoolTest.cpp`
- Purpose: validates `dwarf_linker::StringPool` correctness under single-threaded and parallel insertion.
- Important symbols/config: uses `parallel::TaskGroup` because `StringPool` relies on `PerThreadBumpPtrAllocator` tied to `ThreadPoolExecutor` threads; `parallelFor` stresses 1000 distinct insertions and duplicate lookups.
- Dependencies: `llvm/DWARFLinker/StringPool.h`, `llvm/Support/Parallel.h`, and gtest.
- Integration role: protects deduplication and thread-safe allocation semantics in the parallel DWARF linker string pool.
- Risks: the first test spawns work but does not explicitly `wait()` in visible code, so correctness depends on `TaskGroup` destructor semantics; parallel timing bugs may be hard to diagnose if executor behavior changes.
- Study notes: the central contract is pointer stability for repeated insertion of the same key and unique allocation for different keys across worker threads.
