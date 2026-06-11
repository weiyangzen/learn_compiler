## `sources/llvm-project/llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp`
Purpose: Implements LLVM’s metadata-driven Type-Based Alias Analysis (TBAA), including legacy scalar TBAA and newer struct-path, size-aware TBAA, and exposes both new-pass-manager and legacy wrapper-pass entry points.

Important symbols/configuration:
- `EnableTBAA`: hidden `cl::opt<bool>` kill switch for the whole analysis.
- `isNewFormatTypeNode`, `isStructPathTBAA`: format detection helpers that decide how metadata operands are interpreted.
- `TBAANodeImpl`, `TBAAStructTagNodeImpl`, `TBAAStructTypeNode`: wrappers over `MDNode` layouts; they centralize parent traversal, immutability bits, field lookup, offsets, and new-format size handling.
- `TypeBasedAAResult::{alias, aliasErrno, getModRefInfoMask, getMemoryEffects, getModRefInfo, Aliases, shouldUseTBAA}`: main AA surface used by LLVM AA queries.
- `matchAccessTags`, `mayBeAccessToSubobjectOf`, `getLeastCommonType`, `createAccessTag`: core struct-path matching logic and generic-tag synthesis.
- `AAMDNodes::{merge, concat, shiftTBAA, shiftTBAAStruct, extendToTBAA, adjustForAccess}`: metadata-composition helpers used when memory accesses are transformed.

Dependencies:
- LLVM AA interfaces: `AliasAnalysis.h`, `MemoryLocation.h`.
- IR metadata/model types: `Metadata.h`, `Constants.h`, `DataLayout.h`, `LLVMContext.h`, `Module.h`.
- Pass plumbing: `InitializePasses.h`, `Pass.h`.
- `SetVector` is used to detect cycles while walking TBAA parent chains.

Integration role:
- Supplies one AA component in LLVM’s alias pipeline; other passes use its `NoAlias` / `NoModRef` answers to enable memory optimization.
- Bridges function-level AA queries with instruction metadata (`!tbaa`, `llvm.errno.tbaa`).
- Supports both pass managers via `TypeBasedAA::run` and `TypeBasedAAWrapperPass`.

Risks:
- Metadata shape is trusted heavily; invalid or cyclic graphs trigger `report_fatal_error` or assertions.
- Old/new format coexistence complicates correctness; branches like `shiftTBAA` explicitly admit incomplete behavior for shifted struct-path metadata.
- `createAccessTag` uses `UINT64_MAX` as synthetic size for generic new-format tags, noted by a TODO as potentially imprecise.
- Conservative fallback is common: missing tags, different roots, sanitizer mode, or disabled flag all degrade precision.

Study notes:
- The key semantic split is scalar “ancestor aliases descendant” vs struct-path “walk field DAG by offset and compare access paths”.
- Immutability metadata feeds both mod/ref masking and `MemoryEffects::none()`.
- `AAMDNodes::adjustForAccess` is important for understanding how transformed loads/stores retain or collapse TBAA information after slicing.

## `sources/llvm-project/llvm/lib/Analysis/TypeMetadataUtils.cpp`
Purpose: Utility code for devirtualization and type metadata handling, especially around `llvm.type.test`, `llvm.type.checked.load`, and vtable slot discovery.

Important symbols/configuration:
- `findCallsAtConstantOffset`: recursively follows uses of a function pointer candidate, collecting dominated indirect call sites at a known offset.
- `findLoadCallsAtConstantOffset`: traces from a vptr through bitcasts, loads, constant-index GEPs, and `llvm.load_relative`.
- `findDevirtualizableCallsForTypeTest`: gathers `llvm.assume` users of a type test, then searches for dominated virtual calls reachable from the tested pointer.
- `findDevirtualizableCallsForTypeCheckedLoad`: unpacks `{ptr,pred}`-style intrinsic results, classifies uses, and discovers call sites from the loaded pointer.
- `getPointerAtOffset`: recursively interprets constant initializers and some relative-pointer encodings to recover a pointer stored at a byte offset.
- `getFunctionAtVTableOffset`: resolves a vtable slot to a `Function` or aliased `Function`.
- `replaceRelativePointerUsersWithZero`: rewrites relative-pointer constant-expression users to zero, presumably to neutralize slot contents.

Dependencies:
- IR instruction hierarchy: `Instructions.h`, `IntrinsicInst.h`.
- Dominance reasoning: `DominatorTree`.
- Module `DataLayout` for GEP and aggregate offset computation.
- Constant forms including `DSOLocalEquivalent`, `ConstantExpr`, structs, arrays, aliases.

Integration role:
- Feeds devirtualization and whole-program type metadata consumers with concrete call-site and vtable-slot facts.
- Connects type test / checked-load intrinsics to actual indirect-call uses under dominance constraints.
- Provides low-level constant-initializer decoding needed by metadata-driven virtual dispatch optimization.

Risks:
- Only constant offsets are handled; non-constant checked-load offsets mark `HasNonCallUses` and stop precision.
- Dominance filtering is essential to avoid mis-associating shared vptr uses after inlining or ICP; mistakes here would be unsound.
- `getPointerAtOffset` supports only a narrow relative-pointer expression subset (`PtrToInt`, `Trunc`, `Sub`, GEP stripping); unsupported encodings return `nullptr`.
- `replaceRelativePointerUserWithZero` is intentionally pattern-specific and silently skips unmatched users.

Study notes:
- The devirtualization search is use-driven, not CFG-search-driven: it walks SSA users from the tested/loaded pointer outward.
- `TopLevelGlobal` is a safety anchor for relative-pointer decoding so subtraction operands must point back into the same global.
- Loaded pointer extraction from `type_checked_load` depends on `extractvalue` index `0`, predicate on index `1`.

