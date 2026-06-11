## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp`
Purpose: core LLVM AddressSanitizer instrumentation pass for module- and function-level IR rewriting. The visible code covers shadow-memory mapping selection, runtime callback declaration, per-access instrumentation, stack/global poisoning scaffolding, and pass entrypoints.

Important symbols/configuration:
- Target shadow mapping is centralized in `ShadowMapping` and `getShadowMapping()`, with many target/OS-specific constants such as `kDefaultShadowScale`, `kDynamicShadowSentinel`, and per-platform offsets. `memToShadow()` applies the mapping as `(addr >> scale) +/| offset`.
- Many hidden `cl::opt` flags control behavior: access instrumentation (`asan-instrument-reads/writes/atomics/byval`), shadow mode (`asan-force-dynamic-shadow`, `asan-with-ifunc`), stack/global handling (`asan-stack`, `asan-globals`, `asan-use-after-scope`, `asan-use-after-return`, `asan-redzone-byval-args`), optimization heuristics (`asan-opt-*`), and target ABI details (`asan-constructor-kind`, destructor override, globals GC/comdat/private alias/ODR indicator).
- `AddressSanitizerPass::run()` skips already-instrumented modules via `nosanitize_address`, walks functions, then runs `ModuleAddressSanitizer`.
- `ASanAccessInfo` packs access kind/size/kernel mode for intrinsic-based callback lowering.
- `RuntimeCallInserter` is an EH-aware helper that tracks inserted runtime calls and retrofits `funclet` operand bundles for scoped EH personalities.

Dependencies/integration role:
- Deeply integrated with LLVM IR, analysis, and transform utilities: `TargetLibraryInfo`, `TargetTransformInfo`, `StackSafetyGlobalAnalysis`, `ObjectSizeOffsetVisitor`, EH personality helpers, `ASanStackFrameLayout`, `ModuleUtils`, `PromoteMemToReg`, etc.
- Runtime ABI is encoded by string constants such as `__asan_report_*`, `__asan_*globals`, `__asan_init`, `__sanitizer_ptr_cmp/sub`, stack malloc/free names, and shadow globals.
- Module-level code rewrites globals with redzones and emits ctor/dtor registration paths specialized for ELF/COFF/Mach-O.
- Function-level code instruments ordinary loads/stores, atomics, masked/vp vector memory ops, mem intrinsics, pointer compare/sub, and stack allocas.

Risks:
- File explicitly does not handle scalable vectors fully; stack allocas with scalable vector content are skipped.
- Large platform matrix means shadow-offset mistakes or constructor/section policy mistakes would be target-specific and subtle.
- Attribute invalidation is nontrivial: `removeASanIncompatibleFnAttributes()` widens memory effects and removes `writeonly`/assumptions to avoid later unsound optimization.
- AMDGPU, Windows EH, `localescape`, `returns_twice`, inline asm, and dynamic shadow rematerialization each have dedicated special cases; regressions likely cluster there.
- `instrumentFunction()` has multiple skip paths (`Naked`, `DisableSanitizerInstrumentation`, `AvailableExternally`, presplit coroutines, debug-function filter), so frontends/pipelines must set attributes consistently.

