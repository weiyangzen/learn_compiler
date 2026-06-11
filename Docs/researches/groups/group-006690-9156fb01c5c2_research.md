## `sources/llvm-project/llvm/lib/Transforms/Utils/InlineFunction.cpp`
Purpose: core LLVM IR inliner implementation. It checks callsite legality, clones callee IR into caller IR, rewrites control flow/returns/EH, and preserves or reconstitutes metadata, profiling, aliasing, debug, and attribute semantics around the inline boundary.

Important symbols/configuration:
- `CanInlineCallSite`, `InlineFunctionImpl`, `InlineFunction`: public entry flow for validation then transformation.
- Hidden CLI knobs: `EnableNoAliasConversion`, `UseNoAliasIntrinsic`, `PreserveAlignmentAssumptions`, `InlinerAttributeWindow`.
- EH helpers: `LandingPadInliningInfo`, `getUnwindDestToken*`, `HandleInlinedLandingPad`, `HandleInlinedEHPad`.
- Metadata/attribute propagation: `propagateMemProfMetadata`, `propagateAllocTokenMetadata`, `PropagateCallSiteMetadata`, `PropagateInlinedFromMetadata`, `AddAliasScopeMetadata`, `AddParamAndFnBasicAttributes`, `AddReturnAttributes`.
- CFG/debug/profile maintenance: `fixupLineNumbers`, `updateCallerBFI`, `updateCallProfile`, `updateProfileCallee`, contextual-profile-aware `InlineFunction(..., PGOContextualProfile&, ...)`.

Dependencies:
- Heavy use of LLVM IR, EH, debug-info, profiling, alias-analysis, capture-tracking, callgraph/cloning/value-mapping, assumption-cache, block-frequency, ObjC ARC, memprof, assignment-tracking, and operand-bundle utilities.
- Relies on `CloneAndPruneFunctionInto`, `SSA`-safe rewrites, `IRBuilder`, and many metadata helpers.

Integration role:
- This is the semantic glue between the inliner decision layer and IR mutation layer.
- It is responsible for making inlining preserve correctness across ABI-sensitive features: personality functions, funclets, `musttail`, `deoptimize`, varargs forwarding, scoped alias metadata, `byval`, `alloc_token`, KCFI-like operand bundles, and contextual profile IDs.

Risks:
- EH handling is the highest-risk area: funclet unwind-token discovery, rewriting call-to-invoke, and nested catch/cleanup legality are subtle and verifier-sensitive.
- Metadata propagation is correctness-critical but easy to regress: memprof stack matching, alias-scope cloning, inline history, debug `inlined-at`, assignment IDs.
- Attribute propagation is intentionally conservative in places; changing it can silently introduce UB/poison or miscompile via over-strong assumptions.
- Tail-call/deopt/lifetime/stackrestore interactions are fragile because they depend on exact placement relative to returns.

Study notes:
- Read in phases: legality checks, cloning/VMap setup, post-clone metadata/attribute repair, EH rewriting, CFG merge.
- Track `FirstNewBlock`, `Returns`, `VMap`, and `ClonedCodeInfo`; they are the state carriers across almost every repair step.
- The file mixes semantic preservation with optimization preservation; separate those mentally when reviewing changes.
- The contextual profiling overload is not just bookkeeping: it remaps imported counter/callsite indices into the caller’s namespace.

## `sources/llvm-project/llvm/lib/Transforms/Utils/InstructionNamer.cpp`
Purpose: utility pass that assigns stable placeholder names to anonymous IR arguments, basic blocks, and non-void instructions, mainly to reduce diff noise.

Important symbols/configuration:
- `nameInstructions(Function&)`: assigns `"arg"`, `"bb"`, and `"i"` names where absent.
- `InstructionNamerPass::run`: new pass manager entry, returns `PreservedAnalyses::all()`.

Dependencies:
- Minimal: `Function`, `BasicBlock`, `Instruction`, pass manager interfaces, and type queries.

Integration role:
- Debugging/analysis aid, not a semantic optimization.
- Useful before textual IR comparisons or tooling that benefits from stable symbolic identifiers.

Risks:
- Names are non-unique source strings; LLVM will uniquify internally, but consumers should not assume exact spelling stability beyond prefix intent.
- Preserving all analyses is reasonable because naming should not affect semantics/CFG, but any analysis depending on symbol names outside standard LLVM assumptions would be external.

Study notes:
- Very small file; most value is understanding when LLVM treats names as cosmetic versus semantic.
- Good example of a pass that mutates IR presentation while preserving behavior.