## `sources/llvm-project/llvm/lib/Analysis/UniformityAnalysis.cpp`
Purpose: Specializes the generic uniformity framework for SSA IR values/instructions and wires it into LLVM’s analysis/pass infrastructure.

Important symbols/configuration:
- `GenericUniformityAnalysisImpl<SSAContext>` specializations define SSA-specific behavior:
  - `hasDivergentDefs`, `markDefsDivergent`
  - `pushUsers(Value/Instruction)`
  - `printDivergentArgs`
  - `initialize`
  - `usesValueFromCycle`
  - `propagateTemporalDivergence`
  - `isDivergentUse`
  - `isCustomUniform`
- `initialize` seeds uniformity/divergence from `TargetTransformInfo::getValueUniformity`, including `AlwaysUniform`, `NeverUniform`, `Custom`, and `Default`.
- `UniformityInfoAnalysis::run`: new-PM entry; bails out early if target reports no branch divergence.
- `UniformityInfoPrinterPass`: prints computed results.
- `UniformityInfoWrapperPass`: legacy PM wrapper, with required analyses declared via `INITIALIZE_PASS_*`.

Dependencies:
- Generic engine: `GenericUniformityImpl.h`.
- Control/data-flow context: `DominatorTree`, `CycleAnalysis`, `InstIterator`.
- Target semantics: `TargetTransformInfo`, especially `hasBranchDivergence`, `getValueUniformity`, and `isUniform`.

Integration role:
- Converts target-specific divergence rules into a reusable function analysis result (`UniformityInfo`) for later vectorization/GPU-style control-flow reasoning.
- Uses cycle info to model temporal divergence, not just plain SSA def-use divergence.
- Available under both pass managers.

Risks:
- Correctness depends heavily on `TTI`; wrong target hooks will misclassify divergence.
- `pushUsers(const Instruction&)` skips terminators and assumes non-`AlwaysUniform` status, so upstream invariants matter.
- Temporal divergence propagation relies on cycle membership; unusual loop/cycle structure could be subtle.
- Early exit when `hasBranchDivergence` is false means the whole analysis becomes empty, by design.

Study notes:
- Uniform values are tracked by set membership; “never uniform” values are treated as divergent by omission plus worklist seeding.
- Arguments cannot enter the instruction worklist, so their divergence is propagated manually after initialization.
- `Custom` uniformity is optimistic first (`UniformValues.insert`) and later validated through `TTI->isUniform` with per-operand divergence bits.

## `sources/llvm-project/llvm/lib/Analysis/ValueLattice.cpp`
Purpose: Implements comparison, intersection, and printing for `ValueLatticeElement`, LLVM’s compact representation of value facts such as unknown, undef, constant, not-constant, constant-range, and overdefined.

Important symbols/configuration:
- `ValueLatticeElement::getCompare`: tries to fold a comparison between two lattice elements into a boolean constant.
- `hasSingleValue`: helper treating both literal constants and single-element constant ranges as exact values.
- `ValueLatticeElement::intersect`: combines two fact sets about the same SSA value at one program point.
- `operator<<`: textual dump format for debugging/printing lattice states.

Dependencies:
- `ConstantFolding.h` for exact constant compare folding.
- `Instructions.h` for `CmpInst` / `ICmpInst`.
- `ConstantRange` APIs are used via `ValueLatticeElement` methods.

Integration role:
- Provides the core transfer/meet-like helper behavior needed by lattice-based analyses such as LVI and interprocedural solvers.
- Supplies human-readable diagnostics for debugging analysis state.

Risks:
- `intersect` is explicitly not guaranteed to produce the most precise valid result.
- Contradictory facts from unreachable paths are tolerated with a valid-but-not-ideal fallback instead of a canonical contradiction state.
- `getCompare` returns `nullptr` for many cases, including all undef-involved comparisons, preserving conservatism over precision.

Study notes:
- Equality comparisons have a targeted optimization for `notconstant<C>` versus `constant<C>`.
- Integer constants are normalized conceptually through single-element `ConstantRange`, which is why range logic can answer some comparisons without literal constants.
- `intersect` here is for same-location fact combination, not CFG-path merge; the comment explicitly distinguishes it from `mergeIn`.

## `sources/llvm-project/llvm/lib/Analysis/ValueLatticeUtils.cpp`
Purpose: Small policy helpers deciding whether interprocedural value lattice tracking is safe for function arguments, returns, and globals.

Important symbols/configuration:
- `canTrackArgumentsInterprocedurally(Function *F)`: requires local linkage and no address taken.
- `canTrackReturnsInterprocedurally(Function *F)`: requires exact definition and not `naked`.
- `canTrackGlobalVariableInterprocedurally(GlobalVariable *GV)`: requires mutable local global with definitive initializer and only simple non-volatile load/store users of the global’s value type.

Dependencies:
- `GlobalVariable.h`, `Instructions.h`.
- Function/global properties from LLVM IR linkage/attribute APIs.

Integration role:
- Acts as a safety filter for cross-function lattice propagation so higher-level analyses only track entities whose uses are sufficiently closed and well-behaved.

Risks:
- Global-variable eligibility is intentionally narrow; any unsupported user shape disables tracking.
- Type equality checks for load/store operands are strict and may reject otherwise analyzable cases involving casts or aggregates.
- No attempt is made to reason about volatile, address escapes, or indirect uses beyond simple user inspection.

Study notes:
- The checks are syntactic and cheap, not proof-heavy.
- For globals, stores of the global itself are explicitly rejected to avoid self-referential/escape cases.
- This file is mostly about soundness boundaries rather than propagation mechanics.