Study notes:
- Read in layers: `getShadowMapping()` -> `initializeCallbacks()` -> `instrumentFunction()` -> `instrumentMop()`/`instrumentAddress()` -> `FunctionStackPoisoner`.
- The main optimization idea is to avoid checks when object-size analysis proves accesses safe (`isSafeAccess`) and to coalesce repeated temp instrumentation within a basic block.
- Stack poisoning logic is elaborate because it rewrites allocas into a synthetic frame layout, emits metadata into left redzones, handles fake stack for use-after-return, and synchronizes lifetime intrinsics with shadow updates.
- Global instrumentation rewrites each global into `{payload, right-redzone}` plus metadata records, then registers those records with the runtime in a format that varies by object format.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/AllocToken.cpp`
Purpose: instruments allocation calls so each allocation site carries a token ID, either as an extra argument or encoded in the callee name. It also lowers `llvm.alloc_token_id` intrinsics to constants.

Important symbols/configuration:
- Hidden CLI options: `alloc-token-prefix`, `alloc-token-max`, `alloc-token-fast-abi`, `alloc-token-extended`, `alloc-token-cover-replaceable-new`, `alloc-token-fallback`.
- `resolveOptions()` merges pass options with module flags (`alloc-token-mode`, `alloc-token-max`, `alloc-token-fast-abi`, `alloc-token-extended`) and then command-line overrides.
- Token generation modes are modeled as small strategy classes behind `std::variant`: `IncrementMode`, `RandomMode`, `TypeHashMode`, `TypeHashPointerSplitMode`.
- `getAllocTokenMetadata()` expects `!alloc_token` metadata shaped as `!{<type-name>, <contains-pointer>}` or the equivalent intrinsic payload.
- `replaceAllocationCall()` preserves `call` vs `invoke`, metadata, attributes, calling convention, and tail-callness where applicable.

Dependencies/integration role:
- Uses `TargetLibraryInfo`, `MemoryBuiltins::isAllocationFn`, `OptimizationRemarkEmitter`, and `Support/AllocToken.h` token helpers.
- Works only on functions marked `sanitize_alloc_token` unless merely lowering intrinsics.
- Default coverage is standard allocation libcalls plus replaceable C++ `operator new`; `Extended` adds non-libcall allocators tagged with `!alloc_token`.
- Replacement symbols are materialized by `getTokenAllocFunction()`, using `__alloc_token_` prefix by default and optionally embedding token IDs in the function name for fast ABI.

Risks:
- Vararg allocators are skipped entirely.
- If metadata is missing or type inference failed, hash-based modes fall back to `ClFallbackToken` and emit optimization remarks; precision depends on frontend metadata quality.
- `FastABI` changes symbol naming rather than signature shape, so runtime/allocator side must provide the exact generated names.
- `shouldInstrumentCall()` only handles direct calls with a resolvable `CalledFunction`; indirect/custom dispatch is untouched unless represented as the intrinsic.

Study notes:
- The core flow is `instrumentFunction()` -> collect candidate `CallBase`/intrinsics -> `replaceAllocationCall()` or `replaceIntrinsicInst()`.
- `ignoreInstrumentableLibFunc()` deliberately excludes `strdup`/`strndup` family even though they allocate.
- Cache keying for replacement callees uses `(LibFunc, token)` only in fast-ABI mode; otherwise token value is runtime data, so one wrapper per `LibFunc` is enough.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/BlockCoverageInference.cpp`
Purpose: computes a minimal set of basic blocks that must be instrumented so block execution coverage for the rest can be inferred from CFG dependencies.

Important symbols/configuration:
- Main state lives in `PredecessorDependencies` and `SuccessorDependencies`; a block is instrumented iff both dependency sets are empty in `shouldInstrumentBlock()`.
- Constructor immediately runs `findDependencies()`, enforces `ForceInstrumentEntry` if requested, and updates statistics.
- `getInstrumentedBlocksHash()` CRC-hashes the indices of instrumented blocks for stable identification.
- Debug/visualization support includes `dump()`, `viewBlockCoverageGraph()`, and DOT graph traits that color instrumented nodes gray and dependency edges red/blue.

Dependencies/integration role:
- Uses DFS helpers and `BasicBlockUtils`, plus graph visualization support from `GraphWriter`.
- Eligibility gate is conservative: skips `noreturn` functions and functions with more than 1500 blocks, and aborts if some block cannot reach a terminal block.
- Algorithm computes, for each block, forward reachability from entry and reverse reachability from terminals while avoiding the block, then derives predecessor/successor inference dependencies.
- Afterwards it builds a mutual-dependency graph, assumed to decompose into paths, and clears one side of dependencies along each path to break cycles and achieve a valid instrumentation set.

Risks:
- Current implementation is explicitly quadratic in number of blocks; size cutoff is a hard practical guardrail.
- Correctness relies on CFG assumptions: every block must reach a terminal, and the mutual-dependency graph is treated as path-only.
- If ineligible, the dependency maps remain empty and callers must interpret that as “instrument everything” behavior through `shouldInstrumentBlock()`.

