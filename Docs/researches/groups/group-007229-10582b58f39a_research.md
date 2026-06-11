## `sources/llvm-project/llvm/unittests/Analysis/ScalarEvolutionTest.cpp`
- Purpose: broad regression and behavior test suite for `llvm::ScalarEvolution`, especially expression canonicalization, loop trip reasoning, cache invalidation, wrap-flag handling, normalization, implication proofs, and matcher utilities.
- Important symbols:
  - `ScalarEvolutionsTest` fixture owns `LLVMContext`, `Module`, `TargetLibraryInfo`, plus per-function `AssumptionCache`, `DominatorTree`, `LoopInfo`; `buildSE()` constructs `ScalarEvolution` in the same dependency order used by analysis consumers.
  - Helpers `runWithSE`, `computeConstantDifference`, `isImpliedCond`, `getInstructionByName`, `getArgByName`, `GetInstByName` reduce repeated IR lookup and SCEV invocation.
  - Individual tests target specific APIs: `getSCEV`, `getAddExpr`, `getMulExpr`, `normalizeForPostIncUse`, `denormalizeForPostIncUse`, `getZeroExtendExpr`, `forgetLoop`, `forgetValue`, `createAddRecFromPHIWithCasts`, `getUnsignedRange`, `getBackedgeTakenCount`, `applyLoopGuards`, `SimplifyICmpOperands`, and `SCEVPatternMatch::m_scev_URem`.
- Dependencies/configuration: mixes hand-built IR with `parseAssemblyString`; relies on verified modules, loop formation via `LoopInfo`, and target/data-layout-sensitive cases for pointer arithmetic and non-integral pointers.
- Integration role: this file is effectively a contract suite for many ScalarEvolution subsystems. It checks both correctness and non-functional properties like “does not blow up”, cache consistency under RAUW/forget, and strict-weak-ordering assumptions used by internal expression sorting/canonicalization.
- Risks:
  - Several tests intentionally guard against compile-time explosions rather than exact semantics (`CompareValueComplexity`, `SCEVZeroExtendExpr`, large PHI/addrec cases), so failures may indicate performance regressions or cache recursion bugs.
  - Some tests encode subtle invalidation ordering assumptions (`SCEVExitLimitForgetLoop`, `SCEVExitLimitForgetValue`); refactors around cache dependency tracking can easily break them.
  - Pointer and wrap-flag simplification cases are target-layout sensitive; changing SCEV canonical ordering or nowrap propagation will ripple through many expectations.
- Study notes: good entry points are `SCEVUnknownRAUW`, `SCEVNormalization`, `SCEVComputeConstantDifference`, and `SimplifyICmpOperands`, because they expose how SCEV treats identity/canonical form, loop-scoped normalization, affine difference reasoning, and predicate simplification.

## `sources/llvm-project/llvm/unittests/Analysis/SparsePropagation.cpp`
- Purpose: unit tests for the generic `SparseSolver` framework via a deliberately small interprocedural constant-propagation-style lattice.
- Important symbols:
  - `IPOGrouping` splits one `Value*` into register/return/memory namespaces so interprocedural state can distinguish SSA values, function returns, and stored globals.
  - `TestLatticeKey = PointerIntPair<Value *, 2, IPOGrouping>` plus `LatticeKeyInfo<TestLatticeKey>` provide the solver’s key/value bridge.
  - `TestLatticeVal` models four states: `UndefinedVal`, `ConstantVal`, `OverdefinedVal`, `UntrackedVal`.
  - `TestLatticeFunc : AbstractLatticeFunction<...>` defines solver semantics: `ComputeLatticeVal`, `MergeValues`, and instruction transfer handlers (`visitCallBase`, `visitReturn`, `visitStore`, fallback `visitInst`).
  - `SparsePropagationTest` fixture embeds `Module`, `IRBuilder`, lattice, and solver.
- Dependencies/configuration: depends on `llvm/Analysis/SparsePropagation.h`, `IRBuilder`, `Module`, and gtest; no parser use, all IR is programmatically built.
- Integration role: demonstrates how downstream analyses are expected to specialize the generic sparse propagation engine, including custom lattice-key namespaces and multi-value updates from one instruction.
- Risks:
  - The toy lattice tracks only direct global-variable stores and direct calls; indirect calls and non-global memory immediately collapse to overdefined or ignored states.
  - `UntrackedVal` has solver-specific semantics where users are not notified; misuse in a real lattice can silently suppress propagation.
  - `visitInst` overdefines everything else, so the tests validate framework mechanics more than realistic propagation precision.
- Study notes: `ComputeInstructionState` and `visitCallBase` are the most useful examples for understanding solver extensibility, especially interprocedural merging and marking newly discovered blocks executable.

