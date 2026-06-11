## `sources/llvm-project/llvm/include/llvm/IR/PatternMatch.h`

Purpose: header-only matcher DSL for LLVM IR trees. It gives optimizers and analyses a concise way to recognize IR idioms, bind operands, and normalize multiple spellings of the same semantics.

Important symbols/configuration:
- Core entry points are `match(V, P)` and `match_fn(P)`.
- Matcher families cover value kinds (`m_Value`, `m_Constant`, `m_Instruction`), constants/predicates (`m_APInt`, `m_Zero`, `m_Power2`, `m_NaN`), opcode-specific nodes (`m_Add`, `m_FNeg`, `m_ICmp`, `m_Select`, `m_GEP`), casts (`m_ZExt`, `m_SExtLike`, `m_PtrToIntSameSize`), control flow (`m_Br`, `m_UnconditionalBr`), intrinsics (`m_Intrinsic`, `m_FAbs`, `m_Ctlz`), and higher-level idioms (`m_SMax`, `m_LogicalAnd`, `m_UAddWithOverflow`, `m_SelectLike`, `m_Signum`).
- Commutative variants (`m_c_*`) preserve stable evaluation order while retrying swapped operands.
- Fast-math and nowrap/exact filters are explicit wrappers such as `m_AllowReassoc`, `m_Exact`, `m_NSWAdd`, `m_NUWTrunc`.
- Vector/splat handling is built into many constant matchers, often with poison-policy variants like `AllowPoison`/`ForbidPoison`.

Dependencies:
- Heavy use of LLVM IR class hierarchy: `Value`, `Instruction`, `Constant*`, `CmpInst`, `IntrinsicInst`, `Operator`, `DataLayout`, `FastMathFlags`.
- Relies on helper combinators from `llvm/Support/PatternMatchHelpers.h` and RTTI utilities like `dyn_cast`, `isa`, `cast`.

Integration role:
- This is a foundational utility for InstCombine-like canonicalization, peephole transforms, and IR analyses that need structural pattern recognition without manual opcode/type ladders.
- Because it is templated and inline, it is designed for pervasive inclusion and zero/low overhead matching in hot optimization code.

Risks:
- Semantic matching is intentionally broader than textual equivalence: e.g. `m_FNeg` also accepts `fsub -0.0, X`; `m_SelectLike` accepts `zext/sext` forms; logical matchers accept select-based poison-blocking forms. Transforms must understand the semantic, not just syntactic, contract.
- Poison/undef policy differs across helpers. Several matchers explicitly allow poison in vector splats; using the wrong variant can change legality.
- Some helpers only support fixed vectors or constants and say so in comments; scalable-vector and non-constant splat cases are often excluded.
- Stable evaluation order matters when binding values; `m_Specific(X)` vs `m_Deferred(X)` is an easy footgun.

Study notes:
- Read this as a taxonomy: primitive binders/combinators first, then constants, operators, idiom recognizers.
- Pay attention to comments documenting semantic equivalences and poison behavior; they are part of the API.
- For LLVM pass research, focus on idiom-level helpers (`m_MaxOrMin`, `m_UAddWithOverflow`, `m_LogicalOp`, intrinsic matchers), since these are the ones most likely to drive transforms.

## `sources/llvm-project/llvm/include/llvm/IR/PredIteratorCache.h`

Purpose: tiny caching wrapper for repeated predecessor-list queries on `BasicBlock`s.

Important symbols/configuration:
- `PredIteratorCache::get(BasicBlock *BB)` memoizes `predecessors(BB)` into an `ArrayRef<BasicBlock *>`.
- Storage uses `DenseMap<BasicBlock *, ArrayRef<BasicBlock *>>` plus a `BumpPtrAllocator`.
- `size(BB)` is a thin wrapper over `get(BB).size()`.
- `clear()` invalidates all cached arrays and resets allocator state.

Dependencies:
- CFG utilities via `llvm/IR/CFG.h`.
- `SmallVector`, `ArrayRef`, `DenseMap`, `BumpPtrAllocator`.

Integration role:
- Useful in analyses/transforms that repeatedly ask for predecessors of the same blocks and want to avoid re-walking CFG links.