Study notes:
- Best mental model: ambiguous blocks are those not inferable from only predecessors or only successors; the second phase trims cycles among mutually dependent blocks.
- `ForceInstrumentEntry` is implemented by clearing the entry block’s dependencies, not by a separate override path.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/BoundsChecking.cpp`
Purpose: inserts runtime bounds checks before memory-touching instructions using object-size/offset analysis, trapping or calling a UBSan-style runtime handler on failure.

Important symbols/configuration:
- Hidden option `bounds-checking-single-trap` enables reuse of one trap block per function in compatible modes.
- `BoundsCheckingPass::Options` drives behavior: raw trap vs runtime handler (`Opts.Rt`), merge behavior, and optional `GuardKind`.
- `getBoundsCheckCond()` computes overflow conditions from `ObjectSizeOffsetEvaluator` plus `ScalarEvolution` range reasoning. It checks:
  - signed `offset >= 0` when needed,
  - unsigned `size >= offset`,
  - unsigned `size - offset >= needed_size`.
- `InsertTrap()` chooses between `llvm.trap` and `llvm.ubsantrap`; `InsertCall()` emits a named runtime handler such as `__ubsan_handle_local_out_of_bounds[_minimal][_abort|_preserve]`.

Dependencies/integration role:
- Operates as a function pass over loads/stores/atomic cmpxchg/atomic rmw, ignoring volatile operations.
- Uses `TargetLibraryInfo`, `ScalarEvolution`, `ObjectSizeOffsetEvaluator`, `TargetFolder`, and LLVM intrinsics including `allow_ubsan_check`.
- `insertBoundsCheck()` splits the current block at the checked instruction, creates/obtains a trap block, and branches to trap or continuation.

Risks:
- If object size/offset are not both known, checks are not inserted (`ChecksUnable`), so coverage is partial by analysis precision.
- CFG rewriting is invasive: per-check block splitting can increase CFG complexity substantially unless merging/reuse options are used.
- Runtime-call mode with `MayReturn` branches back to continuation, so caller-visible semantics depend on the chosen handler.
- Preserving all registers is only applied for returning runtime handlers and duplicates logic noted elsewhere in Clang codegen.

Study notes:
- The pass is intentionally local and conservative; it does not try to prove more than exact underlying size/offset.
- `BuilderTy` always sets `nosanitize` metadata on inserted IR to avoid recursive sanitizer instrumentation.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/CGProfile.cpp`
Purpose: builds module-level call graph profile metadata (`"CG Profile"`) by aggregating estimated call counts from block frequency info and indirect-call value profiling.

Important symbols/configuration:
- `runCGProfilePass()` accumulates counts in `MapVector<pair<Function*, Function*>, uint64_t>`.
- `UpdateCounts()` filters out zero counts, non-lowered calls per `TargetTransformInfo`, null callees, and `dllimport` callees, then saturating-adds counts.
- `addModuleFlags()` emits a module flag `"CG Profile"` whose value is a distinct MDTuple of `(caller, callee, count)` nodes.

Dependencies/integration role:
- Uses `BlockFrequencyAnalysis` to derive per-basic-block execution counts from existing profile data (`F.getEntryCount()` must exist).
- Uses `InstrProfSymtab` plus `getValueProfDataFromInst(..., IPVK_IndirectCallTarget, ...)` to turn indirect-call value profile targets into functions.
- Runs as a module pass but pulls per-function analyses from the `FunctionAnalysisManager`.

Risks:
- `CGProfilePass::run()` ignores the boolean return from `runCGProfilePass()` and always returns `PreservedAnalyses::all()`, even though module flags may be appended; that is a notable preservation/invalidity mismatch in the visible code.
- Indirect-call profiling silently degrades if `Symtab.create()` fails.
- Only functions with entry counts participate, so output quality depends entirely on prior profiling passes.

Study notes:
- This pass does not rewrite IR instructions; it materializes summarized metadata for downstream consumers such as ThinLTO or profile-guided optimizations.
- Direct calls use the containing block’s profile count; indirect calls use value-profile counts instead of block count.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/CMakeLists.txt`
Purpose: declares the `LLVMInstrumentation` component library and enumerates the instrumentation pass implementation units built into it.

Important symbols/configuration:
- `add_llvm_component_library(LLVMInstrumentation ...)` includes the files in this work item plus many sibling passes such as `DataFlowSanitizer.cpp`, `InstrProfiling.cpp`, `SanitizerCoverage.cpp`, `ThreadSanitizer.cpp`, `HWAddressSanitizer.cpp`, and others.
- `DEPENDS intrinsics_gen` shows these sources rely on generated intrinsic declarations.
- `LINK_COMPONENTS` lists required LLVM subsystems: `Analysis`, `Core`, `Demangle`, `MC`, `Support`, `TargetParser`, `TransformUtils`, `ProfileData`.

Dependencies/integration role:
- This file is the build-system integration point that groups instrumentation passes into one LLVM component library and exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms`.

Risks:
- Adding/removing a pass source here directly changes library composition; mismatches with headers, generated intrinsics, or link components would surface as build/link failures.
- The library’s broad dependency surface reflects how instrumentation passes commonly span IR, analysis, target parsing, and profiling infrastructure.

Study notes:
- Manifest order here is useful for locating related passes in the same subsystem; it also shows `BlockCoverageInference.cpp` is shipped as part of the general instrumentation library rather than a standalone profiling-only target.