## `sources/llvm-project/llvm/unittests/Analysis/TBAATest.cpp`
- Purpose: focused verifier/metadata tests for TBAA handling, especially rejection of old-style TBAA and safe behavior when merging incompatible struct-path tags.
- Important symbols:
  - `TBAATest` fixture owns `LLVMContext`, `Module`, and `MDBuilder`.
  - `getFunctionWithSingleStore()` fabricates a minimal function with one `StoreInst` to attach metadata to.
  - `checkVerifierBehaviorForOldTBAA` constructs classic scalar TBAA nodes (`createTBAARoot`, `createTBAANode`) and asserts `verifyFunction` rejects them with the expected diagnostic prefix.
  - `checkTBAAMerging` uses `createTBAAStructTagNode` and `MDNode::getMostGenericTBAA`; when the merge result is `nullptr`, `setMetadata(MD_tbaa, nullptr)` must still leave IR verifier-clean.
- Dependencies/configuration: uses metadata builders and verifier only; no pass pipeline or optimizer interaction is present here.
- Integration role: protects IR invariants around alias-analysis metadata encoding and the API behavior of “no generic merged TBAA available”.
- Risks:
  - This file is sensitive to verifier wording: the first test checks the start of the error string, so verifier diagnostic edits can break it without semantic regressions.
  - The second test depends on `setMetadata(..., nullptr)` remaining a defined metadata-clearing operation.
- Study notes: useful for understanding the migration line between unsupported legacy TBAA format and accepted struct-path TBAA, plus how null metadata results are expected to behave.

## `sources/llvm-project/llvm/unittests/Analysis/TFUtilsTest.cpp`
- Purpose: behavioral tests for TensorFlow-backed LLVM model evaluation utilities, covering model loading, tensor I/O, shape validation, unsupported extra features, and missing-feature rejection.
- Important symbols:
  - `getModelPath()` resolves a test SavedModel directory `ir2native_x86_64_model` relative to the unit-test binary.
  - `TFModelEvaluator` is tested for offline inference (`isValid`, `getInput`, `evaluate`, `getTensorValue`, `getUntypedTensorValue`).
  - `ModelUnderTrainingRunner` is tested for training/instrumentation-side invocation with extra unsupported features still present in the declared input set.
  - `TensorSpec::createSpec<T>()` defines model input/output schema.
- Dependencies/configuration: depends on `TFUtils`, `ModelUnderTrainingRunner`, `TensorSpec`, test-support helpers for input-file discovery, and an external model artifact shipped with tests.
- Integration role: validates the ML plumbing used by LLVM’s ML-driven optimizations, especially contract matching between declared tensor specs and the SavedModel signature.
- Risks:
  - Tests are tightly coupled to the external model’s signature and behavior: exact tensor names, shape `{1,214}`, output name `StatefulPartitionedCall`, and expected output value `80`.
  - Path resolution depends on test data layout in the source tree; moving the model or renaming signatures breaks tests immediately.
  - `UnsupportedFeature` demonstrates permissive handling of extra declared inputs, which is useful but easy to misread as general feature-schema validation.
- Study notes: `LoadAndExecuteTest` shows the full happy path; `EvalError` and `MissingFeature` define the failure envelope for shape/spec mismatches.

## `sources/llvm-project/llvm/unittests/Analysis/TargetLibraryInfoTest.cpp`
- Purpose: exhaustive prototype-recognition tests for `TargetLibraryInfo`, verifying both rejection of invalid declarations and successful mapping of large numbers of known library routines to `LibFunc` identifiers.
- Important symbols:
  - `TargetLibraryInfoTest` fixture owns `LLVMContext`, `TargetLibraryInfoImpl`, `TargetLibraryInfo`, parsed `Module`, and helpers `parseAssembly()` / `isLibFunc()`.
  - `InvalidProto` iterates across the full `LibFunc` enum with an obviously wrong function type to ensure false negatives, plus a targeted bad `labs` prototype.
  - `SizeReturningNewInvalidProto` stress-tests newer allocation-family recognizers with invalid parameter/return shapes.
  - `ValidProto` is the main compatibility matrix: hundreds of declarations across libc/libm/C++ allocation/operator new/delete families, checked after forcing each `LibFunc` available.
  - `TLITestAarch64` covers opcode/type-to-libfunc lowering, here `Instruction::FRem` to `fmod`/`fmodf` on AArch64.
- Dependencies/configuration: heavily depends on textual IR parsing, correct data layout (`p:64:64:64` for `size_t`-sensitive declarations), target triple defaults, and `TargetLibraryInfo`’s per-target naming rules.
- Integration role: acts as a large ABI/prototype conformance suite for optimizer logic that reasons about known libc/libm functions and C++ allocation entry points.
- Risks:
  - The `ValidProto` list is effectively a hard-coded compatibility inventory; any change to libfunc naming, supported signatures, opaque pointer expectations, or target-specific aliases can cause wide test fallout.
  - Because availability is forcibly enabled, failures isolate recognizer logic rather than target defaults; that is useful diagnostically but means target-availability regressions are not covered here.
  - ABI-sensitive functions like size-returning new/new[] and MSVC-mangled operators are easy to break during signature-table updates.
