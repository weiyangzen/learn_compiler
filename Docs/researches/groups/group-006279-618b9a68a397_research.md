## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperArtifacts.cpp`
- Purpose: small artifact cleanups for `G_MERGE_VALUES`, recognizing two-lane merges where the high lane is `undef` or zero and replacing them with a cheaper/extending form.
- Important symbols: `CombinerHelper::matchMergeXAndUndef`, `matchMergeXAndZero`; both capture a `BuildFnTy` that rebuilds the result as `G_ANYEXT` or `G_ZEXT`.
- Dependencies/configuration: relies on typed virtual registers via `MachineRegisterInfo`, `GMerge` typed wrappers, `MachineIRBuilder`, and legality gating through `isLegalOrBeforeLegalizer`.
- Integration role: runs inside GlobalISel combine/legalization flow to erase legalization artifacts before or during legalizer-sensitive phases; preserves destination register while changing producer opcode.
- Risks/study notes: code asserts exactly 2 merge sources, so it intentionally only handles the simple low-byte/high-byte pattern; correctness depends on source ordering matching low bits first; `matchMergeXAndZero` assumes constant-zero producer has already been pattern-matched by caller rather than rechecking here.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCasts.cpp`
- Purpose: canonicalizes and simplifies cast chains around `G_SEXT`, `G_ZEXT`, `G_TRUNC`, `G_ANYEXT`, `G_SEXT_INREG`, and some casted aggregates.
- Important symbols: `matchSextOfTrunc`, `matchZextOfTrunc`, `matchNonNegZext`, `matchTruncateOfExt`, `isCastFree`, `matchCastOfSelect`, `matchExtOfExt`, `matchCastOfBuildVector`, `matchNarrowBinop`, `matchCastOfInteger`, `matchRedundantSextInReg`.
- Dependencies/configuration: heavy use of GlobalISel typed wrappers (`GSext`, `GTrunc`, `GExtOp`, `GSelect`, `GBuildVector`, `GBinOp`), `TargetLowering` cost hooks (`isSExtCheaperThanZExt`, free-cast queries), legality checks, and instruction flags (`NoSWrap`, `NoUWrap`, `NonNeg`).
- Integration role: provides combine predicates/builders that collapse redundant cast ladders, sink free casts through `select`/`build_vector`, narrow binops after truncation, and preserve semantic flags when possible.
- Risks/study notes: several transforms require single-use producers to avoid duplicating work; flag propagation is selective and easy to miss (`NonNeg` preserved only on specific `zext` paths); `matchSextOfTrunc` has a width floor of 8 bits, intentionally avoiding `i1`-like cases; `matchRedundantSextInReg` mutates uses through `Observer`, so this file is tightly coupled to change-tracking correctness.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCompares.cpp`
- Purpose: canonicalizes integer and FP compares and constant-folds compares when both operands are constant.
- Important symbols: `constantFoldICmp`, `constantFoldFCmp`, `matchCanonicalizeICmp`, `matchCanonicalizeFCmp`.
- Dependencies/configuration: uses `GIConstant`/`GFConstant` helpers, `CmpInst`/`ICmpInst`/`FCmpInst` predicate utilities, destination-constant legality checks, and `getICmpTrueVal(getTargetLowering(), ...)` for target-correct boolean materialization.
- Integration role: keeps compare IR in canonical “constant on RHS” form and replaces constant/constant compares with target-appropriate boolean constants, simplifying later combines and selection.
- Risks/study notes: only scalar constants are folded here; vector constant compares are intentionally skipped; FP compare rebuild preserves original FP flags in the non-folding canonicalization path; boolean true value is target-dependent, so later code must not assume `1` unless target boolean content guarantees it.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperVectorOps.cpp`
- Purpose: combines vector element extracts/inserts and `G_VSCALE` arithmetic into simpler or more target-friendly forms.
- Important symbols: extract-related matchers (`matchExtractVectorElement`, `...WithDifferentIndices`, `...WithBuildVector`, `...WithBuildVectorTrunc`, `...WithShuffleVector`), `matchInsertVectorElementOOB`, and `matchAddOfVScale` / `matchMulOfVScale` / `matchSubOfVScale` / `matchShlOfVScale`.
- Dependencies/configuration: depends on constant-index discovery helpers (`getIConstantVRegValWithLookThrough`), vector typed wrappers (`GExtractVectorElement`, `GBuildVector`, `GShuffleVector`, `GInsertVectorElement`, `GVScale`), `TargetLowering::aggressivelyPreferBuildVectorSources`, and legality checks for replacement ops/constants.
- Integration role: peels through vector constructors/shuffles when the index is known, folds fixed-vector out-of-bounds accesses to `undef`, and algebraically combines `vscale` expressions into a single `G_VSCALE`.
- Risks/study notes: most profitable folds require single-use producers to avoid worsening code size; out-of-bounds handling is only for fixed vectors; shuffle extraction assumes mask index is valid after constant index lookup and uses negative mask entries to produce `undef`; `matchInsertVectorElementOOB` currently turns OOB insert on fixed vectors into full-vector `undef`, which is aggressive and worth checking against GlobalISel semantics expectations.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GIMatchTableExecutor.cpp`
- Purpose: utility logic for generated match-table execution, especially immediate matching, simple address-shape checks, and safety heuristics for folding/moving instructions.
- Important symbols: `GIMatchTableExecutor::MatcherState`, `isOperandImmEqual`, `isBaseWithConstantOffset`, `isObviouslySafeToFold`.
- Dependencies/configuration: uses `getIConstantVRegValWithLookThrough`, `getIConstantSplatVal`, raw `MachineInstr`/`MachineOperand` inspection, `TargetOpcode::G_PTR_ADD`/`G_CONSTANT`, and `instructionsWithoutDebug` to scan nearby instructions.
- Integration role: shared support layer for matcher-generated code and combine/select machinery that needs cheap semantic predicates without rebuilding full analyses.
- Risks/study notes: `isObviouslySafeToFold` is heuristic, not a full motion proof; same-block simple loads are only considered foldable if non-atomic/non-volatile, have memoperands, and there are at most 20 intervening non-debug instructions with no fold barrier; `isBaseWithConstantOffset` checks only a literal `G_PTR_ADD(base, G_CONSTANT)` shape and does not recurse through copies or more complex address forms.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelChangeObserver.cpp`
- Purpose: implements observer plumbing used to notify GlobalISel clients about instruction/register mutations, plus RAII helpers for temporary installation.
- Important symbols: `GISelChangeObserver::changingAllUsesOfReg`, `finishedChangingAllUsesOfReg`, `RAIIDelegateInstaller`, `RAIIMFObserverInstaller`, `RAIITemporaryObserverInstaller`.
- Dependencies/configuration: depends on `MachineRegisterInfo` use iteration and `MachineFunction` delegate/observer hooks.
- Integration role: infrastructure layer for combines and rewrites that need deterministic pre/post mutation callbacks, especially bulk register replacement where every user must be marked changed.
- Risks/study notes: `changingAllUsesOfReg` snapshots user instructions into `ChangingAllUsesOfReg`, so callers must always pair it with `finishedChangingAllUsesOfReg`; RAII installers assume exclusive ownership over the relevant observer/delegate slot during lifetime, so nesting/order matters.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GISelValueTracking.cpp`
- Purpose: main GlobalISel dataflow/value-reasoning engine for integer known bits, alignment, sign bits, shift ranges, and floating-point class inference, with both legacy and new pass-manager entry points.
- Important symbols: `GISelValueTracking` ctor; integer APIs `computeKnownAlignment`, `getKnownBits`, `computeKnownBitsImpl`, `computeNumSignBits`, `getValidShiftAmountRange`; FP APIs `computeKnownFPClass`, `isKnownNeverNaN`; pass wrappers `GISelValueTrackingAnalysisLegacy`, `GISelValueTrackingAnalysis`, `GISelValueTrackingPrinterPass`.
- Dependencies/configuration: extensive dependence on `MachineRegisterInfo`, `TargetLowering` target hooks (`computeKnownBitsForTargetInstr`, `computeKnownFPClassForTargetInstr`, boolean content, denormal mode, free-form target refinements), `KnownBits`, `KnownFPClass`, `ConstantRange`, GlobalISel pattern matchers, IR metadata/range handling, and LLT/DataLayout semantics. Recursion depth is configurable and defaults to `2` at `-O0`, `6` otherwise in the legacy wrapper.
- Integration role: analysis backbone used by combines and legalization to prove facts about generic machine IR before instruction selection; supports both scalar and vector reasoning, including demanded-elements propagation for fixed/scalable vectors.
- Risks/study notes: this file is correctness-critical and highly recursive; many cases bail out conservatively for scalable vectors, invalid LLTs, unknown demanded elements, or max-depth exhaustion; target hooks are the fallback/default for unhandled opcodes, so target behavior materially changes results; FP-class reasoning incorporates fast-math flags and denormal mode, making silent semantic differences possible if flags are mishandled; study the switch structure by category (integer arithmetic, vector construction, FP ops) rather than linearly.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/GlobalISel.cpp`
- Purpose: central pass-registration entry point for the GlobalISel library.
- Important symbols: `llvm::initializeGlobalISel(PassRegistry &Registry)`.
- Dependencies/configuration: depends only on `llvm/InitializePasses.h` and registers the legacy pass initializers for `IRTranslator`, `Legalizer`, `LoadStoreOpt`, `Localizer`, `RegBankSelect`, `InstructionSelect`, `GISelValueTrackingAnalysisLegacy`, and `GISelCSEAnalysisWrapperPass`.
- Integration role: called during LLVM pass registration startup so GlobalISel-related passes are discoverable/constructible by the pass infrastructure.
- Risks/study notes: this file is intentionally thin; any missing initializer here would show up as pass-registration failure rather than algorithmic miscompile. The ordering is explicit and useful as a high-level map of the GlobalISel pipeline stages exposed by this library.
