## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCFGStackify.cpp`
- Purpose: `WebAssemblyCFGStackify` is a `MachineFunctionPass` that converts arbitrary machine CFGs into WebAssembly-structured control flow by inserting `BLOCK`, `LOOP`, `TRY`, and `TRY_TABLE` begin/end markers, then rewriting branch-like operands from `MachineBasicBlock*` targets into wasm depth immediates.
- Important symbols/configuration: core state is `ScopeTops`, `BeginToEnd`, `EndToBegin`, `TryToEHPad`, `EHPadToTry`, `UnwindDestToTrampoline`, plus helper BBs `AppendixBB`, `CallerTrampolineBB`, and `FakeCallerBB`. The pass depends on `MachineDominatorTree`, `MachineLoopInfo`, and `WebAssemblyExceptionInfo`. EH behavior is gated by `MCAsmInfo::getExceptionHandlingType() == ExceptionHandling::Wasm`, `hasPersonalityFn()`, and global `WebAssembly::WasmUseLegacyEH`.
- Dependencies and mechanics: marker placement uses dominators, loop info, `SortRegionInfo`, and `WebAssemblyFunctionInfo` stackification metadata. `placeBlockMarker`, `placeLoopMarker`, `placeTryMarker`, and `placeTryTableMarker` compute legal insertion points with `getEarliestInsertPos` / `getLatestInsertPos`, preserving local expression trees and existing scope nesting.
- Integration role: this is the structural pass that makes later emission valid for wasm’s label-depth model. After marker placement it optionally repairs EH unwind mismatches, removes redundant legacy-EH instructions, rewrites branch/delegate/rethrow targets to numeric depths, fixes end-of-function block signatures, appends `END_FUNCTION`, and marks `WebAssemblyFunctionInfo` as CFG-stackified.
- EH mismatch handling: `fixCatchUnwindMismatches` and `fixCallUnwindMismatches` wrap affected ranges in nested `try/delegate` or `try_table/end_try_table` scopes. Standard EH uses trampoline BBs plus `catch_all_ref` / `throw_ref`; legacy EH uses `delegate`. Helpers such as `splitEndLoopBB`, `addNestedTryDelegate`, and `addNestedTryTable` exist to keep marker nesting valid after BB splitting.
- Risks: this code mutates CFG and BB layout aggressively, so correctness depends on synchronized maintenance of successor lists, scope maps, BB numbering, and stackified vreg invariants. Legacy-vs-standard EH paths diverge substantially, increasing regression risk. Several correctness assumptions are enforced only by `assert`s in debug builds.
- Study notes: trace `runOnMachineFunction` in order, then focus on `placeTryTableMarker`, `fixCatchUnwindMismatches`, `fixCallUnwindMismatches`, and `rewriteDepthImmediates`. The large comments are unusually valuable here; they encode the intended structured wasm output shape and the rationale for trampoline/delegate insertion.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCleanCodeAfterTrap.cpp`
- Purpose: `WebAssemblyCleanCodeAfterTrap` removes machine instructions that appear after a terminating trap in a basic block, preventing invalid wasm due to code after `unreachable`.
- Important symbols/configuration: it scans each `MachineBasicBlock`, sets `HasTerminator` when it sees an instruction with `MCID::Trap` and `isTerminator()`, collects following instructions into `RemoveMI`, then erases them.
- Dependencies: uses only generic machine IR utilities plus `WebAssembly.h` / `WebAssemblyUtilities.h`; there is no CFG rewrite or target-specific opcode logic beyond the trap property.
- Integration role: this is a late cleanup pass guarding wasm validation after `llvm.trap` lowering to `unreachable`, since wasm rejects instructions after a terminator in a block.
- Risks: the pass assumes “trap terminator implies everything after it is dead”. That is correct for valid machine IR, but any pass that intentionally leaves pseudo/debug constructs after terminators would need to ensure they are excluded or already removed.
- Study notes: the implementation is intentionally narrow and easy to audit; the key detail is that it matches on MCInstrDesc trap metadata, not a specific wasm opcode.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCombine.td`
- Purpose: this TableGen file declares GlobalISel combiner definitions for the WebAssembly target.
- Important symbols/configuration: it includes `llvm/Target/GlobalISel/Combine.td` and defines two empty `GICombiner` records: `WebAssemblyPreLegalizerCombiner` and `WebAssemblyPostLegalizerCombiner`, producing `WebAssemblyPreLegalizerCombinerImpl` and `WebAssemblyPostLegalizerCombinerImpl`.
- Dependencies: depends on GlobalISel’s TableGen combiner infrastructure; no target-specific combine rules are declared in this file.
- Integration role: provides the generated combiner entry points/hooks even when the rule sets are currently empty here, separating pre-legalization and post-legalization combine phases.
- Risks: because the rule lists are empty, behavior depends entirely on any generated/default framework behavior elsewhere; this file alone adds no canonicalization logic.
- Study notes: useful mainly as a build/configuration waypoint. To understand actual combine behavior, look for generated output or other wasm combine rule sources.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugFixup.cpp`
- Purpose: `WebAssemblyDebugFixup` repairs debug info after register stackification by converting `DBG_VALUE` operands that still reference stackified vregs into stack-relative target indices, and by terminating variable locations when stack values are popped.
- Important symbols/configuration: it relies on `WebAssemblyFunctionInfo::isVRegStackified`, target indices like `WebAssembly::TI_OPERAND_STACK`, and emits wasm `DBG_VALUE` pseudos. `setDanglingDebugValuesUndef` converts any remaining register-based debug values to undef at pass end.
- Dependencies: uses `WebAssemblyMachineFunctionInfo`, `WebAssemblySubtarget`, wasm MC target descriptions, and machine instruction building. The pass preserves CFG.
- Integration role: this is a late debug-only repair layer so earlier stackifying passes do not all need to track dynamic wasm value-stack depth for debug operands.
- Mechanics: it models the wasm operand stack with a local `Stack` vector of `{Reg, DebugValue}`. Stackified defs push, stackified uses pop, and when a popped value had an associated `DBG_VALUE`, the pass inserts a `$noreg` `DBG_VALUE` after the consuming instruction to end the variable location.
- Risks: the algorithm asserts that the stack is empty at BB end, so it assumes stackified lifetimes are BB-local in the form seen here. Missed transformations earlier in the pipeline turn into “optimized out” via undef, which is safe but can hide richer debug info loss.
- Study notes: the most important behavior is not just rewriting to stack-relative operands, but also inserting terminating undef `DBG_VALUE`s on pops to preserve variable lifetime semantics.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.cpp`
- Purpose: implements `WebAssemblyDebugValueManager`, a helper for moving, cloning, retargeting, or nullifying `DBG_VALUE` instructions associated with a specific defining `MachineInstr`.
- Important symbols/configuration: constructor discovers same-BB `DBG_VALUE`s for the def’s output register, stopping at the next redef. Core APIs are `sink`, `cloneSink`, `updateReg`, `replaceWithLocal`, and `removeDef`.
- Dependencies: depends on `WebAssemblyMachineFunctionInfo`, wasm target indices (`TI_LOCAL`, `TI_LOCAL_INDIRECT`), generic `MachineInstr` / `MachineRegisterInfo`, and LLVM debug metadata (`DebugVariable`).
- Integration role: shared utility for late wasm lowering passes that move or clone defs, especially when converting stack/register forms to locals; it centralizes debug-info preservation rules instead of duplicating them in every transform.
- Notable logic: `getSinkableDebugValues` filters which debug uses may move with a def. It blocks sinking if intervening `DBG_VALUE`s refer to the same logical `DebugVariable`, except for a narrow scalar-constant equivalence case (`isSameScalarConst`) that supports rematerialized/duplicated constant defs.
- Semantics preservation: `sink` moves the defining instruction, clones eligible debug values at the new site, and sets all original associated `DBG_VALUE`s to undef rather than erasing them, explicitly avoiding impossible variable-state combinations.
- Risks: the helper only handles straightforward same-BB or successor-BB sinking and explicitly does not support `DBG_VALUE_LIST`. Debug correctness relies on subtle ordering constraints and value-equivalence checks; changing rematerialization behavior can easily invalidate these assumptions.
- Study notes: read this together with `WebAssemblyExplicitLocals.cpp`; that pass uses `replaceWithLocal` at definition-removal points, while more movement-heavy transforms can use `sink` / `cloneSink`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyDebugValueManager.h`
- Purpose: declares the wasm-specific debug-value manager used to keep `DBG_VALUE` instructions coherent when a machine def is moved, cloned, renamed, converted to a local, or removed.
- Important symbols/configuration: private state is `Def`, collected `DbgValues`, and `CurrentReg`. Public methods are `sink`, `cloneSink`, `updateReg`, `replaceWithLocal`, and `removeDef`.
- Dependencies: lightweight interface over LLVM machine IR types plus `Register`; implementation detail is in the `.cpp`.
- Integration role: reusable utility object for other wasm backend passes that mutate defs after debug info has already been attached.
- Risks: header notes an explicit limitation: no `DBG_VALUE_LIST` handling, assumed already nullified by `NullifyDebugValueLists`.
- Study notes: the contract is centered on a single defining instruction and its associated debug users, not arbitrary variable tracking.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.cpp`
- Purpose: `WebAssemblyExceptionInfo` is an analysis pass that computes nested exception regions for wasm EH at machine level, centered on EH pad blocks and their dominated catch-region blocks.
- Important symbols/configuration: `runOnMachineFunction` is active only for wasm EH functions with a personality. It requires `MachineDominatorTreeWrapperPass` and `MachineDominanceFrontierWrapperPass`. Main outputs are `BBMap` and `TopLevelExceptions`.
- Dependencies: uses dominator postorder traversal plus machine dominance frontiers to discover exception regions and subexception nesting. It also depends on `WebAssemblyUtilities.h` and target EH configuration from `MCAsmInfo`.
- Integration role: downstream passes such as CFG sorting/stackification need exception nesting analogous to loop nesting so catch regions stay contiguous and structured when emitting wasm `try`/`catch` constructs.
- Mechanics: `recalculate` first creates `WebAssemblyException` objects for EH pads in dominator-tree postorder, calls `discoverAndMapException`, then performs separate passes to fill each exception’s block set and block vector, wires parent/subexception relations, and reverses vectors to restore convenient order.
- Risks: correctness depends on dominance-frontier reasoning over machine CFG and on the assumption that a catch region is “EH pad plus dominated blocks”. Unusual CFG rewrites around EH pads could invalidate or complicate this model.
- Study notes: `discoverAndMapException` is the key routine. The later two “add blocks” passes are not redundant; they exist to populate nested exception membership after parent relations are known.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.h`
- Purpose: declares the exception-region data model (`WebAssemblyException`) and the `WebAssemblyExceptionInfo` machine-function analysis pass.
- Important symbols/configuration: `WebAssemblyException` stores `EHPad`, `ParentException`, nested `SubExceptions`, ordered `Blocks`, and fast-membership `BlockSet`. `WebAssemblyExceptionInfo` maps each BB to its innermost exception via `BBMap` and owns `TopLevelExceptions`.
- Dependencies: uses wasm target headers, `SmallPtrSet`, and machine-function pass infrastructure.
- Integration role: provides a structured exception tree for passes that need nesting/containment queries, especially CFG sorting and stackification.
- API highlights: exception objects expose containment checks for both exceptions and BBs, ordered block traversal, subexception traversal, and depth computation. The analysis exposes `getExceptionFor`, `changeExceptionFor`, `recalculate`, and printing.
- Risks: comments make the semantic model explicit: only the catch part is modeled at this stage, not `try`/`end` markers. Any consumer must not assume begin/end machine instructions already exist.
- Study notes: the header comments are important because they define the abstraction boundary used by later passes: “catch region” structure is computed before structured wasm instructions are inserted.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExplicitLocals.cpp`
- Purpose: `WebAssemblyExplicitLocals` is the late lowering pass that converts any remaining non-stackified virtual registers into explicit wasm locals by inserting `local.get`, `local.set`, `local.tee`, and `drop` instructions.
- Important symbols/configuration: it uses `WebAssemblyFunctionInfo` stackification/local metadata, `WebAssemblyDebugValueManager` for debug updates, and helper mappings from register class to wasm opcodes (`getLocalGetOpcode`, `getLocalSetOpcode`, `getLocalTeeOpcode`, `getDropOpcode`, `typeForRegClass`). `Reg2Local` and `CurLocal` manage local-number assignment.
- Dependencies: depends on stackified-vreg tracking from earlier passes, machine register info, wasm subtarget instruction info, and debug-value management. It preserves CFG and `MachineBlockFrequencyInfo`.
- Integration role: this pass bridges the gap between LLVM machine virtual registers and wasm’s explicit local variable model after register stackification/coloring. It also finalizes `WebAssemblyFunctionInfo` local declarations via `setNumLocals` / `setLocal`.
- Notable mechanics: removes argument pseudos after recording their fixed local IDs; drops dead defs; lowers wasm `TEE_*` pseudos to `LOCAL_TEE_*`; inserts `local.set` after non-stackified defs and `local.get` before non-stackified uses; rewrites inline-asm register operands to local indices; coalesces away `COPY`.
- Debug handling: before deleting argument/tee/original defs, it updates associated debug values to local target indices via `WebAssemblyDebugValueManager`. This is a key integration point with the debug manager utility.
- Risks: correctness depends on `WebAssemblyFunctionInfo` accurately classifying stackified vregs. It also assumes all remaining explicit register operands are stackified by pass end, checked by a debug-only assertion. Late transformations that create unused stackified defs are handled by forcibly unstackifying them first.
- Study notes: read `removeFakeUses`, `findStartOfTree`, and the TEE lowering path closely; they encode wasm-specific stack/value-tree assumptions that are easy to miss.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFastISel.cpp`
- Purpose: implements the WebAssembly-specific `FastISel` backend, selecting a subset of LLVM IR directly to wasm machine instructions without going through SelectionDAG for supported cases.
- Important symbols/configuration: `WebAssemblyFastISel` owns an `Address` helper for folding base+offset+GV/frame-index addressing. Key feature gates are `Subtarget->hasAddr64()`, `hasReferenceTypes()`, `hasExceptionHandling()`, `hasSIMD128()`, and `hasSignExt()`. Generated pattern code is pulled in via `WebAssemblyGenFastISel.inc`.
- Dependencies: uses IR type/data-layout analysis, `FunctionLoweringInfo`, register creation, memory operand construction, and wasm-specific instruction classes/opcodes. It also interacts with `WebAssemblyFunctionInfo` for parameter/result signatures in `fastLowerArguments`.
- Integration role: provides a fast path for common IR patterns: argument lowering, constants/allocas, calls, select, trunc/zext/sext, integer and float compares, bitcasts, loads/stores, conditional branches, returns, and unreachable. Unsupported cases fall back to target-independent or DAG selection.
- Addressing and memory: `computeAddress` recursively folds `bitcast`, pointer/int no-ops, inbounds GEPs, allocas, and some `add`/`sub` forms into wasm load/store operands, while rejecting unsupported address spaces and negative/wrapping offsets.
- Load-folding logic: `tryToFoldLoadIntoMI` recognizes patterns such as sign/zero extension, `and` masks, shift-based sign extension, and copy-to-extend sequences, replacing them with narrower extending loads when legal; this is one of the most target-specific optimization areas in the file.
- ABI-relevant behavior: `fastLowerArguments` emits wasm `ARGUMENT_*` pseudos, rejects varargs/Swift/byval-like cases, and populates wasm param/result types in `WebAssemblyFunctionInfo`. `selectCall` distinguishes direct vs indirect calls and rejects unsupported funcref-based indirect cases in FastISel.
- Risks: type legality is narrow and many cases intentionally return false, so mismatches between fast and fallback selection can be subtle. Address folding is conservative around wrapping arithmetic and special address spaces. Load-folding patterns rely on very specific opcode shapes and single-use assumptions.
- Study notes: start with `getLegalType`, `computeAddress`, `selectCall`, `selectLoad`/`selectStore`, and `tryToFoldLoadIntoMI`. Those define most of the backend-specific policy rather than boilerplate opcode emission.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixBrTableDefaults.cpp`
- Purpose: `WebAssemblyFixBrTableDefaults` removes redundant range-check scaffolding around `br_table` and fixes wasm64 index-width issues by rewriting pseudo `BR_TABLE_I64` uses to proper 32-bit form.
- Important symbols/configuration: `fixBrTableIndex` handles wasm64-specific `BR_TABLE_I64` by either stripping an unnecessary `I64_EXTEND_U_I32` or inserting `I32_WRAP_I64`, then changing the opcode to `BR_TABLE_I32`. `fixBrTableDefault` installs the real default target and splices the jump-table block into its header.
- Dependencies: uses machine CFG/branch analysis from target instr info, register-def lookups from `MachineRegisterInfo`, and `WebAssemblySubtarget::hasAddr64()`.
- Integration role: SelectionDAG emits range checks because many targets need them for jump tables; this pass exploits wasm `br_table`’s explicit default target to eliminate that control-flow overhead and canonicalize the final machine CFG.
- CFG rewriting: after finding the guard/header predecessor, it removes header branches, splices the `br_table` instructions into the header block, updates successor lists/PHIs, and erases the now-empty intermediate block. It renumbers blocks if anything changed.
- Risks: optimization only fires for a specific recognizable range-check shape (`GT_U_I32` feeding the branch). Anything more complex is left untouched. The pass assumes a single predecessor for the jump-table block and relies on `analyzeBranch` succeeding.
- Study notes: there are two distinct concerns in one file: semantic default-target repair and wasm64 operand-width repair. Keep them separate when reading.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixFunctionBitcasts.cpp`
- Purpose: `FixFunctionBitcasts` is a `ModulePass` that rewrites mismatched function-type bitcasts into wrapper functions so wasm’s stricter caller/callee signature matching is preserved.
- Important symbols/configuration: `findUses` recursively follows bitcasts and `GlobalAlias` users to collect call sites whose `CallBase` function type differs from the callee’s real type. `createWrapper` synthesizes a private wrapper or, for impossible mismatches, an `unreachable` wrapper.
- Dependencies: operates at LLVM IR level using `IRBuilder`, `FunctionType`, `CallBase`, `BitCastOperator`, `GlobalAlias`, `DataLayout`, and `CastInst::isBitOrNoopPointerCastable`.
- Integration role: this is an ABI-correctness repair pass before codegen. It handles common “sloppy” LLVM-level function bitcast idioms by dropping extra args, filling missing args with `poison`, dropping unused returns, synthesizing poison returns, or inserting no-op pointer/int-like casts where legal.
- Special handling: if the module has a `main` whose type is not the standard `(i32, ptr)->i32` form but matches the pass’s `shouldFixMainFunction` rule, it fabricates a call to force wrapper creation, then renames the wrapper to `main` and the original to `__original_main`.
- Failure mode policy: when parameter/return mismatches cannot be represented safely for wasm, especially non-castable scalar mismatches, it emits a wrapper containing only `unreachable` instead of producing an invalid module or hard compile-time failure.
- Risks: comments explicitly note incomplete coverage; it only catches cases visible through the def-use chain from the function value. Struct-typed mismatches are treated conservatively because wasm-level equivalence is unknown here.
- Study notes: `createWrapper` is the key routine. Pay attention to the “wrapper not needed” fast path versus the “invalid wrapper with unreachable” path; they represent very different semantic judgments.