## `sources/llvm-project/llvm/lib/Transforms/Utils/Instrumentation.cpp`
Purpose: shared helper infrastructure for instrumentation passes, especially module-level “already instrumented” checks and safe entry-block preparation.

Important symbols/configuration:
- Hidden flag `ClIgnoreRedundantInstrumentation`.
- `checkIfAlreadyInstrumented(Module&, StringRef)`: module-flag gate plus warning diagnostic.
- `PrepareToSplitEntryBlock(BasicBlock&, iterator)`: hoists entry-only instructions before a split point.
- `createPrivateGlobalForString`: creates private constant string globals with explicit alignment/optional `unnamed_addr`.
- `getOrCreateFunctionComdat`: attaches/creates per-function COMDAT with format-aware selection kind.
- `setGlobalVariableLargeSection`: marks globals for large code model only on x86-64 ELF medium/large models.

Dependencies:
- IR diagnostics, intrinsics, module/global/comdat APIs, and `Triple` target-format inspection.

Integration role:
- Reused by multiple instrumentation transforms to avoid duplicating target/object-format and entry-block correctness logic.
- `PrepareToSplitEntryBlock` is particularly important before inserting control flow into function entry, where static allocas and `llvm.localescape` must remain.

Risks:
- Entry-block splitting is correctness-sensitive; moving too much or too little can break ABI/runtime expectations.
- Redundant instrumentation policy depends on a module flag string contract across passes.
- COMDAT/large-section helpers are target/object-format specific; extending them incorrectly could alter linkage or codegen behavior.

Study notes:
- This file is small but ABI/toolchain relevant: COMDAT selection and code-model adjustments directly affect object emission.
- `moveBeforeInsertPoint` is a tiny helper but central to preserving required entry-block ordering.

## `sources/llvm-project/llvm/lib/Transforms/Utils/IntegerDivision.cpp`
Purpose: lowers scalar integer `sdiv/udiv/srem/urem` into explicit IR sequences for targets without native integer division support, including “up to 32-bit” and “up to 64-bit” widening modes.

Important symbols/configuration:
- Core generators: `generateSignedDivisionCode`, `generateUnsignedDivisionCode`, `generateSignedRemainderCode`, `generateUnsignedRemainderCode`.
- Public expanders: `expandDivision`, `expandRemainder`, `expandDivisionUpTo32Bits`, `expandDivisionUpTo64Bits`, `expandRemainderUpTo32Bits`, `expandRemainderUpTo64Bits`.
- Uses `freeze` aggressively before arithmetic/branching to control poison/undef propagation.
- Unsigned division expansion builds an explicit CFG using `ctlz` and a bitwise long-division loop.

Dependencies:
- LLVM IRBuilder, integer constants/types, intrinsics (`ctlz`), profile metadata utilities, and `MDBuilder`.

Integration role:
- Acts as a target-independent legalization/expansion helper inside transforms or backends that want IR-level emulation instead of library calls.
- Branch-profile metadata is attached to special-case/loop branches to avoid totally opaque CFGs after expansion.

Risks:
- Division-by-zero and signed-overflow semantics remain those of original IR; reviewers must ensure expansions do not accidentally “sanitize” UB.
- The algorithm is scalar-only and rejects vectors.
- The widening helpers preserve semantics only within stated bitwidth assumptions; they intentionally route smaller types through 32/64-bit operations.
- CFG-heavy unsigned expansion can perturb later analyses and code size.

Study notes:
- The builder insertion-point trick matters: signed lowering first emits an unsigned op, then resets the insertion point so callers can recursively expand that generated `udiv/urem`.
- Good file to study LLVM’s modern poison discipline: `freeze` appears before value-dependent control/data flow.
- The unsigned expansion comments mirror emitted IR closely; easiest path is to follow the named blocks and PHIs.

## `sources/llvm-project/llvm/lib/Transforms/Utils/KCFIHash.cpp`
Purpose: computes 32-bit KCFI type IDs from mangled type strings, with selectable hash algorithm and ABI-compatible default.

Important symbols/configuration:
- `KCFIHashAlgorithm` handling via `parseKCFIHashAlgorithm` and `stringifyKCFIHashAlgorithm`.
- `getKCFITypeID(StringRef, KCFIHashAlgorithm)`: main exported helper.
- Internal hash implementations: deprecated-compatibility `xxHash64` path and 32-bit `FNV-1a`.
- xxHash support routines: `rotl64`, `round`, `mergeRound`, `avalanche`.

Dependencies:
- LLVM support endianness helpers and `llvm_unreachable`.