- Study notes: the most informative pieces are `isLibFunc()` and the contrast between `InvalidProto`/`ValidProto`; they show that TLI matching is prototype-driven, not just name-driven.

## `sources/llvm-project/llvm/unittests/Analysis/TensorSpecTest.cpp`
- Purpose: small coverage for `TensorSpec` JSON parsing, type validation, size/count helpers, and debug string formatting of tensor payloads.
- Important symbols:
  - `getTensorSpecFromJSON` parses schema objects with fields `name`, `port`, `type`, and `shape`.
  - `TensorSpec::createSpec<T>()` is the canonical constructor used for equality expectations.
  - `isElementType<T>`, `getElementCount`, `getElementByteSize`, and `tensorValueToString` are directly validated.
- Dependencies/configuration: uses LLVM JSON parsing helpers and gtest; all cases are pure in-memory data, no model loading.
- Integration role: provides schema-level guarantees for the tensor metadata used by higher-level ML utilities like `TFModelEvaluator` and `ModelUnderTrainingRunner`.
- Risks:
  - JSON parsing coverage is narrow: it proves one valid schema and one invalid type string, but not malformed shapes, missing fields, or non-integer ports.
  - `tensorValueToString` is checked only for a simple flat `int32_t` tensor, so formatting edge cases across dtypes/shapes are not exercised here.
- Study notes: this is the quickest file to read before `TFUtilsTest.cpp`; it defines the tensor-spec contract those higher-level tests rely on.

## `sources/llvm-project/llvm/unittests/Analysis/UnrollAnalyzerTest.cpp`
- Purpose: tests `LoopUnrollAnalyzer`/`UnrolledInstAnalyzer` simplification behavior across simulated loop iterations without actually transforming the IR.
- Important symbols:
  - `SimplifiedValuesVectorTy` stores per-iteration maps of original `Value*` to simplified `Value*`.
  - `runUnrollAnalyzer()` builds `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, `ScalarEvolution`, computes a small constant trip count, and runs `UnrolledInstAnalyzer` for each iteration over all loop blocks.
  - `makeLLVMModule()` parses textual IR into a module for each scenario.
  - Tests cover PHI propagation, outer-vs-inner loop IV knowledge, compare simplification on truncated IVs and pointers, and cast folding after constant loads.
- Dependencies/configuration: depends on `ScalarEvolution` and loop analysis being able to derive a small constant trip count; textual modules all include explicit data layouts.
- Integration role: checks the analysis used by loop-unrolling heuristics/cost modeling to estimate per-iteration simplifications and dead branches before an actual unroll is performed.
- Risks:
  - `runUnrollAnalyzer()` assumes a specific CFG layout: first block is entry, second is loop header, header has an exiting block with a small constant trip count. Tests are therefore structurally brittle.
  - Pointer comparison expectations distinguish unsigned from signed ordering; target/data-layout or pointer-semantics changes can affect simplification validity.
  - Results are stored by raw `Value*`, so instruction ordering in the handcrafted IR matters for test lookup.
- Study notes: `BasicSimplifications` is the best high-level example; `OuterLoopSimplification` clarifies that the analyzer reasons only about the loop iteration it is parameterized with, not nested-loop state.

## `sources/llvm-project/llvm/unittests/Analysis/ValueLatticeTest.cpp`
- Purpose: unit tests for `ValueLatticeElement`, covering constructors/getters, constant-range widening, lattice merges, and compare-folding for integer and floating-point states.
- Important symbols:
  - `ValueLatticeTest` fixture provides `LLVMContext` and `DataLayout`.
  - `ValueLatticeElement::get`, `getRange`, `getOverdefined`, `getNot` are checked in `ValueLatticeGetters`.
  - `markConstantRange` tests monotonic widening behavior.
  - `mergeIn` exercises transitions among constant, constant-range, undefined, and overdefined states.
  - `getCompare` is tested for integer ranges, exact FP constants, and undef inputs.
- Dependencies/configuration: uses `ConstantRange`, constant IR nodes, and `DataLayout`; no CFG or pass infrastructure.
- Integration role: validates a foundational abstract domain used by sparse conditional constant propagation and related analyses that need more precision than a plain constant/overdefined lattice.
- Risks:
  - The file highlights current precision limits: overlapping/subset ranges and undef comparisons often return `nullptr` rather than a tighter result.
  - Floating-point merging quickly loses precision after differing constants, reflecting conservative behavior that downstream analyses must tolerate.
  - Comment/header is stale (`ScalarEvolution unit tests`), which is non-functional but a signal that surrounding maintenance may lag.
- Study notes: `MergeIn` and `getCompareIntegers` show the essential semantics of the lattice: constants degrade to ranges when conflicting evidence arrives, and comparisons fold only when the abstract states make the outcome provable.
