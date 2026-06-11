## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsXCore.td`
- Purpose: TableGen declaration set for XCore target intrinsics under the `llvm.xcore.` prefix. This is source-of-truth input for generated intrinsic IDs, signatures, and some Clang builtin mappings.
- Important symbols/configuration:
  - `let TargetPrefix = "xcore"` scopes every intrinsic name.
  - Misc intrinsics include `int_xcore_bitrev`, CRC ops, sign/zero extension helpers, processor-state accessors like `getps`/`setps`, and status register ops.
  - Resource/thread/event families model XCore hardware resources with many `llvm_anyptr_ty` operands and `NoCapture<ArgIndex<...>>` attributes.
  - Only a few are explicitly marked memory-free/read-only, e.g. `IntrNoMem` and `int_xcore_waitevent` uses `IntrReadMem`; absence of flags is semantically important for optimizer behavior.
  - `ClangBuiltin<"...">` ties selected intrinsics to frontend builtins such as `__builtin_bitrev` and `__builtin_getid`.
- Dependencies: Relies on LLVM TableGen intrinsic schema (`Intrinsic<...>`, LLVM type aliases, attributes like `IntrNoMem`, `NoCapture`), and downstream codegen/frontend consumers generated from `.td`.
- Integration role: Bridges Clang/XCore builtins and LLVM IR intrinsic calls, and gives XCore backend/codegen a stable ABI-like intrinsic surface.
- Risks:
  - Missing or overly weak/strong memory-effect annotations can miscompile optimizations.
  - `llvm_anyptr_ty` keeps signatures generic but weakens type precision.
  - Backend/frontend must stay synchronized with these names and operand shapes.
- Study notes: Group by hardware domain: misc ops, resource/channel ops, events, threads. Check generated intrinsic enums/declarations and XCore lowering to see which map 1:1 to instructions.

## `sources/llvm-project/llvm/include/llvm/IR/LLVMContext.h`
- Purpose: Declares `LLVMContext`, LLVM IR’s per-context global state owner: type/constant uniquing, metadata IDs, diagnostic plumbing, remark streamers, sync scopes, GC naming, and various compilation-wide knobs.
- Important symbols/configuration:
  - `LLVMContextImpl *const pImpl` hides implementation/state.
  - Fixed metadata kind enum is populated from `FixedMetadataKinds.def`; operand bundle IDs are hard-coded (`OB_deopt`, `OB_funclet`, etc.) and must match constructor setup.
  - Sync scope IDs reserve stable values for `SingleThread = 0` and `System = 1`.
  - Diagnostics API spans raw callbacks, owning `DiagnosticHandler`, hotness/misexpect controls, and `diagnose`/`emitError`.
  - Remark infrastructure is split into generic `remarks::RemarkStreamer` and IR/MIR-focused `LLVMRemarkStreamer`.
  - Yield callback API explicitly allows LLVM to hand control back to clients during long-running compilation.
  - Stores compile-time defaults like target CPU/features and debug atom group numbering.
- Dependencies: C API types (`llvm-c/Types.h`), diagnostics, remark classes, `Function`, `Module`, `Instruction`, `OptPassGate`, `StringRef`, `Twine`.
- Integration role: Core rendezvous point for almost every IR object; `Module` and metadata registration APIs delegate through it. Also anchors C bindings and pass/diagnostic policy.
- Risks:
  - Header explicitly states no locking guarantees; one-context-per-thread is the intended model.
  - Several enums/IDs are ABI-sensitive and must stay synchronized with implementation.
  - Yield callback semantics are restrictive: most context APIs are invalid during yield.
- Study notes: Read this alongside `LLVMContextImpl` and `LLVMContext.cpp` to see actual storage for metadata IDs, bundle tags, remarks, and diagnostics.

## `sources/llvm-project/llvm/include/llvm/IR/LLVMRemarkStreamer.h`
- Purpose: Declares the adapter that converts LLVM optimization diagnostics into serializable remark records and manages remark output lifetimes.
- Important symbols/configuration:
  - `LLVMRemarkStreamer` wraps `remarks::RemarkStreamer` and exposes `emit(const DiagnosticInfoOptimizationBase &)`.
  - `toRemark(...)` is the key conversion boundary from IR diagnostic objects to `remarks::Remark`.
  - `LLVMRemarkSetupErrorInfo<...>` plus the three concrete error types normalize setup failures for file, pass-pattern, and format problems.
  - `LLVMRemarkFileHandle` is RAII around `ToolOutputFile`; its nested `Finalizer` guarantees finalization/deregistration before file teardown.
  - Setup APIs exist for file-backed and raw-stream-backed emission, both with pass filters, format, hotness, and optional threshold.
