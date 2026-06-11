## `sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.cpp`
Core container logic for the reducible testcase, covering both plain IR (`Module`) and MIR (`MachineModuleInfo`). Major symbols are `ReducerWorkItem::{print,verify,isReduced,clone,writeOutput,readBitcode,writeBitcode}`, `parseReducerWorkItem`, MIR cloning helpers (`cloneMF`, `cloneFrameInfo`, `cloneMemOperands`, `cloneJumpTableInfo`), and the IR/MIR complexity scorers used to measure reduction progress. It depends heavily on LLVM IR, bitcode, pass-manager, MIR parser/printer, and target initialization APIs; integration-wise it is the bridge between file parsing, temporary file emission, verifier gating, and delta-pass cloning. Main risks are incomplete MIR cloning support guarded by `report_fatal_error`, shared `Module` reuse during MIR reductions, and heuristics in complexity scoring that are not semantic size metrics; good study targets are the unsupported MIR properties/TODOs and how ThinLTO metadata is preserved on bitcode round-trips.

## `sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.h`
Public data model for a reducible work item: shared IR module, optional `BitcodeLTOInfo`, optional MIR state, plus APIs for verification, cloning, serialization, and complexity scoring. `isMIR()` is the key mode switch used by callers, and `getComplexityScore()` routes to IR vs MIR metrics. Integration role is simple but central: almost every delta pass and the `TestRunner` accept a `ReducerWorkItem &`. Risk is that members are largely public and mode is represented implicitly by `MMI != nullptr`, so invariants are convention-based rather than strongly encoded.

## `sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.cpp`
Executes the user-supplied interestingness test and writes the current best reduction. `run()` builds argv as `[test, test-args..., candidate-file]` and uses `sys::ExecuteAndWait`; `writeOutput()` serializes the current `ReducerWorkItem` to the chosen output format. Dependencies are LLVM process/file APIs plus `ReducerWorkItem`; integration-wise this is the only layer that talks to the external test command. Main risks are `exit(1)` on execution or output failures, and the convention that test success means exit status `0`, which is inverted into `return !Result`.

