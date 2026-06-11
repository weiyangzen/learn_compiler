## `sources/llvm-project/llvm/lib/Transforms/IPO/IROutliner.cpp`
- Purpose: implements the module-level IR outliner that finds structurally similar instruction regions, extracts them with `CodeExtractor`, and then deduplicates multiple extracted functions into one aggregate outlined helper.
- Important state lives in `OutlinableGroup`: shared argument/type layout, output block/PHI bookkeeping, canonical-number mappings, cost/benefit totals, and special handling like `SwiftErrorArgument`. `OutlinableRegion` methods such as `splitCandidate()`, `reattachCandidate()`, `getBenefit()`, and value/block correspondence are core to region surgery and later remapping.
- Region discovery pipeline is: `pruneIncompatibleRegions()` -> constant/input/output analysis via `findSameConstants()`, `findAddInputsOutputs()` -> optional cost model in `findCostBenefit()` -> actual extraction in `extractSection()` -> merge extracted functions in `deduplicateExtractedSections()`.
- Output handling is a major subsystem: outputs may be plain values or exit-path PHIs, are encoded by canonical numbers/GVNs, may require extra store blocks, and can force a synthesized switch in `createSwitchStatement()` when regions need different output-store schemes.
- Key dependencies: `IRSimilarityIdentifier` for region candidates and canonical numbering, `CodeExtractor` for function extraction, `TargetTransformInfo` for cost estimation, `OptimizationRemarkEmitter` for remarks, `DIBuilder`/debug metadata utilities for outlined debug info rewriting, and `ValueMapper` for constant remapping.
- Configuration knobs: external debug flags `DisableBranches`, `DisableIndirectCalls`, `DisableIntrinsics`; local opts `enable-linkonceodr-ir-outlining` and `ir-outlining-no-cost`.
- Integration role: `IROutlinerPass::run()` wires new PM analyses (`TargetIRAnalysis`, `IRSimilarityAnalysis`) and returns `none()` only when outlining changed the module.
- Risks/study notes: this file is extremely stateful and mutation-heavy. The fragile parts are candidate splitting/reattachment, PHI handling across outlined boundaries, `OutputMappings` maintenance after extraction, and keeping `IRInstructionDataList` synchronized with rewritten IR. Debug-info rewriting is intentionally lossy for correctness.

## `sources/llvm-project/llvm/lib/Transforms/IPO/InferFunctionAttrs.cpp`
- Purpose: infers attributes for function declarations purely from prototype/name information, mainly for libc/libfunc declarations and cross-pass consistency.
- Core logic is `inferAllPrototypeAttributes()`: iterate `Module::functions()`, skip definitions and `optnone`, then apply `inferNonMandatoryLibFuncAttrs()` unless `NoBuiltin` is present, plus `inferAttributesFromOthers()`.
- Dependencies: `TargetLibraryInfo` drives library-function knowledge; `BuildLibCalls.h` and `Local.h` provide the attribute inference helpers.
- Integration role: new-PM `InferFunctionAttrsPass::run()` pulls `TargetLibraryAnalysis` from the `FunctionAnalysisManagerModuleProxy` and preserves all analyses only when nothing changed.
- Risks/study notes: intentionally narrow scope. It does not inspect bodies, only declarations; changes can affect many downstream IPO decisions because inferred attributes are “fundamental” enough that the pass invalidates everything on success.

## `sources/llvm-project/llvm/lib/Transforms/IPO/Inliner.cpp`
- Purpose: provides the common CGSCC inlining engine mechanics. Profitability is delegated to `InlineAdvisor`; this file manages traversal, worklists, SCC updates, cleanup, and analysis invalidation.
- Important symbols/config: `IntraSCCCostMultiplier`, `InlinerForwardingScanLimit`, advisor-printing flags, and the `cgscc-inline-replay-*` options for remark-driven replay via `ReplayInlineAdvisor`.
- `InlinerPass::run()` builds an SCC-local call worklist, requests `InlineAdvice`, executes `InlineFunction`, appends newly exposed callsites, tries devirtualization on fresh indirect calls, and eagerly drops dead callees with `makeFunctionBodyUnreachable()`.
- The SCC management logic is central: it uses `LazyCallGraph`, `CGSCCUpdateResult`, `updateCGAndAnalysisManagerForCGSCCPass()`, and `UR.InlinedInternalEdges` to avoid infinite inlining through SCC split/merge cycles.
- Dependencies: `InlineAdvisor`/`DefaultInlineAdvisor`, `ReplayInlineAdvisor`, `BlockFrequencyAnalysis`, `AssumptionAnalysis`, `AAManager`, `OptimizationRemarkEmitterAnalysis`, and devirtualization helpers like `tryPromoteCall()`.
- `ModuleInlinerWrapperPass` owns pipeline composition: optional mandatory-only pass first, repeated devirtualization wrapper, then after-CGSCC module passes. It also creates/discards `InlineAdvisorAnalysis`.
- Risks/study notes: mutation and invalidation are the hard parts, not the actual inline decision. Watch the `Calls` vector semantics, dead-function handling for comdats, and the distinction between in-SCC and cross-SCC growth control via cost multipliers.

