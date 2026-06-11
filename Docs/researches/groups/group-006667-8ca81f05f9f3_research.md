## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/KCFI.cpp`

Purpose: function pass `KCFIPass::run` lowers `kcfi` operand bundles on indirect calls into explicit IR checks plus `debugtrap` for targets that do not lower KCFI in the backend.

Important symbols/configuration:
- `DiagnosticInfoKCFI`: custom diagnostic used for incompatible attribute reporting.
- Module gate: pass exits unless module flag `"kcfi"` is present.
- Function attribute check: rejects `"patchable-function-prefix"` with generic lowering because inserted NOP size is unknown.
- `NumKCFIChecks`: counts transformed checks.
- ARM/Thumb special case: clears function-pointer LSB before reading the hash slot.

Dependencies and mechanics:
- Scans `instructions(F)` for `CallInst` carrying operand bundle `LLVMContext::OB_kcfi`.
- Uses `CallBase::removeOperandBundle` to clone the call without the bundle, preserving metadata and replacing uses.
- For indirect calls only, computes `HashPtr = gep i32, FuncPtr, -1`, loads expected type hash from memory immediately before the function entry, compares against the bundle hash, splits the block with `SplitBlockAndInsertIfThen`, and inserts `llvm.debugtrap`.
- Uses `MDBuilder::createUnlikelyBranchWeights()` to bias the failure edge.

Integration role:
- Sits between frontend-emitted KCFI bundles and backend codegen, converting abstract CFI intent into explicit IR control flow and trap behavior when target support is missing.

Risks:
- Assumes KCFI hash lives at `i32[-1]` relative to callable entry; ABI/layout mismatch would miscompile or trap incorrectly.
- Only handles `CallInst` discovered in the function walk; behavior depends on bundle placement already being canonical.
- Diagnostic for `patchable-function-prefix` is emitted, but the pass continues transforming.
- ARM/Thumb pointer normalization is architecture-specific; other pointer tagging schemes are not handled here.

Study notes:
- This is a small, self-contained example of operand-bundle lowering.
- Key pattern to study is “clone call without bundle, then materialize side-checks around the cloned call”.
- The pass preserves nothing on change because it mutates instructions and CFG.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/LowerAllowCheckPass.cpp`

Purpose: lowers `llvm.allow_*` intrinsics to constant booleans, using profile hotness, random sampling, or sanitizer function attributes to decide whether a check remains enabled.

Important symbols/configuration:
- CLI knobs:
  - `lower-allow-check-percentile-cutoff-hot`
  - `lower-allow-check-random-rate`
- `LowerAllowCheckPass::Options` drives per-kind cutoffs for `allow_ubsan_check` and `allow_runtime_check`.
- `NumChecksTotal` / `NumChecksRemoved` statistics.
- `RemarkInfo` plus `emitRemark` generate optimization remarks for removed vs allowed checks.

Dependencies and mechanics:
- Lazily pulls analyses only if needed:
  - `BlockFrequencyAnalysis`
  - `ProfileSummaryAnalysis` via `ModuleAnalysisManagerFunctionProxy`
  - `OptimizationRemarkEmitterAnalysis`
- `ShouldRemoveHot` checks whether the parent block is within a hot percentile.
- `ShouldRemoveRandom` uses module RNG seeded by function name and a Bernoulli distribution.
- Handles intrinsics:
  - `allow_ubsan_check`
  - `allow_runtime_check`
  - `allow_sanitize_address`
  - `allow_sanitize_thread`
  - `allow_sanitize_memory`
  - `allow_sanitize_hwaddress`
- Replaces each intrinsic with `ConstantInt::getBool(...)`, then erases it.

Integration role:
- Converts policy intrinsics into ordinary IR constants before later simplification passes, letting optimizers fold away branches and instrumentation paths.

Risks:
- Random-rate semantics are slightly non-obvious: `ShouldRemoveRandom` returns true when the Bernoulli draw fails, so the configured probability is the probability of keeping unconditional checks, not removing them.
- Hotness decisions depend on profile availability and `getBlockProfileCount`; missing profile data degrades to “not hot”.
- Direct `cast<ConstantInt>` on `allow_ubsan_check` kind assumes frontend/intrinsic contract is already enforced.

Study notes:
- Good example of an IR pass that preserves CFG while still invalidating most other analyses.
- `printPipeline` serializes pass options verbosely, one cutoff entry at a time, to guarantee round-trippable pipeline text.
- `IsRequested()` is a fast gate for whether command-line overrides were explicitly provided.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfInstrumentation.cpp`

Purpose: instruments memory accesses and memory intrinsics for MemProf, either by inline shadow-memory counter increments or runtime callbacks, and injects module/runtime setup globals and constructors.

Important symbols/configuration:
- Versioning/runtime names:
  - `LLVM_MEM_PROFILER_VERSION`
  - `__memprof_init`
  - `__memprof_shadow_memory_dynamic_address`
  - `__memprof_profile_filename`
  - `__memprof_histogram`
- Shadow mapping constants:
  - `DefaultMemGranularity = 64`
  - `HistogramGranularity = 8`
  - `DefaultShadowScale = 3`