## `sources/llvm-project/llvm/tools/llvm-reduce/TestRunner.h`
Holds immutable test command setup and mutable ownership of the current best `ReducerWorkItem`. Key fields are `Program`, `TM`, `InputIsBitcode`, and `EmitBitcode`; `getTargetMachine()` matters because MIR cloning/reduction requires target-specific state. Integration role is orchestration glue between `llvm-reduce.cpp`, `ReducerWorkItem`, and `runDeltaPass`. Study note: this class is stateful and reduction replaces `Program` in place via `setProgram`.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.cpp`
Implements the generic delta-debugging loop used by all specialized passes. Important pieces are chunk splitting (`increaseGranularity`), candidate evaluation (`CheckChunk`), parallel bitcode-based chunk processing (`ProcessChunkFromSerializedBitcode`), and `runDeltaPass`, which counts reduction opportunities, verifies invariants, and iteratively removes uninteresting chunks. It depends on `Oracle`, `ReducerWorkItem::clone()/writeBitcode()/readBitcode()`, `TestRunner`, LLVM threading, and verifier APIs; integration-wise every delta pass supplies only a reducer callback and description. Key risks are heavy reliance on stable `Oracle::shouldKeep()` call counts, coarse-grained invalid-reduction skipping, and partial parallel short-circuiting that still waits for all queued tasks.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.h`
Defines the generic reduction vocabulary: `Chunk`, `DenseMapInfo<Chunk>`, `Oracle`, `ReductionFunc`, and `runDeltaPass`. `Oracle::shouldKeep()` is the critical sequencing API; its index-based design means every specialized reducer must enumerate opportunities in a deterministic order during both counting and mutation. Integration role is foundational across all `deltas/*` files. Main study point is the invariant that “counting mode” and “mutation mode” must visit the exact same opportunities.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.cpp`
Implements two global-symbol reductions: alias deletion and ifunc lowering. `reduceAliasesDeltaPass` rewrites alias uses to the aliasee before erasing; `reduceIFuncsDeltaPass` collects removable `GlobalIFunc`s and lowers their users via `lowerGlobalIFuncUsersAsGlobalCtor`. Dependencies are LLVM global-value APIs and `ModuleUtils`; integration role is a specialized reducer for symbol indirection. Risk is semantic change around initialization/runtime resolution, especially for ifunc lowering.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAliases.h`
Declares the alias and ifunc delta passes. Integration is straightforward: included by pass registration code elsewhere. Study note: the file groups both alias and ifunc reductions under one header because they act on related symbol constructs.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.cpp`
Reduces function parameters by cloning functions with fewer arguments and rewriting direct `CallInst` callsites. Key helpers are `callingConvRequiresArgument`, `replaceFunctionCalls`, `shouldRemoveArguments`, and `allFuncUsersRewritable`; the pass deletes instructions that directly use removed arguments, maps removed args to defaults in `CloneFunction`, then replaces the old function. Dependencies include IR cloning, intrinsic/calling-convention rules, and `Utils::getDefaultValue`. Risks are deliberate refusal to handle non-`CallInst` callsites, ABI/calling-convention sensitivity, and potentially aggressive deletion of argument-using instructions.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceArguments.h`
Declares the argument-removal delta pass. Integration-wise it exposes one reducer callback for pass registration. Study note: behavior is more invasive than simple operand substitution because it mutates function signatures and callsites together.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAttributes.cpp`
Walks globals, functions, and calls to remove selected attributes while preserving combinations needed for validity. The `AttributeRemapper` visitor reconstructs `AttributeList`s and handles special cases like `NoInline`/`OptimizeNone`, `StrictFP`, and `Convergent` with controlled convergence intrinsics present. Dependencies are LLVM attribute APIs, `InstVisitor`, and intrinsics lookup; integration role is a fine-grained reducer aligned with IR complexity scoring. Risk centers on subtle semantic/verification coupling for attributes, especially convergence and FP constraints.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceAttributes.h`
Declares the attribute-reduction pass. It serves as the public entry point for the visitor-based implementation in the `.cpp`. Study note: attribute reduction is intentionally conservative for certain correctness-sensitive attributes.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceBasicBlocks.cpp`
Reduces CFG structure by deleting non-entry blocks, rewriting branch/switch terminators, and optionally removing unreachable blocks. Important helpers are `replaceBranchTerminator`, `removeUninterestingBBsFromSwitch`, `reduceBasicBlocksDeltaPass`, and `reduceUnreachableBasicBlocksDeltaPass`; it uses `simpleSimplifyCFG` after structural edits. Dependencies include CFG traversal, terminator classes, and local simplification utilities. Risks are numerous verifier edge cases around EH pads, `catchswitch`, indirect branches, and the explicit choice to skip functions already containing unreachable blocks in the main basic-block pass.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceBasicBlocks.h`
Declares reducers for normal and unreachable basic-block elimination. Integration role is pass registration surface only. Study note: the two passes intentionally separate “structural reduction” from “dead block cleanup” because their opportunity counts differ.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDIMetadata.cpp`
Specialized debug-info metadata reducer that traverses attached `DINode` graphs and selectively removes tuple operands. `identifyUninterestingMDNodes` collects reachable debug metadata, finds `MDTuple` operands attached to `DINode`s, and rebuilds tuples without unkept debug-info operands. Dependencies are debug metadata classes and operand graph traversal; integration role is narrower than generic metadata stripping because it targets debug-info internals. Risk: only specific tuple-shaped relationships are handled, so reduction coverage is partial.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDIMetadata.h`
Declares the debug-info metadata reduction pass. It acts as the public hook for the tuple-pruning implementation. Study note: this pass is metadata-graph aware, unlike the more brute-force generic metadata reducers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDbgRecords.cpp`
Removes `DbgRecord`/`DbgVariableRecord` attachments stored on instructions rather than as standalone dbg intrinsics. The pass simply walks every instruction and erases records selected for removal via `make_early_inc_range`. Dependencies are `DebugProgramInstruction` and IR block/function iteration; integration role is to keep debug-info reduction working after LLVM’s move away from dbg intrinsics. Risk is low structurally, but semantics of source-level variable tracking are intentionally discarded.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDbgRecords.h`
Declares the debug-record reducer. Integration is minimal. Study note: this is a modern debug-info companion to older metadata/intrinsic-oriented reductions.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDistinctMetadata.cpp`
Targets unnamed distinct metadata nodes reachable from named metadata. `reduceNodes` BFS-marks distinct operands for replacement with a temporary tuple, and `cleanUpTemporaries` later compacts those tuples by removing temporary placeholders from distinct `MDTuple`s. Dependencies are metadata node mutation APIs and BFS containers; integration role is distinct from generic metadata stripping because uniqueness/distinctness requires careful operand replacement. Risk: only metadata reachable from named metadata is considered, and temporary-node cleanup assumes tuple-shaped structures.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceDistinctMetadata.h`
Declares the distinct-metadata reduction pass. It exists mainly as a public pass hook. Study note: this pass is about structural graph cleanup, not simply deleting named metadata entries.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctionBodies.cpp`
Provides lighter-weight function reductions than full deletion. `reduceFunctionBodiesDeltaPass` drops bodies of removable defined functions but keeps declarations; `reduceFunctionDataDeltaPass` strips personality, prefix, and prologue data when apparently unnecessary. Dependencies include `Utils::hasAliasUse` and EH instruction checks. Risk: body deletion still mutates linkage/comdat state, and personality stripping is guarded only by local EH-shape inspection.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctionBodies.h`
Declares the body/data reduction passes for functions. Integration role is to expose “declaration-preserving” reductions separately from full function deletion. Study note: these are useful when external references must remain valid.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctions.cpp`
Implements full function removal. It batches removable functions into `FuncsToRemove`, removes them from `llvm.used`-style lists, drops references first, then RAUWs remaining uses to default values before erasing. Dependencies are `Utils::hasAliasUse`, `removeFromUsedLists`, and cloning utilities. Risk: deletion intentionally skips aliased functions and most live intrinsics, but remaining semantic fallout is broad by design.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceFunctions.h`
Declares the full function-removal pass. It is the public reducer entry point. Study note: compare with `ReduceFunctionBodies` to understand declaration-preserving vs symbol-removing strategies.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalObjects.cpp`
Reduces `GlobalObject` properties rather than deleting the objects. It strips section names, alignment, and comdat on globals/functions if present. Dependencies are only `GlobalObject`/`GlobalVariable`/`Function` property APIs; integration role is attribute/specifier minimization. Risk is mostly ABI/object-file oriented: section/comdat/alignment changes can affect linkage and codegen even when IR remains valid.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalObjects.h`
Declares the global-object property reduction pass. Integration is a single reducer symbol. Study note: this complements `ReduceGlobalValues`, which strips other linkage/visibility properties.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalValues.cpp`
Normalizes `GlobalValue` linkage/specifier state toward simpler defaults. It can clear explicit `dso_local`, non-default visibility, unnamed address, DLL storage class, thread-local storage, non-external linkage, plus some `GlobalVariable`-specific flags like `externally_initialized` and code model. Dependencies are `GlobalValue` APIs; integration role is broad symbol-ABI simplification. Risk: `dso_local` and linkage adjustments interact subtly, which is why the code explicitly re-evaluates implicit DSO-local behavior after mutation.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalValues.h`
Declares the global-value attribute/specifier reducer. Integration is straightforward. Study note: the pass trends toward externally visible defaults, not toward deletion.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVarInitializers.cpp`
Drops initializers from removable global variables and converts them to external declarations, also clearing comdat. Dependencies are basic `GlobalVariable`/`GlobalValue` setters. Integration role is “keep the symbol, remove the data payload.” Risk is ABI/semantic: externalizing formerly defined globals can change program behavior drastically, but that is acceptable for interestingness-preserving reduction.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVarInitializers.h`
Declares the global-initializer reduction pass. It is a narrow public API wrapper for the `.cpp` behavior. Study note: use this when the symbol must remain but data definition can disappear.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVars.cpp`
Implements full global-variable deletion except for `llvm.used` and `llvm.compiler.used`, which are always retained here. It computes keep/remove sets, updates used lists, RAUWs users to default values, and erases removable globals. Dependencies are `Utils::getDefaultValue` and `removeFromUsedLists`. Risk is that external metadata/list references must be kept consistent; this file handles the standard used lists explicitly.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceGlobalVars.h`
Declares the global-variable deletion pass. Integration role is a single reducer hook. Study note: special globals are excluded here and handled separately by `ReduceSpecialGlobals`.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.cpp`
MIR-only pass family that strips references back to IR. It can null out `MachineMemOperand` value pointers when they point at IR `Value`s, clear `MachineBasicBlock` IR basic-block associations, and clear `MachineFrameInfo` object-allocation names. Dependencies are MIR frame/object/memoperand APIs plus `MachineModuleInfo`; integration role is to reduce hybrid IR/MIR coupling. Risk is intentionally partial reduction: pseudo source values are preserved, and comments note missing support for other reference kinds.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceIRReferences.h`
Declares three MIR reducers for instruction-, block-, and function-level IR backreferences. Integration is as MIR pass entry points. Study note: these passes only make sense when `ReducerWorkItem::isMIR()` is true.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInlineCallSites.cpp`
Attempts to simplify by inlining selected calls. Important configuration is `-reduce-callsite-inline-threshold`; helpers `hasOnlyOneCallUse`, `inlineWillReduceComplexity`, and `reduceCallSites` gate inlining based on size and use-count heuristics before calling `InlineFunctionImpl`. Dependencies are LLVM inliner utilities and call graph semantics. Risks are deliberate: inlining can trigger simplifications beyond the single local change, and the heuristics are complexity-oriented rather than strictly size-preserving.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInlineCallSites.h`
Declares the callsite-inlining reducer. Integration is direct. Study note: this pass reduces by structural transformation rather than deletion.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlags.cpp`
IR instruction flag simplifier aligned with the IR complexity score. It strips no-wrap/exact/nonneg/disjoint/same-sign/GEP nowrap/fast-math flags one by one under Oracle control. Dependencies are instruction subclasses and operator helpers; integration role is a fine-grained pass that mirrors what `computeIRComplexityScoreImpl` counts. Risk is low verifier-wise but high semantic-wise, especially for optimization assumptions.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlags.h`
Declares the IR instruction-flag reduction pass. It is the public hook for the flag-stripping implementation. Study note: keeping it in sync with complexity scoring is explicitly called out in the `.cpp`.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlagsMIR.cpp`
MIR counterpart to IR flag stripping. It simply clears `MachineInstr` flags wholesale when selected. Dependencies are MIR instruction iteration and `MachineModuleInfo`; integration role is a coarse MIR simplifier. Risk: flags are not reduced individually, so useful distinctions may disappear abruptly.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionFlagsMIR.h`
Declares the MIR instruction-flag reducer. Integration is minimal. Study note: this pass is intentionally coarse compared to the IR variant.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructions.cpp`
Deletes non-terminator IR instructions inside function bodies, replacing uses with poison/default values first. `shouldAlwaysKeep` preserves EH pads, token-typed instructions, and Swift error values to avoid obvious verifier failures. Dependencies are `Utils::getDefaultValue`, `PoisonValue`, and instruction iteration. Main risk is semantic invalidation despite verifier validity; the pass is intentionally aggressive.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructions.h`
Declares the IR instruction-deletion pass. Integration role is a single reducer symbol. Study note: header comment is slightly stale about “arguments”; the implementation is clearly instruction-focused.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.cpp`
Deletes MIR instructions while repairing SSA uses enough to keep MIR verifiable. Core logic is `extractInstrFromFunction`: mark deletable non-terminator/non-frame-setup-destroy instructions, redirect uses of removed virtual-register defs to dominating prior defs or synthesize `IMPLICIT_DEF`/`G_IMPLICIT_DEF` in the entry block, then erase the instructions. Dependencies include `MachineDominatorTree`, `MachineRegisterInfo`, and target instruction info. Risks are correctness/quality of synthesized replacements and dominance-based heuristics, but this is one of the more sophisticated MIR reducers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructionsMIR.h`
Declares the MIR instruction-deletion reducer. It exists as the public pass entry point. Study note: unlike many IR passes, this one contains substantial repair logic because MIR SSA invariants are stricter.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInvokes.cpp`
Turns selected `invoke` terminators into plain `call`s via `changeToCall`. It only runs on functions with a personality function and leaves dead EH blocks for later cleanup. Dependencies are LLVM EH instruction APIs and local transforms. Risk is explicit in the comment: CFG debris is likely left behind, so this pass relies on later unreachable/basic-block cleanup to finish the job.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInvokes.h`
Declares the invoke-to-call reducer. Integration is minimal. Study note: it is a targeted EH simplifier rather than a general CFG cleanup pass.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMemoryOperations.cpp`
Reduces memory-operation semantics in three ways: clear volatility, relax atomic sync scopes to `System`, and relax atomic orderings toward non-atomic/monotonic. It walks instructions and edits `LoadInst`, `StoreInst`, `AtomicRMWInst`, `AtomicCmpXchgInst`, `FenceInst`, and `MemIntrinsic`. Dependencies are IR memory/atomic instruction classes. Main risk is major semantic weakening; verifier safety is mostly preserved because the pass edits within legal API ranges.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMemoryOperations.h`
Declares the volatility, sync-scope, and ordering reducers. Integration role is three distinct pass entry points. Study note: these are value-preserving in shape but not in memory-model semantics.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMetadata.cpp`
Generic metadata reducer for named metadata and metadata attachments on globals/functions/instructions. It exposes `-aggressive-named-md-reduction`, preserves `llvm.dbg.cu` when populated, and preserves `DILocation` on dbg intrinsics via `shouldKeepDebugIntrinsicMetadata`; otherwise it drops selected named nodes and metadata attachments. Dependencies are metadata APIs, remarking only simple list-like named metadata as safe for operand-level reduction. Risk is broad semantic loss, and aggressive named metadata reduction can ignore metadata-specific structure.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMetadata.h`
Declares generic metadata reduction and named-metadata operand reduction. Integration is as two separate reducers. Study note: this is the blunt instrument compared with the debug-info- and distinct-metadata-specific passes.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceModuleData.cpp`
Strips module-level identifier strings: module identifier, source filename, and inline asm blob. Dependencies are only `Module` setters/getters. Integration role is a simple pass for non-IR-structural noise. Risk is low verifier-wise; the notable TODO is that module inline asm is removed all at once rather than incrementally.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceModuleData.h`
Declares the module-data reducer. Integration is straightforward. Study note: this pass mostly removes presentation/build-context data.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOpcodes.cpp`
Replaces certain instructions/calls/intrinsics with operators likely to codegen more simply. Important helpers are `reduceIntrinsic`, `tryReplaceCallWithLoadStore`, `tryReplaceCallWithOperator`, and `reduceInstruction`; examples include div/rem to mul, add/sub to or, several AMDGPU intrinsics to simpler equivalents, and generic calls to loads/stores if their signature shape matches. Dependencies are IRBuilder, intrinsic declarations, and type/argument heuristics. Risk is high semantic drift and target-specific assumptions, but the pass explicitly aims at “simpler codegen” rather than equivalence.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOpcodes.h`
Declares the opcode-replacement reducer. Integration is simple. Study note: this pass is heuristic and target-aware, unlike many purely structural reducers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandBundles.cpp`
Reduces operand bundles on `CallBase` users by rebuilding calls with only selected bundles. `OperandBundleRemapper` enumerates removable bundle indexes, preserving tags like `convergencectrl` via `shouldKeepBundleTag`; `maybeRewriteCallWithDifferentBundles` clones the call with a filtered bundle list. Dependencies are `InstVisitor`, `CallBase::Create`, and operand-bundle APIs. Risk is correctness around special bundle semantics, which is why convergence-control bundles are never stripped here.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandBundles.h`
Declares the operand-bundle reducer. Integration is a single reducer entry. Study note: it rewrites calls rather than mutating bundle lists in place.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperands.cpp`
Implements constant-style operand simplifications to `1`, `0`, `NaN`, or poison/target-none depending on operand type. Shared helper `extractOperandsFromModule` handles PHIs and normal operands; `shouldReduceOperand` blocks unsafe categories like labels, metadata, GEP operands, callees, and lifetime intrinsic operands. Dependencies are IR constants, pattern matching, and type inspection. Risk is semantic aggression plus special-case exclusions that are incomplete by the authors’ own TODOs.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperands.h`
Declares the four operand-reduction passes. Integration is as separate reducers with identical calling convention. Study note: these are local substitution passes, not CFG/signature changers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsSkip.cpp`
More advanced operand reduction that replaces an operand with a “more reduced” referenced value or earlier argument/definition rather than a fixed constant. Core ideas are `collectReferencedValues`, `classifyReductivePower`, and `opportunities`, which enumerate candidate replacements in a stable order compatible with `Oracle` counting. Dependencies include `DominatorTree`, operator traversal, and set/vector ordering. Risk is complexity: correctness depends on deterministic candidate ordering and the partial ordering used by `IsMoreReduced`.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsSkip.h`
Declares the skip-style operand reducer. Integration is minimal. Study note: this pass is tightly coupled to Oracle-count invariants because each candidate counts as a separate opportunity.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsToArgs.cpp`
Transforms selected instruction operands into new function parameters by cloning functions with expanded signatures, substituting uses in the clone, and rewriting direct callsites. Important helpers are `canReduceUse`, `replaceFunctionCalls`, and `substituteOperandWithArgument`; it also tries to translate equivalent instruction metadata into parameter attributes. Dependencies include cloning utilities, operand bundle preservation, and `Utils::getDefaultValue`. Risks are ABI breakage, intentionally ignored indirect/mismatched call complexities, and broad signature churn across the module.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsToArgs.h`
Declares the operand-to-argument reducer. Integration role is a single pass entry. Study note: this is one of the most invasive IR-shape transforms in the set.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterDefs.cpp`
MIR pass that removes virtual-register defs from instructions, sometimes replacing them with `IMPLICIT_DEF`/`G_IMPLICIT_DEF` or deleting duplicate/unused def operands. It tracks kept vs deleted defs per instruction and handles required vs optional operands differently. Dependencies are MIR register APIs and `TargetInstrInfo`. Risks are instruction-shape sensitivity and the need to preserve mandatory operand counts; the code explicitly uses descriptor metadata to avoid illegal operand removal.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterDefs.h`
Declares the MIR register-def reduction pass. Integration is minimal. Study note: this is def-focused; register-use reduction is split into a separate pass.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterMasks.cpp`
Simplifies custom MIR register masks by clearing preserved-register bits under Oracle control. It ignores predefined target masks from `TargetRegisterInfo::getRegMasks()` and rewrites only custom allocated masks. Dependencies are MIR operand/mask allocation APIs and target register info. Risk is MIR validity/semantic subtlety around calling-convention clobber sets, but the implementation avoids mutating named constant masks.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterMasks.h`
Declares the MIR register-mask reducer. Integration is just a public pass symbol. Study note: only custom regmasks are reducible here.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterUses.cpp`
MIR pass that removes or undef-marks register uses. It skips generic pre-isel opcodes, preserves reserved physical registers, and removes optional implicit operands entirely when possible; otherwise it marks required operands `undef`. Dependencies are `MachineRegisterInfo` and instruction descriptor metadata. Risk: generic instructions reject undef operands, which is why those opcodes are excluded up front.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterUses.h`
Declares the MIR register-use reducer. Integration is minimal. Study note: together with register-def reduction, this lets llvm-reduce strip both producers and consumers of MIR virtual-register state.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSinkDefsToUses.cpp`
Reorders IR by sinking definitions toward their uses when dominance permits. `sinkDefsToUsesInFunction` scans blocks backward, skips position-sensitive instructions (`alloca`, `phi`, EH pads, terminators), and moves a def just before a use if all other users are dominated by that use. Dependencies are `DominatorTree` and `moveBeforePreserving`. Risk is mainly around subtle motion legality beyond dominance; the pass uses conservative filters but is still movement-based rather than deletion-based.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSinkDefsToUses.h`
Declares the def-sinking reducer. Integration is simple. Study note: this pass tries to create later reduction opportunities by tightening use-def locality.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSpecialGlobals.cpp`
Deletes special intrinsic globals `llvm.used` and `llvm.compiler.used` outright when selected. It RAUWs uses to default values and erases the globals. Dependencies are only `Utils::getDefaultValue` and module global lookup. Risk is obvious: these globals affect symbol retention and linker behavior, so this is a semantics-heavy but structurally simple reduction.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceSpecialGlobals.h`
Declares the special-global reducer. Integration role is a dedicated pass entry separate from ordinary global deletion. Study note: this separation avoids hard-coding these globals into generic global reducers only.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceTargetFeaturesAttr.cpp`
Reduces comma-separated entries inside the `"target-features"` function attribute. It parses the string by commas, keeps selected fragments, then either rewrites or removes the attribute entirely. Dependencies are `StringRef::split`, `ListSeparator`, and function attribute APIs. Risk: the file explicitly notes this is syntactic rather than semantic feature parsing, so implied/overridden feature interactions are ignored.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceTargetFeaturesAttr.h`
Declares the target-features attribute reducer. Integration is minimal. Study note: feature strings are treated as list items, not subtarget semantics.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceUsingSimplifyCFG.cpp`
Runs CFG simplification as a reduction primitive and provides branch-forcing passes. `reduceUsingSimplifyCFGDeltaPass` runs `simplifyCFG` on selected blocks; `reduceConditionalsTrue/FalseDeltaPass` force conditional branches to constants then call `simpleSimplifyCFG`; `reduceUnconditionalBranchDeltaPass` replaces unconditional branches with returns and simplifies. Dependencies are `TargetTransformInfo`, local CFG utilities, and `Utils::simpleSimplifyCFG`. Risks are structural aggressiveness and the fact that simplification may perform more cleanup than the single selected edge edit suggests.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceUsingSimplifyCFG.h`
Declares SimplifyCFG-based reducers and branch-forcing variants. Integration is as four separate pass entries. Study note: these are hybrid transformation/cleanup passes rather than pure deletion.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceValuesToReturn.cpp`
Rewrites functions to return an argument or instruction value earlier, sometimes changing the function return type and mutating callsites to match. Major logic is `rewriteFuncWithReturnType`, `canReplaceFuncUsers`, `shouldForwardValueToReturn`, and the two passes for arguments vs instructions. Dependencies are function/type mutation, callsite rewriting, CFG simplification, and attribute compatibility checks. Risks are very high: signature changes, return-attribute stripping, multi-function caller mutation, and only partial handling of mismatched call types.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceValuesToReturn.h`
Declares the argument-to-return and instruction-to-return reducers. Integration is straightforward. Study note: these are among the most semantically disruptive but often high-payoff reducers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceVirtualRegisters.cpp`
MIR simplifier for virtual-register allocation hints. It iterates virtual regs and clears simple allocation hints when selected. Dependencies are `MachineRegisterInfo` and `MachineModuleInfo`; integration role is a lightweight MIR metadata reduction aligned with MIR complexity scoring. Risk is low structurally, limited mostly to lost target allocation preferences.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceVirtualRegisters.h`
Declares the virtual-register hint reducer. Integration is minimal. Study note: this is a pure metadata/preferences pass, not a structural MIR transform.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/RunIRPasses.cpp`
Lets llvm-reduce invoke an arbitrary textual IR pass pipeline as a reduction step. Config is `-ir-passes`, defaulting to a small optimization pipeline; `PassInstrumentationCallbacks` are used so optional passes only run when `!O.shouldKeep()`. Dependencies are the new pass manager and pipeline parser. Risk is that reduction behavior now depends on pass semantics and optional-pass instrumentation, making opportunity counting less intuitive than explicit reducers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/RunIRPasses.h`
Declares the “run arbitrary IR pipeline” reducer. Integration is simple. Study note: this is the most extensible reducer surface because the actual transform set comes from CLI configuration.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/SimplifyInstructions.cpp`
Applies LLVM’s `simplifyInstruction` opportunistically and replaces instructions with the simplification result. It depends on `InstructionSimplify` and the module `DataLayout`. Integration role is a low-level algebraic/canonical cleanup pass. Risk is low compared with many others because it uses established simplifier semantics, but it still changes structure based on Oracle selections.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/SimplifyInstructions.h`
Declares the instruction-simplification reducer. Integration is minimal. Study note: this is a canonicalization pass rather than a bespoke reducer.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/StripDebugInfo.cpp`
Whole-module debug-info stripper. It checks for named metadata starting with `llvm.dbg.` and, if selected, calls `StripDebugInfo(Program)`. Dependencies are LLVM debug-info utilities. Risk is all-or-nothing loss of debug info; compared with other debug passes, this is the bluntest option.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/StripDebugInfo.h`
Declares the whole-module debug-info stripping pass. Integration is minimal. Study note: usefully contrasted with `ReduceDIMetadata`, `ReduceDbgRecords`, and generic metadata reduction.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Utils.cpp`
Shared helpers for reducers. `Verbose` is a global CLI flag; `getDefaultValue` chooses null/poison/`ConstantTargetNone` defaults based on type; `hasAliasUse` detects alias/ifunc users; `simpleSimplifyCFG` folds terminators, optionally merges blocks, and manually prunes unreachable blocks without invoking transforms that would aggressively exploit UB. Dependencies are IR constants, alias classes, CFG/local transform utilities. Risk/study note: `simpleSimplifyCFG` is intentionally conservative about UB-driven cleanup, which explains why many reducers call it instead of stronger canonicalizers.

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Utils.h`
Declares the shared reducer utilities and global `Verbose` option. Integration is broad across almost every delta pass. Study note: `getDefaultValue` is central to many “delete but keep verifier happy” transforms.