## `sources/llvm-project/llvm/lib/Transforms/IPO/Instrumentor.cpp`
- Purpose: implements a configurable instrumentation framework that can inject runtime hooks at module/global/function/instruction locations based on `InstrumentationConfig`.
- `InstrumentorImpl` is the execution core. It filters by target/function/global, precomputes enabled instruction-opportunity maps (`InstChoicesPRE/POST`), walks functions in reverse postorder, and runs `InstrumentationOpportunity::instrument()` callbacks with an `InstrumentorIRBuilderTy`.
- Important configuration entry points are CLI options `instrumentor-write-config-file`, `instrumentor-read-config-files`, and `instrumentor-read-config-paths-file`. `InstrumentorPass::run()` can either use caller-supplied config/builder or config-file-driven initialization.
- Major utility mechanisms: `ensureDbgLoc()` repairs missing debug locations for inserted IR; `tryToCast()` converts runtime arguments/results across LLVM types; `IRTCallDescription` synthesizes runtime call signatures, supports direct vs indirect argument passing, and handles replaceable arguments.
- The file also defines many built-in instrumentation opportunities: `FunctionIO`, `ModuleIO`, `GlobalVarIO`, `AllocaIO`, `LoadIO`, `StoreIO`, `UnreachableIO`. Each `init()` selects exposed properties and whether they are replaceable.
- Integration role: the pass instruments module constructors/destructors for module/global hooks, regular functions for function/instruction hooks, optionally writes JSON config and C stub runtime, and verifies the module before returning preservation.
- Dependencies: `InstrumentorConfigFile.h`, `InstrumentorStubPrinter.h`, `InstrumentorUtils.h`, IR builder/data layout APIs, VFS/IRReader/Verifier, and LLVM diagnostics.
- Risks/study notes: this is a meta-framework, so the complexity is in replacement semantics. High-risk areas are `GlobalVarIO::setAddress()` rewriting constant-expression users, indirect argument packing/unpacking, and making sure inserted instrumentation does not recursively instrument itself (`IIRB.NewInsts`, `Epoch`).

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorConfigFile.cpp`
- Purpose: serializes/deserializes `InstrumentationConfig` to/from JSON and expands config-path list files.
- `writeConfigToJSON()` emits base configuration options plus per-location instrumentation choices, including enabled flags, filters, argument toggles, replacement flags, and descriptions.
- `readConfigFromJSON()` parses the JSON object, maps `"configuration"` entries back onto `BaseConfigurationOption`s, updates per-opportunity enable/filter/argument flags, and disables unseen opportunities by default.
- `readConfigPathsFile()` reads newline-separated config paths, resolves relative paths against the paths-file directory, and appends them into the CLI `ConfigFiles` list.
- Dependencies: LLVM JSON, VFS, `MemoryBuffer`, `StringSaver`, and `DiagnosticInfoInstrumentation` for non-fatal warnings.
- Risks/study notes: parsing is permissive but warning-heavy. Unknown keys and type mismatches are diagnosed then ignored; malformed structure disables/ignores pieces rather than hard-failing the entire pass. Relative path expansion is visible here, not hidden elsewhere.

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorStubPrinter.cpp`
- Purpose: emits a C stub runtime implementing all enabled instrumentor callbacks, mainly for testing/prototyping instrumentation runtimes.
- `getAsCType()` and `getPrintfFormatString()` translate LLVM argument types/flags into simple C types and `printf` formats for integers, pointers, strings, floats, and doubles.
- `IRTCallDescription::createCSignature()` mirrors the runtime ABI logic from the main instrumentor, generating direct and/or indirect variants depending on `IRTArg` flags and replaceable-argument constraints.
- `createCBodies()` emits trivial `printf`-based bodies and returns either the replaced value or `0` when the runtime function is modeled as returning something.
- `printRuntimeStub()` writes a compilable C file with includes and one function body per enabled instrumentation opportunity.
- Integration role: called from `InstrumentorPass::run()` after config loading, using the active config to materialize an ABI-compatible stub file.
- Risks/study notes: type coverage is intentionally shallow. Unsupported LLVM types print as `<>`; this is suitable for scaffolding, not a complete production runtime generator.

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorUtils.cpp`
- Purpose: implements filter evaluation for instrumentation opportunities, letting JSON config selectively enable instrumentation using a small expression language.
- `FilterEvaluator` supports `&&`, `||`, parentheses, integer comparisons (`== != < > <= >=`), string comparisons, pointer null checks, and string `.startswith("...")`.
- `evaluateFilter()` populates constant property tables by calling enabled `IRTArg` getters, classifies dynamic/non-constant properties by type, and conservatively treats dynamic values as passing while still validating filter syntax.
- Dependencies: `InstrumentationOpportunity`, `InstrumentationConfig`, `InstrumentorIRBuilderTy`, LLVM diagnostics, and `Expected`/`Error` utilities.
- Integration role: opportunity implementations can call this helper before emitting IR, allowing static property-based pruning without hardcoding filters in the pass.
- Risks/study notes: behavior is deliberately conservative. Non-constant values mostly cause the filter to pass, so filters are best at excluding based on compile-time-known metadata, not proving dynamic conditions false. The parser is hand-written and position-based, so malformed expressions are diagnosed precisely.

## `sources/llvm-project/llvm/lib/Transforms/IPO/Internalize.cpp`
- Purpose: internalizes externally linked globals/functions/aliases when a preservation policy says they are safe to hide, typically in LTO/linker-informed pipelines.
- Preservation policy combines hardcoded rules in `shouldPreserveGV()` with a callback `MustPreserveGV`; default construction uses `PreserveAPIList`, which loads glob patterns from `internalize-public-api-file` and `internalize-public-api-list`.
- Comdat-aware logic is important: `checkComdat()` records comdat size/external visibility, and `maybeInternalize()` either drops singleton comdats, converts multi-member comdats to `NoDeduplicate` on non-Wasm targets, or skips internalization if any member must stay external.
- `internalizeModule()` also preserves `llvm.used`, `llvm.compiler.used`, ctor/dtor anchors, stack protector symbols, GPU RPC entrypoints, and anything gathered by `collectUsedGlobalVariables()`.
- Integration role: new-PM `InternalizePass::run()` is a straightforward module transform returning `none()` on change.
- Risks/study notes: correctness depends on preservation inputs being complete. The pass intentionally assumes linker/global knowledge it would not have in normal compilation; missing a preserve pattern can silently change linkage and break external references.

## `sources/llvm-project/llvm/lib/Transforms/IPO/LoopExtractor.cpp`
- Purpose: extracts loops into separate helper functions, primarily as a debugging/bugpoint-oriented transform rather than a normal optimization.
- There are both legacy and new-PM wrappers. The shared `LoopExtractor` helper walks module functions, inspects `LoopInfo`/`DominatorTree`, and uses `CodeExtractor` to pull loops into new functions.
- Extraction policy is conservative: it skips `optnone`, empty functions, non-`LoopSimplify` loops, and the degenerate “function is basically only this one loop” wrapper case unless the wrapper has extra control flow or nontrivial exits.
- `extractLoop()` builds `CodeExtractorAnalysisCache`, erases the loop from `LoopInfo` before extraction, and decrements the configured extraction budget `NumLoops`.
- Dependencies: `LoopInfo`, `DominatorTree`, optional `AssumptionCache`, `BreakCriticalEdges`, `LoopSimplify`, and `CodeExtractor`.
- Integration role: `createLoopExtractorPass()` extracts as many as allowed; `createSingleLoopExtractorPass()` limits to one loop. The new-PM pass preserves `LoopAnalysis` only.
- Risks/study notes: this is intentionally not a profitability pass. It mutates the function list while iterating the module, so `runOnModule()` carefully snapshots the original end iterator and loop count.