Risks:
- Cache is purely structural and has no CFG invalidation tracking. Any CFG mutation after caching makes entries stale until `clear()` is called.
- Returned `ArrayRef` points into allocator-owned memory; it is only valid until `clear()` or destruction.

Study notes:
- This is intentionally minimal: no selective invalidation, no reverse mapping, no thread-safety.
- The design trades accuracy after CFG edits for very cheap repeated lookups in read-mostly passes.

## `sources/llvm-project/llvm/include/llvm/IR/PrintPasses.h`

Purpose: declarations for LLVM’s IR-printing control layer around pass execution.

Important symbols/configuration:
- `enum class ChangePrinter` encodes printing/diff modes: none, verbose/quiet text, diff variants, and CFG dot output variants.
- Global CLI configuration entry is `extern cl::opt<ChangePrinter> PrintChanged`.
- Query APIs split between coarse and fine-grained checks: `shouldPrintBeforeSomePass`, `shouldPrintBeforePass`, `shouldPrintBeforeAll`, and matching `After*` variants.
- Filtering/introspection helpers: `printBeforePasses`, `printAfterPasses`, `isPassInPrintList`, `isFilterPassesEmpty`, `isFunctionInPrintList`.
- File/diff utilities: `prepareTempFiles`, `cleanUpTempFiles`, `doSystemDiff`.

Dependencies:
- Command-line support via `llvm/Support/CommandLine.h`.
- String APIs via `StringRef`; temp-file helpers use `SmallVector`, `ArrayRef`, `std::error_code`.

Integration role:
- Central interface used by pass managers or print instrumentation to decide when and how to emit IR snapshots.
- `doSystemDiff` indicates integration with external diff tooling rather than a purely in-process diff engine.

Risks:
- This header is declaration-only; actual policy and CLI semantics live elsewhere.
- External diff/temp-file workflow implies platform/tooling sensitivity and failure modes expressed via `std::error_code` or returned strings.
- Pass names are string-based (`PassID`/`PassName`), so correctness depends on naming consistency.

Study notes:
- Treat this as the public contract for print instrumentation rather than the implementation.
- The interesting split is between pass filtering, function filtering, and change presentation mode.

## `sources/llvm-project/llvm/include/llvm/IR/ProfDataUtils.h`

Purpose: utility surface for reading, validating, constructing, scaling, and preserving profiling metadata attached to IR instructions and functions.

Important symbols/configuration:
- `MDProfLabels` centralizes metadata label strings such as `BranchWeights`, `ValueProfile`, and `FunctionEntryCount`.
- Global knob `ProfcheckDisableMetadataFixes` affects behavior of some helpers, notably arithmetic in `getDisjunctionWeights` and gating in `applyProfMetadataIfEnabled`.
- Core query/extraction APIs: `hasProfMD`, `isBranchWeightMD`, `hasBranchWeightMD`, `hasValidBranchWeightMD`, `getBranchWeightMDNode`, `extractBranchWeights`, `extractProfTotalWeight`.
- Mutation APIs: `setBranchWeights`, `setFittedBranchWeights`, `scaleProfData`, `setExplicitlyUnknownBranchWeights`, `setExplicitlyUnknownFunctionEntryCount`.
- Weight normalization helpers: `fitWeights`, `downscaleWeights`, `calculateCountScale`, `scaleBranchCount`.
- Loop-profile hook: exported `LLVMLoopEstimatedTripCount` metadata key.
- Conditional metadata application helper: `applyProfMetadataIfEnabled(Value *V, function_ref<void(Instruction *)>)`.

Dependencies:
- IR metadata classes (`Metadata`, `MDNode`, `Instruction`, `Function`, `Value`).
- `CommandLine` for the global profiling knob.
- `SmallVector`, `ArrayRef`, `function_ref`, type traits.

Integration role:
- This is a shared utility layer for profile-preserving transforms and passes that need to move branch weights correctly or mark profile information as explicitly unknown instead of silently dropping it.
- It bridges raw metadata representation and pass-level intent.