## `sources/llvm-project/llvm/tools/llvm-reduce/llvm-reduce.cpp`
CLI entry point for the tool. It defines options for input mode, test command, output mode, pass iteration count, debug-environment preservation, and output replacement; `main` parses args, detects IR vs MIR, parses the input into a `ReducerWorkItem`, builds a `TestRunner`, checks initial interestingness, then calls `runDeltaPasses` from `DeltaManager` and writes the final output. Dependencies include command-line support, bitcode/codegen flag registration, and environment setup; integration-wise this is the only top-level executable driver. Main risks are many `exit`/error-return paths and the fact that interestingness is always checked on a temporary reserialized copy, not the raw original text.

## `sources/llvm-project/llvm/tools/llvm-remarkutil/CMakeLists.txt`
Build manifest for `llvm-remarkutil`. It links the `Demangle`, `Remarks`, and `Support` LLVM components and registers the tool sources with `add_llvm_tool`. Integration role is purely build-system wiring; study note: the source list shows the tool is a subcommand-oriented multi-feature utility rather than a single-purpose executable.

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkConvert.cpp`
Implements two subcommands for remark format conversion: `yaml2bitstream` and `bitstream2yaml`. Important pieces are the per-subcommand `InputFormat`/`OutputFormat`, YAML parsing into `Remark` objects with `StringTable` population, serializer creation, and `CommandRegistration`. Dependencies are remark parser/serializer helpers and common CLI macros from `RemarkUtilHelpers.h`. Risk is low; the main correctness points are end-of-file error handling and ownership of the bitstream string table during reserialization.

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkCount.cpp`
Provides CSV-style counting subcommands for specific remark schemas: `instruction-count` and `annotation-count`. It parses remarks in a chosen format, filters by remark name (`InstructionCount` or `AnnotationSummary` with a matching `type` arg), optionally requires debug locations, and writes count summaries. Dependencies are remark helpers/registry plus subcommand CLI macros. Risk is schema rigidity: the code asserts expected keys like `NumInstructions`/`count`, so malformed or format-changed remarks would fail assumptions.

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkCounter.cpp`
Generic remark counting backend for the `count` subcommand. It defines CLI for counting by remark existence vs numeric arguments, grouping by total/source/function/function+loc, argument-key matching (exact or regex), then parses remarks through a filter pipeline and feeds either `RemarkCounter` or `ArgumentCounter`. Dependencies include `RemarkCounter.h`, filter machinery from `RemarkUtilHelpers.h`, and remark parser creation. Risks are mostly input/schema related: only integer-valued arguments are counted, group-by modes needing debug loc silently skip remarks without location, and regex-based argument discovery is a pre-pass over the whole buffer.

## `sources/llvm-project/llvm/tools/llvm-remarkutil/RemarkCounter.h`
Declares the reusable counting abstractions for remarkutil. Core types are `CountBy`, `GroupBy`, base `Counter`, and concrete `ArgumentCounter`/`RemarkCounter`, with `groupByToStr` defining CSV header labels. Integration role is the shared model behind `RemarkCounter.cpp`; dependencies include map/vector containers, filters, and remark definitions. Study notes: `ArgumentCounter` first discovers the full argument-key domain before counting, and `PER_FUNCTION_WITH_DEBUG_LOC` groups by `"source:function"` string rather than a structured key.