- Dependencies: `llvm/Remarks/Remark.h`, `Error`/`Expected`, `ToolOutputFile`, `LLVMContext`, optimization diagnostic base class.
- Integration role: Connects pass diagnostics and `LLVMContext` remark streamers to emitted `.yaml`/bitstream-style remark outputs without exposing callers to lifecycle hazards.
- Risks:
  - Correct destruction order matters; closing the output before `finalizeLLVMOptimizationRemarks()` is explicitly unsafe.
  - `toRemark` result lifetime is tied to diagnostic object lifetime, so consumers must emit immediately.
- Study notes: Follow from `LLVMContext::{set,get}LLVMRemarkStreamer` and implementation of setup/finalize helpers to understand registration and file format selection.

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassManager.h`
- Purpose: Small public facade for the legacy pass manager API used by tools and C bindings.
- Important symbols/configuration:
  - `legacy::PassManagerBase` exposes only virtual `add(Pass *)`; ownership transfers to the manager and callers must heap-allocate passes.
  - `legacy::PassManager` is module-oriented with `run(Module &)`.
  - `legacy::FunctionPassManager` is function-oriented with `run(Function &)`, plus explicit `doInitialization()`/`doFinalization()`.
  - Opaque implementation pointers (`PassManagerImpl *PM`, `FunctionPassManagerImpl *FPM`) hide the real scheduling machinery.
  - `debugPassSpecified()` lets code detect `-debug-pass` usage even when using the new PM.
- Dependencies: `Pass`, `Function`, `Module`, C binding wrapping macros.
- Integration role: Stable API surface above the much larger internal legacy PM infrastructure in `LegacyPassManagers.h`.
- Risks:
  - Ownership contract is easy to violate outside LLVM style (“must be allocated with `new`”).
  - This is explicitly legacy infrastructure; coexistence with the new PM can create mixed-mode behavior.
- Study notes: Treat this header as the external shim and read `LegacyPassManagers.h` for real scheduling/analysis invalidation details.

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassManagers.h`
- Purpose: Internal declaration hub for the legacy pass manager infrastructure: scheduling, analysis availability, invalidation, nesting, and debug reporting.
- Important symbols/configuration:
  - File-level overview documents the hierarchy: `PMTopLevelManager`, `PMDataManager`, `PassManagerImpl`, `FunctionPassManagerImpl`, `MPPassManager`, `FPPassManager`, etc.
  - `PassManagerPrettyStackEntry` emits pass/value/module context in crash stack traces.
  - `PMStack` tracks active pass managers during recursive assignment/scheduling.
  - `PMTopLevelManager` owns manager collections, immutable passes, “last user” maps for analysis lifetime, memoized `AnalysisUsage`, and pass registry lookup caching.
  - `PMDataManager` tracks `AvailableAnalysis`, inherited analysis from active stacks, pass vectors, removal of dead/unpreserved analysis, and size-remark emission.
  - `FPPassManager` batches function passes/basic-block managers and runs them function-by-function while presenting as a `ModulePass`.
- Dependencies: ADT containers, `llvm/Pass.h`, `PrettyStackTrace`, `Module`, `Function`, `Value`, pass registry types.
- Integration role: Implements the old PM’s core semantics: ensure required analyses exist, reuse/purge them correctly, and preserve pass execution ordering across nesting levels.
- Risks:
  - Complex coupled state: `LastUser` and `InversedLastUser` must remain synchronized.
  - Memoization and uniqueing are partly performance hacks; comments note pass registry queries are “slow or racy.”
  - Multiple inheritance and manager nesting raise maintenance cost and make invalidation bugs subtle.
