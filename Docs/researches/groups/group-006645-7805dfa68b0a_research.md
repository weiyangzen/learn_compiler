## `sources/llvm-project/llvm/lib/Transforms/IPO/BarrierNoopPass.cpp`
- Purpose: defines a legacy `ModulePass` that does nothing and returns `false`, used purely as a scheduling barrier in LLVM’s implicitly nested pass manager.
- Important symbols/configuration: `class BarrierNoop : ModulePass`, `llvm::createBarrierNoopPass()`, `INITIALIZE_PASS(..., "barrier", "A No-Op Barrier Pass", false, false)`.
- Dependencies/integration: includes `llvm/InitializePasses.h`, `llvm/Pass.h`, and `llvm/Transforms/IPO.h`; integrates via the legacy pass-registration path, not the new PM.
- Risks/study notes: file explicitly labels this as a hack for CGSCC/module pass ordering. It preserves everything by doing nothing, but its existence signals pass-pipeline structure constraints rather than optimization logic.

## `sources/llvm-project/llvm/lib/Transforms/IPO/BlockExtractor.cpp`
- Purpose: extracts selected basic blocks into standalone functions, either from an in-memory group list or from a command-line file.
- Important symbols/configuration: hidden flags `-extract-blocks-file` and `-extract-blocks-erase-funcs`; helper `BlockExtractor` class with `loadFile()`, `splitLandingPadPreds()`, and `runOnModule()`; new-PM entrypoint `BlockExtractorPass::run`.
- Dependencies/integration: relies on `MemoryBuffer` for parsing block lists, CFG utilities like `SplitLandingPadPredecessors`, and `CodeExtractor`/`CodeExtractorAnalysisCache` for actual outlining. It operates at module scope but rewrites per-function CFG before extraction.
- Risks/study notes: input validation is strict and fatal on malformed names; extraction assumes `BBs[0]` exists in each group; invoke unwind destinations are force-added to extraction sets; optional body erasure rewrites all original functions with `deleteBody()` and then forces `ExternalLinkage`, which is a strong post-transform behavior.

## `sources/llvm-project/llvm/lib/Transforms/IPO/CMakeLists.txt`
- Purpose: builds the `LLVMipo` component library and declares which IPO transform sources belong to it.
- Important symbols/configuration: `add_llvm_component_library(LLVMipo ...)`, `COMPONENT_NAME IPO`, `ADDITIONAL_HEADER_DIRS`, `DEPENDS intrinsics_gen omp_gen`, and `LINK_COMPONENTS` list.
- Dependencies/integration: this is the build-time aggregation point for IPO passes such as `BarrierNoopPass.cpp`, `BlockExtractor.cpp`, `FunctionAttrs.cpp`, etc. Linked LLVM subsystems include analysis, IR IO, transform utils, instrumentation, OpenMP frontend, and more.
- Risks/study notes: duplicate `Demangle` appears in `LINK_COMPONENTS`; source membership here is the authoritative subset boundary for the IPO library in this prompt.