- Major CLI flags:
  - read/write/atomic instrumentation toggles
  - callback mode via `memprof-use-callbacks`
  - callback prefix override
  - mapping scale/granularity
  - stack instrumentation toggle
  - histogram mode
  - runtime default options
- Stats track instrumented vs skipped stack accesses.

Dependencies and mechanics:
- `ShadowMapping` encodes `shadow = ((mem & mask) >> scale) + DynamicShadowOffset`.
- `MemProfiler::isInterestingMemoryAccess` recognizes:
  - loads/stores
  - `atomicrmw` / `cmpxchg`
  - masked load/store intrinsics
  - excludes non-AS0 pointers, `swifterror`, MemProf’s own shadow load, PGO counter sections, and LLVM/internal profiler globals.
- `instrumentAddress` either calls runtime hooks or emits inline load/add/store on shadow memory; histogram mode saturates at 255 using a split conditional block.
- `instrumentMaskedLoadOrStore` instruments vector lanes individually, respecting constant or dynamic masks.
- `instrumentMemIntrinsic` rewrites `memmove`/`memcpy`/`memset` to MemProf runtime functions.
- Module pass always creates ctor/init plumbing and global config variables via `createSanitizerCtorAndInitFunctions`, `appendToGlobalCtors`, and COMDAT-aware globals.

Integration role:
- Function pass injects per-access profiling.
- Module pass injects runtime initialization and IR-visible globals consumed by the MemProf runtime.
- Special-cases Objective-C `+load` methods to force early `__memprof_init` before static constructors.

Risks:
- Inline shadow logic assumes dynamic shadow address is initialized and address-space 0 mapping is valid.
- Histogram mode is restricted by an assertion to default mapping granularity.
- Stack accesses are skipped by default, which affects coverage.
- `ClDebugFunc == F.getName()` causes early return, so the named function is not instrumented; this is easy to misread as “only debug this function”.
- Masked vector instrumentation can increase CFG size substantially due to per-lane conditional blocks.

Study notes:
- This file cleanly separates module setup from per-function instrumentation.
- The exclusion logic in `isInterestingMemoryAccess` is the key correctness filter.
- `initializeCallbacks` centralizes all runtime symbol declarations, making callback ABI easy to audit.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/MemProfUse.cpp`

Purpose: consumes MemProf profile data and annotates IR with allocation metadata, callsite metadata, indirect-call value profile metadata, and optional static-data section prefixes.

Important symbols/configuration:
- Matching/diagnostic CLI flags:
  - `memprof-match-hot-cold-new`
  - `memprof-print-match-info`
  - `memprof-print-matched-alloc-stack`
  - `memprof-print-function-guids`
  - `memprof-salvage-stale-profile`
  - `memprof-attach-calleeguids`
  - `memprof-matching-cold-threshold`
  - `memprof-annotate-static-data-prefix`
- Matching stats cover missing/mismatched profiles, matched alloc contexts/callsites, and global-var annotation outcomes.
- Hash helpers:
  - `computeStackId(...)` uses truncated BLAKE3 over `(FunctionGUID, LineOffset, Column)`.
  - `getStringContentHash` uses LLVM MD5 for string literals.

Dependencies and mechanics:
- Reads profile through `IndexedInstrProfReader`; rejects missing/non-MemProf inputs with `DiagnosticInfoPGOProfile`.
- `extractCallsFromIR` reconstructs caller/callee edges from debug info, including special handling for allocators with hot/cold variants.
- `computeUndriftMap` and `undriftMemProfRecord` use longest common subsequence to realign stale profile source locations against current IR.
- `readMemprof`:
  - looks up per-function MemProf records by GUID from `F.getName()`
  - builds leaf-location maps for allocation sites and callsites
  - reconstructs inlined call stacks from debug loc chains
  - matches allocation contexts via prefix inclusion and emits `!memprof` / `!callsite`
  - matches callsites and optionally adds indirect-call VP metadata with candidate callee GUIDs
- `annotateGlobalVariables` optionally assigns section prefixes `"hot"` or `"unlikely"` using data-access profile payload, with exceptions for explicit sections, linker declarations, reserved names, and optionally string literals.

Integration role:
- Bridges offline profile data into optimizer-visible IR metadata.
- Enables later allocation optimization, inlining/context-sensitive decisions, ICP assistance for indirect calls, and static data placement hints.

Risks:
- Matching quality depends heavily on debug info fidelity, especially linkage names, line offsets, and optionally column numbers.
- Local-linkage handling relies on `F.getName()` rather than `getIRPGOFuncName()` to match profiler GUID behavior; any naming drift still hurts lookup.
- Stale-profile salvage is heuristic and based on call-anchor LCS; false alignments are possible.
- Allocation matching only applies to allocator families recognized by `isAllocationWithHotColdVariant`.
- Global string literal annotation can be unstable by name, hence the content-hash fallback; if initializer is not a constant string, annotation is skipped.

Study notes:
- This file has two distinct responsibilities: dynamic allocation/callsite metadata attachment and static-data section-prefix annotation.
- The core conceptual model is “match IR debug-location call stacks against profiled call stacks by stack-id prefix”.
- `handleAllocSite` and `handleCallSite` are the best entry points for understanding what metadata gets attached and under what conditions.