Risks:
- Metadata validity is semantic, not just presence; this header explicitly distinguishes “has branch weights” from “has valid branch weights”.
- Several APIs mutate profile metadata and can change optimization behavior if used incorrectly.
- “Explicitly unknown” metadata is intentionally diagnostic/preservation-oriented; overusing it could mask pass bugs if added by default.
- Some helpers downscale 64-bit counts to 32-bit weights, so precision loss is expected.

Study notes:
- The most important conceptual distinction is among absent profile data, valid concrete weights, and explicitly unknown weights.
- `getDisjunctionWeights` documents the probability model for combining `b1 || b2`; it is a useful example of how this utility layer encodes profile algebra.
- `applyProfMetadataIfEnabled` is the policy-safe entry point for passes that should respect the profiling-disable knob.

## `sources/llvm-project/llvm/include/llvm/IR/ProfileSummary.h`

Purpose: data structure describing aggregate profile statistics and percentile cutoffs for instrumentation or sample profiles.

Important symbols/configuration:
- `ProfileSummaryEntry` stores `(Cutoff, MinCount, NumCounts)` for one percentile bucket.
- `ProfileSummary::Kind` distinguishes `PSK_Instr`, `PSK_CSInstr`, and `PSK_Sample`.
- Main stored aggregates: `TotalCount`, `MaxCount`, `MaxInternalCount`, `MaxFunctionCount`, `NumCounts`, `NumFunctions`.
- Partial-profile state is explicit via `Partial` and `PartialProfileRatio`.
- Export/import boundary: `getMD(LLVMContext&, ...)` and static `getFromMD(Metadata *MD)`.
- Presentation helpers: `printSummary` and `printDetailedSummary`.
- `Scale = 1000000` suggests percentage-like fields are encoded in fixed-point millionths.

Dependencies:
- Metadata/LLVMContext interfaces are forward-declared here; implementation is elsewhere.
- Uses STL `vector` for `SummaryEntryVector`.

Integration role:
- This is the in-memory representation behind profile summary metadata attached to modules and used by profile-guided heuristics.
- It provides a serialization boundary to IR metadata and a printable summary form for diagnostics.

Risks:
- `PartialProfileRatio` is only meaningful when `Partial` is true; `setPartialProfileRatio` asserts that invariant.
- This header exposes getters and metadata conversion but not validation rules; correctness depends on producer/consumer agreement in implementation.
- The summary semantics depend on `Kind`; counts mean different things for instrumentation vs sample profiles.

Study notes:
- The core model is percentile-to-threshold mapping rather than raw histograms.
- For downstream users, the most important fields are profile kind, aggregate maxima, and detailed summary entries.

## `sources/llvm-project/llvm/include/llvm/IR/PseudoProbe.h`

Purpose: declarations and inline helpers for pseudo-probe metadata/discriminator encoding in IR, including extraction and distribution-factor updates.

Important symbols/configuration:
- Metadata key: `PseudoProbeDescMetadataName = "llvm.pseudo_probe_desc"`.
- Enums define reserved IDs, probe kinds (`Block`, `IndirectCall`, `DirectCall`), and attribute bits (`Sentinel`, `HasDiscriminator`).
- `PseudoProbeDwarfDiscriminator` packs probe payload into a 32-bit discriminator layout and extracts index/type/attributes/factor/base discriminator.
- Distribution constants differ by context:
  - `PseudoProbeFullDistributionFactor` is saturated `uint64_t` for block probes.
  - `PseudoProbeDwarfDiscriminator::FullDistributionFactor = 100` for callsites.
- `PseudoProbeDescriptor` holds `(FunctionGUID, FunctionHash)`.
- `PseudoProbe` materializes decoded probe data including float `Factor`.
- External APIs: `extractProbe(const Instruction&)` and `setProbeDistributionFactor(Instruction&, float)`.

Dependencies:
- Only forward-declares `Instruction`; most logic here is local bit packing and standard library types.

Integration role:
- This is the IR-facing contract for pseudo probes used to connect code locations, inlining/splitting, and profile attribution via encoded discriminators and attached metadata.

Risks:
- Bit packing is strict: assertions constrain index/type/flags/factor ranges.
- Comments describe reserved bits and DWARF compatibility behavior; consumers must preserve those conventions exactly.
- The representation mixes integer saturation and float interpretation of distribution factors, so conversion correctness matters.