## `sources/llvm-project/llvm/lib/Transforms/IPO/CalledValuePropagation.cpp`
- Purpose: propagates small sets of possible function targets through SSA/memory/returns and attaches `!callees` metadata to indirect calls.
- Important symbols/configuration: hidden cap `-cvp-max-functions-per-value` (default `4`); `IPOGrouping` distinguishes register/return/memory states; `CVPLatticeVal` models `Undefined`, `FunctionSet`, `Overdefined`, `Untracked`; `CVPLatticeFunc` customizes `SparseSolver`.
- Dependencies/integration: built on `Analysis/SparsePropagation.h`, `ValueLatticeUtils`, `MDBuilder`, and interprocedural tracking helpers such as `canTrackArgumentsInterprocedurally`, `canTrackReturnsInterprocedurally`, and `canTrackGlobalVariableInterprocedurally`. `runCVP()` collects indirect calls during solve, then writes `LLVMContext::MD_callees`.
- Risks/study notes: analysis is intentionally narrow: only a few instruction kinds are modeled, global-memory tracking only handles direct `GlobalVariable` operands, and larger target sets collapse to overdefined. The pass currently returns `PreservedAnalyses::all()` even after mutating metadata, so study whether metadata-only mutation is intentionally treated as preserved here.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ConstantMerge.cpp`
- Purpose: canonicalizes duplicate global constants so multiple identical constant globals share one backing definition.
- Important symbols/configuration: `FindUsedValues`, `IsBetterCanonical`, `isUnmergeableGlobal`, `makeMergeable`, `replace`, and the iterative `mergeConstants()` loop; statistic `NumIdenticalMerged`.
- Dependencies/integration: uses `DenseMap<Constant *, GlobalVariable *>` keyed by initializer identity, debug-info copying via `DIGlobalVariableExpression`, alignment merging via `DataLayout`, and module globals iteration with early-increment ranges.
- Risks/study notes: merging is conservative around `llvm.used`, thread-local globals, sections, non-default address spaces, weak-for-linker values, metadata beyond debug locs, and comdat mismatches. The iterative loop matters because merging one constant can expose more merge opportunities through rewritten initializers.

## `sources/llvm-project/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp`
- Purpose: emits or replaces a module-level `__cfi_check` routine for cross-DSO control-flow integrity using type metadata.
- Important symbols/configuration: `CrossDSOCFI::extractNumericTypeId`, `buildCFICheck`, `runOnModule`; module flag gate `"Cross-DSO CFI"`; statistic `NumTypeIds`; branch-weight metadata via `VeryLikelyWeights`.
- Dependencies/integration: scans `MD_type` on `GlobalObject`s plus named metadata `cfi.functions`; creates `__cfi_check` and `__cfi_check_fail`; uses `Intrinsic::type_test` and `Triple` for ARM/thumb attribute adjustment.
- Risks/study notes: only 64-bit numeric type IDs are accepted; anonymous-namespace vtables are filtered out by metadata shape; existing frontend weak stubs are overwritten by `deleteBody()`. The generated switch falls back to trap on unknown IDs or failed `type_test`.

## `sources/llvm-project/llvm/lib/Transforms/IPO/DeadArgumentElimination.cpp`
- Purpose: removes unused function parameters and return-value components, optionally strips dead varargs, and can poison unused call operands when signature changes are unsafe.
- Important symbols/configuration: legacy wrappers `DAE` and bugpoint-only `DAH`; statistics for eliminated args/returns and poison replacements; key routines `deleteDeadVarargs`, `surveyFunction`, `markValue/markLive/propagateLiveness`, `removeDeadStuffFromFunction`, `removeDeadArgumentsFromCallers`.
- Dependencies/integration: mixes legacy and new PM APIs; depends on IR cloning/splicing, attribute rewriting, `OptimizationRemarkEmitter`, `SplitEdge` for invoke result materialization, and debug metadata updates including `DISubprogram::cloneWithCC(DW_CC_nocall)`.
- Risks/study notes: behavior is heavily constrained by ABI/calling-convention correctness: musttail, naked, inalloca/preallocated, varargs, exact-definition checks, and metadata-only uses all affect transform legality. There is a suspicious condition in `markFnOrRetTyFrozenOnMusttail()` using `!= SwiftTail || != Tail`, which effectively always freezes the whole function; worth reviewing closely.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ElimAvailExtern.cpp`
- Purpose: removes or privatizes `available_externally` definitions after they have served optimization/import purposes.
- Important symbols/configuration: flags `-avail-extern-to-local` and `-avail-extern-gv-in-addrspace-to-local`; helpers `deleteFunction`, `getNewName`, and overloads of `convertToLocalCopy`; statistics for removals/conversions.
- Dependencies/integration: uses `CtxProfAnalysis` to prefer localization over deletion in specialized contextual-profiling modules; uses `getUniqueModuleId()` for collision-resistant renaming.
- Risks/study notes: function localization only rewrites direct-call uses to the local clone and leaves non-call uses pointing at a declaration of the original name, preserving identity-sensitive behavior. Global-variable privatization is explicitly described as generally unsafe outside special cases, and normal elimination drops initializers/bodies then converts linkage to external.