- Study notes: Focus first on `PMTopLevelManager::schedulePass`, `PMDataManager::{recordAvailableAnalysis, removeNotPreservedAnalysis, initializeAnalysisImpl}`, then on concrete managers.

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassNameParser.h`
- Purpose: Command-line parser that auto-populates pass options from the legacy pass registry.
- Important symbols/configuration:
  - `PassNameParser` inherits both `PassRegistrationListener` and `cl::parser<const PassInfo *>`.
  - `initialize()` enumerates already-registered passes after base parser init.
  - `ignorablePass()` filters out passes with no CLI argument, no normal constructor, or subclass-defined exclusions.
  - `passRegistered()` adds literal options and hard-fails on duplicate pass arguments via `llvm_unreachable`.
  - `printOptionInfo()` sorts options by name before printing.
- Dependencies: pass registry (`PassInfo`, `PassRegistrationListener`), LLVM command-line library, raw streams, `array_pod_sort`.
- Integration role: Powers tools like `opt` that expose passes as `-passname` CLI flags in the legacy PM world.
- Risks:
  - Duplicate pass arguments are fatal.
  - Behavior depends on static registration order and global registry contents.
  - This is legacy-only plumbing and expected to phase out eventually.
- Study notes: Subclass hook `ignorablePassImpl` is the extension point for filtered parsers; compare with `FilteredPassNameParser` implementation elsewhere.

## `sources/llvm-project/llvm/include/llvm/IR/MDBuilder.h`
- Purpose: Convenience builder for constructing common metadata nodes with stable schemas.
- Important symbols/configuration:
  - Holds only `LLVMContext &Context`; all products are context-owned metadata.
  - Branch-weight helpers expose canonical bias constants: `kLikelyBranchWeight = (1U << 20) - 1`, `kUnlikelyBranchWeight = 1`.
  - Covers many metadata families: FP math, profiling, function entry counts/imports, range metadata, callback encoding, RTTI prologue, PC sections, LLVM stats, TBAA/alias scopes, irreducible loop header weights.
  - `createAnonymousAARoot`/`createAnonymousAliasScope*` return distinct non-uniqued AA roots/scopes; named roots/scopes can be uniqued.
  - TBAA support is extensive: scalar/struct/type nodes, access tags, mutable tag conversion.
- Dependencies: `DenseSet`, `SmallVector`, `StringRef`, `GlobalValue::GUID`, `APInt`, `Constant`, `Function`, metadata node classes.
- Integration role: Centralizes metadata schema construction so frontends/passes do not manually assemble ad hoc tuples.
- Risks:
  - Metadata encodings here are semantic contracts with optimizers/codegen; malformed combinations can silently degrade or corrupt analyses.
  - Anonymous vs named AA/TBAA nodes have different identity/uniquing behavior.
- Study notes: Pair this with `Metadata.h` and users of `MDBuilder` in frontends/passes to understand exact node operand layouts.

## `sources/llvm-project/llvm/include/llvm/IR/Mangler.h`
- Purpose: Declares LLVM’s backend-facing symbol name mangling utilities.
- Important symbols/configuration:
  - `Mangler` stores `AnonGlobalIDs` so anonymous globals receive stable repeated names within a mangling session.
  - Overloads of `getNameWithPrefix` support `GlobalValue*` and raw `Twine` names, writing to `raw_ostream` or `SmallVectorImpl<char>`.
  - COFF-specific helpers emit linker flags for globals / `used` globals.
  - ARM64EC helpers provide mangling/demangling checks and conversions.
  - `HybridPatchableTargetSuffix` is a temporary workaround constant for an upstream linker issue; comment documents the bug context.
- Dependencies: `DataLayout`, `GlobalValue`, `Triple`, `Twine`, output containers/streams.
- Integration role: Sits between IR symbol naming and target/object-file conventions, especially for private labels, COFF metadata, and ARM64EC naming rules.
- Risks:
  - Name stability for anonymous globals depends on reuse of the same `Mangler` instance.
  - ARM64EC detection helper assumes `Name[0]` is valid; callers should not pass empty strings unless higher-level code guarantees non-empty.
- Study notes: Inspect implementation for target-specific prefix rules and anonymous-global numbering policy.

## `sources/llvm-project/llvm/include/llvm/IR/MatrixBuilder.h`
- Purpose: Helper for constructing matrix-related LLVM IR and matrix intrinsic calls through `IRBuilderBase`.
- Important symbols/configuration:
  - Stores `IRBuilderBase &B`; `getModule()` derives the current module from insertion point.
  - High-level builders emit intrinsics for column-major load/store, transpose, multiply, and row/column-major transforms.
  - Scalar/matrix arithmetic helpers (`CreateAdd`, `CreateSub`, `CreateScalarMultiply`, `CreateScalarDiv`) auto-splat scalar operands to fixed-width vectors when needed.
  - `CreateMatrixInsert` and `CreateIndex*` encode matrix element addressing using either column-major or row-major layout.
  - `CreateIndexAssumption` emits `llvm.assume` if an index bound is not a compile-time truth.
- Dependencies: IR builder/instruction/type/value classes, intrinsics, alignment support.
- Integration role: Shared lowering utility for frontends/backends/passes that want matrix semantics expressed via LLVM matrix intrinsics or vectorized indexing.
- Risks:
  - Many helpers assert fixed-width vectors and reject scalable vectors.
  - `getModule()` assumes a valid insertion block/function/module chain.
  - Comments note transpose-based row/column-major transforms are backend-assumption-sensitive and not universally correct for every lowering path.
- Study notes: Compare the index formulas with the load/store intrinsics’ expected memory layout; this file mostly encodes layout conventions plus light type adaptation.

## `sources/llvm-project/llvm/include/llvm/IR/MemoryModelRelaxationAnnotations.h`
- Purpose: API for parsing, building, combining, and checking compatibility of `!mmra` metadata tags on instructions.
- Important symbols/configuration:
  - `MMRAMetadata` models annotations as `DenseSet<std::pair<StringRef, StringRef>>` of `(prefix, suffix)` tags.
  - Constructors load from an `Instruction` or raw `MDNode`.
  - Static builders: `combine`, `getTagMD`, `getMD`, `isTagMD`.
  - Query API: `hasTag`, `hasTagWithPrefix`, iteration, emptiness/size, `print`/`dump`.
  - Compatibility API: `isCompatibleWith` and convenience `checkCompatibility(const Instruction&, const Instruction&)`.
  - `canInstructionHaveMMRAs` gates which instructions are eligible.
- Dependencies: metadata classes, `Instruction`, `LLVMContext`, `raw_ostream`, ADT string/set utilities.
- Integration role: Gives optimizers a structured, metadata-only contract for memory model relaxation constraints without hardcoding tag semantics in every pass.
- Risks:
  - The API deliberately treats tags opaquely; semantic correctness depends on external docs and producer/consumer agreement.
  - Since tags are stored as string pairs, spelling/schema mismatches are easy to create and hard to validate beyond well-formedness.
- Study notes: The key mental model is “set of opaque capability/constraint tags,” not rich typed semantics.

## `sources/llvm-project/llvm/include/llvm/IR/Metadata.def`
- Purpose: X-macro registry of the metadata class hierarchy used to generate enums, forward declarations, `isa` support, typed aliases, and other boilerplate.
- Important symbols/configuration:
  - Requires one of the `HANDLE_METADATA*` macros to be defined by includers, otherwise errors out.
  - Provides layered defaults for generic metadata leaves/branches, MDNode leaves/branches, and specialized MDNode categories.
  - Enumerates base metadata kinds (`MDString`, `ValueAsMetadata`, `ConstantAsMetadata`, etc.) and the debug-info-heavy specialized subtree (`DILocation`, `DICompileUnit`, `DISubprogram`, etc.).
  - Ends by undefining all helper macros to avoid leakage.
- Dependencies: Pure preprocessor include fragment; consumed by headers like `Metadata.h` and `LLVMContext.h`.
- Integration role: Central taxonomy definition for metadata kind IDs and hierarchy-sensitive metaprogramming across LLVM IR.
- Risks:
  - Ordering and categorization are ABI/RTTI-sensitive because users generate enums and dispatch tables directly from this list.
  - Any addition/removal must be reflected consistently across all includers.
- Study notes: Read as infrastructure, not behavior. The exact class order determines `MetadataKind` enum values in `Metadata.h`.

## `sources/llvm-project/llvm/include/llvm/IR/Metadata.h`
- Purpose: Main declaration header for LLVM metadata types, tracking/RAUW infrastructure, metadata/value bridging, alias-analysis metadata helpers, `MDNode` storage model, and named metadata.
- Important symbols/configuration:
  - `Metadata` is the root with compact packed fields: `SubclassID`, storage kind (`Uniqued`, `Distinct`, `Temporary`), and subclass data bits.
  - `MetadataKind` enum is generated from `Metadata.def`; `PoisonGeneratingIDs` marks metadata kinds with poison semantics.
  - `MetadataAsValue` bridges metadata into the `Value` hierarchy; `ValueAsMetadata` bridges values into metadata, with `ConstantAsMetadata` and `LocalAsMetadata` subclasses.
  - `MetadataTracking` and `ReplaceableMetadataImpl` implement RAUW/delete tracking for replaceable metadata.
  - `DebugValueUser` is a specialized tracker for debug metadata references.
  - `mdconst::*` helpers provide safe extraction of `Constant` subclasses from metadata operands.
  - `MDString`, `MDOperand`, `ContextAndReplaceableUses`, `DistinctMDOperandPlaceholder`, `NamedMDNode`, and `AliasScopeNode` are core utility/container types.
  - `MDNode` is the central tuple/node type with inline/coallocated vs large storage, temporary/distinct/uniqued lifecycle, resolution of forward references/cycles, operand mutation, and metadata merge helpers.
  - `MDTuple` is the generic variadic metadata tuple with hash-based uniquing and resize support for temporary/distinct nodes.
  - `AAMDNodes` packages alias-analysis-related metadata fields and provides shift/extend/merge/concat/adjust helpers.
- Dependencies: Broad IR/ADT surface: `Value`, `Constant`, `LLVMContext`, `ModuleSlotTracker`, `Type`, containers, casting, error handling.
- Integration role: This is the structural backbone for all metadata in LLVM IR, including debug info, alias analysis, profiling, and module-level metadata.
- Risks:
  - Temporary/distinct/uniqued transitions are subtle; misuse can leave unresolved cycles or stale tracking.
  - Many APIs assume strict ownership/lifetime invariants, especially around RAUW, placeholders, and temporary deletion.
  - `MDNode` storage logic is highly optimized and layout-sensitive.
- Study notes: Break study into layers: `Metadata` base, value bridge (`MetadataAsValue`/`ValueAsMetadata`), tracking (`MetadataTracking`/`ReplaceableMetadataImpl`), tuple/node storage (`MDNode`/`MDTuple`), then higher-level wrappers (`AAMDNodes`, `NamedMDNode`).

## `sources/llvm-project/llvm/include/llvm/IR/Module.h`
- Purpose: Declares `Module`, the top-level container for LLVM IR, symbol tables, target/data-layout configuration, named metadata, COMDATs, materialization state, and module flags.
- Important symbols/configuration:
  - Owns intrusive lists for globals, functions, aliases, ifuncs, and named metadata, plus `ValueSymbolTable`, `Comdat` table, target triple, `DataLayout`, and inline asm.
  - Tracks intrinsic-name uniqueness for unnamed-type overloads via `CurrentIntrinsicIds` and `UniquedIntrinsicNames`.
  - Module flags use `NamedMDNode *ModuleFlags` plus `ModFlagBehavior` enum (`Error`, `Warning`, `Require`, `Override`, `Append`, `AppendUnique`, `Max`, `Min`).
  - Rich accessors exist for globals/functions/named metadata/module flags/materialization and many target-policy module flags (PIC/PIE/code model, stack protector, semantic interposition, uwtable, SDK versions, Darwin variant metadata, CFG mode, etc.).
  - Iteration APIs expose both typed lists and convenience concatenated ranges such as `global_values()`.
  - Debug-related helpers include conversion between old/new debug value formats and filtered compile-unit iteration skipping `NoDebug`.
- Dependencies: Broad IR surface: `Function`, globals/aliases/ifuncs, `Metadata`, `ProfileSummary`, `DataLayout`, `Triple`, `GVMaterializer`, RNG, versioning/codegen support, C bindings.
- Integration role: Central unit of IR ownership and compilation configuration; most passes and serialization/materialization logic operate at module scope.
- Risks:
  - Many behaviors are encoded indirectly through module flags metadata; producers/consumers must agree on keys and value schemas.
  - Materializer lifecycle is strict: once attached, it cannot be detached except through full materialization or module destruction.
  - A large amount of target policy is stored here, so stale defaults or inconsistent flags can affect codegen globally.
- Study notes: Separate “container/list ownership” APIs from “semantic configuration via flags/metadata.” For ABI/tooling research, module flags and `DataLayout`/triple accessors are the most relevant parts.

## `sources/llvm-project/llvm/include/llvm/IR/ModuleSlotTracker.h`
- Purpose: Declares a wrapper for `SlotTracker` that manages slot-numbering state for IR/metadata printing.
- Important symbols/configuration:
  - `AbstractSlotTrackerStorage` is an abstraction layer for metadata-slot creation/lookup and next-slot allocation.
  - `ModuleSlotTracker` can wrap a prebuilt `SlotTracker` or lazily create one from a `Module`.
  - Maintains current module/function, optional owned storage, and flags controlling lazy creation and whether all metadata should be initialized.
  - `incorporateFunction` swaps the active function scope; `getLocalSlot` queries local value numbering.
  - Two hook setters allow external processing during module/function slot tracking.
  - `collectMDNodes` gathers metadata nodes in a slot range.
- Dependencies: `Module`, `Function`, `SlotTracker`, `Value`, `MDNode`, `std::function`, `std::unique_ptr`.
- Integration role: Shared infrastructure for stable textual IR printing, especially when multiple printers need consistent metadata/value slot numbering.
- Risks:
  - Header warns that if IR changes underneath the tracker, output may degrade to `<badref>` or incorrect slot numbers.
  - Correctness depends on incorporating the right function before querying local slots.
- Study notes: This is a printing/serialization support class, not a semantic IR component. Track how `AsmWriter` uses it to understand slot assignment timing.