Study notes:
- The key idea is dual use of DWARF discriminator space for probe payload, with an optional embedded base discriminator for compatibility.
- `Sentinel` probes are placeholders for split-function entry addresses, so not every probe represents ordinary executable behavior.

## `sources/llvm-project/llvm/include/llvm/IR/ReplaceConstant.h`

Purpose: declaration for converting constant-expression users, and optionally the constants themselves, into instruction form.

Important symbols/configuration:
- Sole API: `convertUsersOfConstantsToInstructions(ArrayRef<Constant *> Consts, Function *RestrictToFunc = nullptr, bool RemoveDeadConstants = true, bool IncludeSelf = false)`.
- `RestrictToFunc` limits rewriting to one function’s scope.
- `RemoveDeadConstants` controls post-pass cleanup of dead constants.
- `IncludeSelf` extends conversion from users to the passed constants themselves.

Dependencies:
- Only forward declarations here: `ArrayRef`, `Constant`, `Function`.

Integration role:
- This utility is important when later passes require instruction form instead of `ConstantExpr`, or when constant expressions need to be legalized before mutation/analysis.

Risks:
- Rewriting constants into instructions can change placement and ownership constraints; the header makes scope restriction explicit because module-wide rewriting is potentially invasive.
- Skipping dead-constant cleanup may leave now-unreachable constant graphs behind.
- This is declaration-only; exact rewrite strategy and edge-case handling are in the implementation.

Study notes:
- The interesting design choice is surgical scope control: per-constant set, optional per-function restriction, optional self-conversion.
- In LLVM, constant-expression elimination is often a preparatory legalization step rather than a standalone optimization.

## `sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcalls.h`

Purpose: target-aware interface for identifying, enabling, naming, and typing runtime libcalls that LLVM may emit.

Important symbols/configuration:
- TableGen-generated enums `RTLIB::Libcall` and `RTLIB::LibcallImpl` come from `RuntimeLibcalls.inc`.
- Iteration helpers `libcalls()` and `libcall_impls()` expose enum ranges.
- `RTLIB::LibcallImplBitset` tracks available implementations for a module.
- Main stateful object is `RTLIB::RuntimeLibcallsInfo`, which can be built from a `Triple` plus ABI/runtime knobs or from a `Module`.
- Availability and lookup APIs:
  - `isAvailable`, `setAvailable`, `getNumAvailableLibcallImpls`
  - `lookupLibcallImplName`
  - `getSupportedLibcallImpl`
  - `getLibcallImplName`
  - `getLibcallFromImpl`
- ABI/lowering details:
  - per-impl calling convention via `setLibcallImplCallingConv` / `getLibcallImplCallingConv`
  - `getFunctionTy(...)` returns `FunctionType*` plus `AttributeList`
  - `hasVectorMaskArgument` flags masked-vector signatures.
- Internal platform policy helpers cover Darwin feature availability, AEABI detection, AAPCS ABI, `sincos`, `exp10`, memset patterns, etc.

Dependencies:
- IR and pass-manager headers (`Module`, `FunctionType`, `AttributeList`, `PreservedAnalyses`).
- Target and ABI configuration types: `Triple`, `ExceptionHandling`, `FloatABI`, `EABI`, `VectorLibrary`, `CallingConv`.
- Uses generated tables for names and implementation mappings.

Integration role:
- This is the central contract between generic IR/codegen lowering and target-specific runtime support.
- It decides which abstract operations can lower to which concrete runtime symbol names under the active target/ABI environment.

Risks:
- Function-name recognition and availability are separate concerns: a name may be known globally but unsupported for the current module.
- Multiple `LibcallImpl`s may share a name while differing semantically by target context; callers must not treat name lookup alone as enough.
- Signature completeness is not guaranteed; `getFunctionTy` may return `nullptr` for the function type when information is incomplete.
- Generated tables and target policy helpers make this layer sensitive to TableGen data consistency and target-version feature checks.

Study notes:
- The conceptual split between abstract `Libcall` and concrete `LibcallImpl` is the core design.
- Availability is module/target-dependent, but name tables are global and generated.
- Read this header as analysis/lowering metadata, not as the actual emission logic.