## `sources/llvm-project/llvm/lib/Transforms/IPO/EmbedBitcodePass.cpp`
- Purpose: serializes module IR back into bitcode and embeds it into the module as a global payload section.
- Important symbols/configuration: rejects duplicate embedding if `llvm.embedded.module` already exists; supports `IsThinLTO` and `EmitLTOSummary`; section name passed to `embedBufferInModule()` is `.llvm.lto`.
- Dependencies/integration: uses `BitcodeWriterPass` or `ThinLTOBitcodeWriterPass`, checks object format via `Triple`, and relies on `ModuleUtils` embedding support.
- Risks/study notes: only ELF and COFF are accepted; failure is via `reportFatalUsageError`. The pass always returns `PreservedAnalyses::none()` because it mutates the IR by adding the embedded global.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ExpandVariadics.cpp`
- Purpose: rewrites variadic functions/calls into fixed-arity `va_list` forms, either as an optimization preserving ABI or as ABI-lowering for supported targets.
- Important symbols/configuration: hidden override `expand-variadics-override` with `Unspecified/Disable/Optimize/Lowering`; core abstractions are `VariadicABIInfo`, `ExpandVariadics`, and `ExpandedCallFrame`; target implementations shown for AMDGPU, NVPTX, SPIR-V, and Wasm.
- Dependencies/integration: heavily uses `IRBuilder`, `Intrinsic::{vastart,vaend,vacopy}`, `DataLayout`, `ModuleUtils` lifetime intrinsics, target triples, and target-specific address spaces (`NVPTXAS`, SPIR-V generic AS handling). It rewrites both function definitions and callsites, then cleans up remaining va intrinsics.
- Risks/study notes: legality is narrow: only certain calling conventions, no naked functions, no musttail expansion, no invoke-site support in initial implementation, and ABI rewrite can fatal on unsupported `CallBase` shapes. The pass is deeply ABI-sensitive: frame layout, indirect/byval/byref handling, stack alignment, and target-specific `va_list` representation are the critical study areas.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ExtractGV.cpp`
- Purpose: keeps or deletes selected global values while making the remaining cross-module references link-safe.
- Important symbols/configuration: `makeVisible()` rewrites linkage/visibility, `ExtractGVPass` stores target names in `Named`, and `run()` handles globals, functions, aliases, and ifuncs separately.
- Dependencies/integration: module-only transform using IR container APIs; for deleted aliases/ifuncs it synthesizes replacement declarations of matching type and RAUWs old users.
- Risks/study notes: behavior differs by `deleteStuff` and `keepConstInit`; `linkonce*` is promoted to `weak*` to prevent dropping referenced symbols. The pass always returns `PreservedAnalyses::none()`, reflecting broad IR mutation.

## `sources/llvm-project/llvm/lib/Transforms/IPO/FatLTOCleanup.cpp`
- Purpose: removes `llvm.type.checked.load` instrumentation that should remain in embedded LTO bitcode but must not survive the non-LTO side of FatLTO compilation.
- Important symbols/configuration: `cleanUpTypeCheckedLoad()` handles both normal and relative variants; it rebuilds the `{ptr, i1}` result with a real load and constant `true`.
- Dependencies/integration: uses `Intrinsic::type_checked_load`, `type_checked_load_relative`, and `load_relative`; operates by rewriting intrinsic users then deleting now-unused intrinsic declarations.
- Risks/study notes: this pass assumes the frontend-generated checked-load idiom and intentionally destroys the failure path semantics by forcing success, expecting later CFG simplification to eliminate dead traps. It only touches explicit intrinsic users visible in the module.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ForceFunctionAttrs.cpp`
- Purpose: debugging/override pass that forcibly adds or removes function attributes from command-line lists or a CSV file.
- Important symbols/configuration: hidden options `-force-attribute`, `-force-remove-attribute`, `-forceattrs-csv-path`; helpers `hasConflictingFnAttr`, `addRequiredFnAttrs`, `wouldRemoveRequiredFnAttr`, and `forceAttributes`.
- Dependencies/integration: mutates `Function` attributes directly; CSV parsing uses `MemoryBuffer` and `line_iterator`; supports enum attrs and key/value string attrs from CSV.
- Risks/study notes: command-line add/remove lists are broad and final `Changed = true` is set whenever such lists are present, even if no per-function mutation occurred. Conflict logic is limited to a few known function-attribute combinations, so this is intentionally a blunt override tool rather than a verifier-driven system.

## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionAttrs.cpp`
- Purpose: the main IPO attribute-inference implementation, deriving memory behavior, capture/access properties, return properties, recursion/throw/free/sync/cold/willreturn traits, plus some ThinLTO summary propagation.
- Important symbols/configuration: many stats and hidden toggles (`enable-poison-arg-attr-prop`, `disable-nounwind-inference`, `disable-nofree-inference`, `disable-thinlto-funcattrs`); major helpers include `checkFunctionMemoryAccess`, `addMemoryAttrs`, `addArgumentAttrs`, `addNoAliasAttrs`, `addNonNullAttrs`, `addNoUndefAttrs`, `AttributeInferer`, `deriveAttrsInPostOrder`, and RPO/LTO inference passes.
- Dependencies/integration: ties together AA (`AAResults`, `MemoryEffects`), call-graph forms (`LazyCallGraph`, legacy `CallGraphSCC`), capture tracking, CFG/backedge analysis, constant-range reasoning, FP-class reasoning, summaries (`ModuleSummaryIndex`, `FunctionSummary`), and pass invalidation management. It serves both new-PM CGSCC/module passes and ThinLTO summary mutation.
- Risks/study notes: this file is inference-heavy and conservative around non-exact definitions, external linkage, operand bundles, metadata, volatile memory, callbacks, and SCC recursion. Several analyses are speculative within SCCs and later “meet” into safe attrs; study the separation between body-local inference, SCC-wide propagation, and top-down/RPO inference paths to understand why some attrs are derived in different passes.