Integration role:
- ABI/binary-tooling sensitive: the chosen type-ID hash must match producer/consumer expectations for KCFI checks.
- Defaulting to `xxHash64` is explicitly preserved for backward compatibility, then truncated to lower 32 bits.

Risks:
- Any change to default algorithm or byte handling is ABI-breaking for emitted type IDs.
- `parseKCFIHashAlgorithm` silently defaults unknown names to `xxHash64`; callers must validate input elsewhere if strictness is required.
- Lower-32-bit truncation means collision properties are weaker than full 64-bit hash strength.

Study notes:
- This file is intentionally self-contained to keep hashing deterministic and toolchain-local.
- The compatibility comment is the key design constraint: correctness here is “stable reproduction,” not “best modern hash.”

## `sources/llvm-project/llvm/lib/Transforms/Utils/LCSSA.cpp`
Purpose: converts loops into loop-closed SSA form by inserting exit PHIs for values used outside their defining loop.

Important symbols/configuration:
- Public helpers: `formLCSSAForInstructions`, `formLCSSA`, `formLCSSARecursively`.
- Core implementation: `formLCSSAForInstructionsImpl`, `formLCSSAImpl`, `computeBlocksDominatingExits`.
- Legacy PM wrapper: `LCSSAWrapperPass`; new PM entry: `LCSSAPass::run`.
- Stats/flags: `NumLCSSA`, `VerifyLoopLCSSAFlag` and `VerifyLoopLCSSA`.

Dependencies:
- Dominator tree, loop info, scalar evolution, alias-analysis preservation declarations, branch probability, memory SSA, `SSAUpdater`, `PredIteratorCache`, debug-info helpers.

Integration role:
- Foundational normalization pass for many loop transforms.
- Preserves CFG shape while repairing SSA at loop exits, making downstream loop transforms simpler and more uniform.

Risks:
- PHI insertion across disjoint loops and imperfect `LoopSimplify` cases is subtle; the file explicitly post-processes PHIs inserted into other loop headers.
- Token-typed values are intentionally skipped because PHIs cannot carry them; EH-heavy IR can expose these edge cases.
- Debug-value rewriting and unreachable-block poisoning are easy to overlook in refactors.

Study notes:
- The optimization relies on dominance pruning: only blocks dominating exits are scanned, which is an important compile-time design point.
- `SSAUpdater` handles general outside-loop rewrites, but explicit exit-block rewrites are needed because same-block PHI use cases are special.
- Legacy and new PM code both preserve CFG-centric analyses; that reflects the pass’s “SSA shape only” contract.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LibCallsShrinkWrap.cpp`
Purpose: shrink-wraps side-effect-light libcalls whose results are unused but may set `errno`, guarding them with synthesized error-condition branches so the call executes only on exceptional inputs.

Important symbols/configuration:
- Main worker: `LibCallsShrinkWrap` `InstVisitor`.
- Candidate discovery: `checkCandidate`.
- Transformation entry: `perform(CallInst*)`, `shrinkWrapCI`.
- Condition builders: `createCond`, `createOrCond`, `generateOneRangeCond`, `generateTwoRangeCond`, `generateCondForPow`.
- Error-class handlers: `performCallDomainErrorOnly`, `performCallRangeErrorOnly`, `performCallErrors`.
- Stats: `NumWrappedOneCond`, `NumWrappedTwoCond`.

Dependencies:
- `TargetLibraryInfo` for libfunc classification, `DomTreeUpdater`, `IRBuilder`, CFG split utilities, `MDBuilder` for unlikely branch weights, and constant folding for FP constant casting.

Integration role:
- Late scalar optimization that turns partially dead libcalls into cold-path calls.
- Especially useful after inlining/C++ abstraction cleanup, where unused math calls remain only for errno side effects.

Risks:
- Correctness depends on the conservativeness of modeled errno conditions; thresholds are hardcoded and intentionally incomplete.
- Only handles direct known library calls with unused results and FP-ish argument types.
- `pow` support is limited and conservative; unsupported shapes bail out rather than guess.
- Strict FP mode is partially respected by constrained compare creation, so FP semantics changes here need careful review.

Study notes:
- This is a profitability transform wrapped around semantic preservation of errno behavior, not ordinary DCE.
- The CFG edit pattern is straightforward: `SplitBlockAndInsertIfThen`, move original call into the cold block, mark branch unlikely.
- Good file to study LLVM’s libcall modeling boundary: many mathematically possible cases are intentionally skipped unless conditions are easy and safe to synthesize.
