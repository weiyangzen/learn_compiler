## `sources/llvm-project/llvm/lib/SandboxIR/Constant.cpp`
- Purpose: implements SandboxIR wrappers/factories for LLVM constants and global-value-like constants, preserving `Context`-owned identity via `getOrCreateConstant()` / `getValue()`.
- Important symbols: `ConstantInt`, `ConstantFP`, `ConstantArray`, `ConstantStruct`, `ConstantVector`, `ConstantAggregateZero`, `ConstantPointerNull`, `UndefValue`, `PoisonValue`, `GlobalVariable`, `GlobalIFunc`, `GlobalAlias`, `NoCFIValue`, `ConstantPtrAuth`, `BlockAddress`, `DSOLocalEquivalent`.
- Dependencies: heavily delegates to LLVM constant factory APIs and type classes; all wrapper recovery goes through `Context`, with mutation tracking through `Ctx.getTracker().emplaceIfTracking<...>()`.
- Integration role: this is the bridge between immutable LLVM constants/global objects and SandboxIR’s cached object graph; it also exposes tracked mutators for globals/aliases so undo/redo machinery can observe ABI-relevant state changes.
- Risks: many paths rely on exact `cast<>` type matches; several accessors use `getValue()` instead of `getOrCreateConstant()`, so callers may need the referenced value to already be materialized in `Context`; global mutators must stay paired with tracker hooks or revert support breaks.
- Study notes: watch the split between type-based constructors (`Type *Ty`) and context-based constructors (`Context &Ctx`), and the explicit `GlobalWithNodeAPI` template instantiations that connect LLVM node iteration APIs back to SandboxIR wrappers.

## `sources/llvm-project/llvm/lib/SandboxIR/Context.cpp`
- Purpose: central interning/cache layer that maps `llvm::Value` and `llvm::Module` objects to SandboxIR wrappers, plus factory entry points for creating SandboxIR instructions, blocks, functions, and modules.
- Important symbols: `detachLLVMValue`, `detach`, `registerValue`, `getOrCreateValueInternal`, `getOrCreateArgument`, `getOrCreateConstant`, `createBasicBlock`, `createFunction`, `createModule`, callback registration/unregistration APIs.
- Dependencies: includes SandboxIR `Function`, `Instruction`, `Module`; uses LLVM RTTI (`dyn_cast`, `cast`) and a large opcode/value-ID dispatcher to choose concrete wrapper subclasses.
- Integration role: this file is the root of object identity, lazy materialization, module population, and instruction lifecycle callbacks; every other SandboxIR wrapper assumes `Context` owns canonical wrapper instances.
- Risks: the huge switch tables must stay synchronized with LLVM opcode/value additions or wrappers fall back to `OpaqueInst` / generic `Constant`; `BasicBlock` creation is intentionally special-cased and can return `nullptr` if misused; `clear()` currently drops all cached objects, including globals/constants, despite the TODO noting that this is suboptimal.
- Study notes: `registerValue()` is where newly created instructions trigger tracking and create callbacks; `createFunction()` explicitly replaces an existing declaration wrapper by detaching it before building the full body.

## `sources/llvm-project/llvm/lib/SandboxIR/Function.cpp`
- Purpose: implements a small amount of function-specific behavior on top of the generic `GlobalObject`/`Value` wrapper.
- Important symbols: `Function::getFunctionType`, `Function::setAlignment`, debug-only `dumpNameAndArgs` and `dumpOS`.
- Dependencies: depends on `Context` type interning and LLVM `Function` APIs; mutation tracking uses `GenericSetter`.
- Integration role: gives SandboxIR consumers typed access to function signatures and tracked alignment changes, while debug dumping renders the current SandboxIR view of arguments and blocks.
- Risks: debug dumping prints `NULL` when arguments or basic blocks were not materialized in `Context`, so dumps can reveal partial-context situations rather than full IR state.
- Study notes: this file is intentionally thin; most function behavior is implemented elsewhere through `Context`, `Module`, `BasicBlock`, and instruction wrappers.

## `sources/llvm-project/llvm/lib/SandboxIR/Instruction.cpp`
- Purpose: implements the core SandboxIR instruction API: placement, traversal, erasure/movement, tracked mutation, and factory methods for many LLVM instruction subclasses.
- Important symbols: `Instruction::getTopmostLLVMInstruction`, `getIterator`, `getNextNode`, `removeFromParent`, `eraseFromParent`, `moveBefore`, `insertBefore`, `insertInto`, plus a large set of `create(...)` helpers for concrete instruction kinds.
- Dependencies: relies on `Context` for wrapper lookup/registration, LLVM `IRBuilder` for creation, `Tracker` for reversible edits, and `BasicBlock`/`Function` wrappers for CFG integration.
- Integration role: this is the main write surface for SandboxIR transformations; almost every mutating API records tracker entries before delegating to LLVM IR.
- Risks: several creators can constant-fold and return a `Constant` instead of an instruction; erase/move logic assumes `getLLVMInstrs()` ordering is valid for multi-LLVM-instruction SandboxIR nodes; there are explicit TODOs around verifier runs and special treatment for multi-instruction erase cases.
- Study notes: `CallBase::setCalledFunction()` is notable because tracking is routed through `setCalledOperand()` to capture LLVM’s hidden function-type update; compare-style, GEP, cast, unary, binary, shuffle, and aggregate extract/insert creators all use the same “builder may fold to constant” pattern.

## `sources/llvm-project/llvm/lib/SandboxIR/Module.cpp`
- Purpose: provides thin lookup helpers from a wrapped LLVM module into already-materialized SandboxIR globals/functions.
- Important symbols: `getFunction`, `getGlobalVariable`, `getNamedAlias`, `getNamedIFunc`, debug-only `dumpOS`/`dump`.
- Dependencies: depends on `Context` having already created wrappers for the underlying LLVM module contents.
- Integration role: read-only module facade for name-based lookup inside SandboxIR passes/utilities.
- Risks: lookups use `Ctx.getValue(...)` rather than creating wrappers on demand, so missing results may mean “not materialized yet” as well as “not present in LLVM IR”.
- Study notes: there is no module mutation logic here; creation/population lives in `Context::createModule()`.

## `sources/llvm-project/llvm/lib/SandboxIR/Pass.cpp`
- Purpose: only supplies debug dumping support for SandboxIR passes.
- Important symbols: `Pass::dump`.
- Dependencies: `llvm/Support/Debug.h` and each concrete pass’s `print()` implementation.
- Integration role: shared debug utility for pass infrastructure.
- Risks: no runtime logic here beyond debug-only printing.
- Study notes: the file is intentionally minimal; behavior is defined by pass subclasses and the pass manager.

## `sources/llvm-project/llvm/lib/SandboxIR/PassManager.cpp`
- Purpose: runs ordered pipelines of SandboxIR function passes and region passes.
- Important symbols: `FunctionPassManager::runOnFunction`, `RegionPassManager::runOnRegion`.
- Dependencies: pass containers and the pass interfaces’ `runOnFunction` / `runOnRegion`.
- Integration role: simple orchestration layer that accumulates a boolean “changed” result across passes.
- Risks: verifier/hash checking is only a TODO, so the manager currently trusts each pass to preserve IR correctness and to report changes accurately.
- Study notes: execution is strictly sequential; there is no pass invalidation, analysis management, or rollback logic in this file.

## `sources/llvm-project/llvm/lib/SandboxIR/Region.cpp`
- Purpose: implements metadata-backed instruction regions, including auxiliary instruction slots and automatic maintenance through context callbacks.
- Important symbols: `Region::Region`, `~Region`, `setAux(ArrayRef<Instruction *>)`, `setAux(unsigned, Instruction *)`, `dropAuxMetadata`, `removeFromAux`, `clearAux`, `remove`, debug dump/comparison helpers, `createRegionsFromMD`.
- Dependencies: relies on `Context` callback registration, LLVM metadata APIs (`MDString`, `MDNode`, `ConstantAsMetadata`), and region membership helpers declared elsewhere.
- Integration role: tracks a set of instructions plus optional aux instructions, updating itself when new instructions are created or existing ones are erased.
- Risks: `setAux(unsigned, ...)` does not attach aux metadata the way `setAux(ArrayRef<...>)` does; `clearAux()` assumes non-null aux entries even though indexed insertion can leave `nullptr` gaps; `removeFromAux()` erases an element without reindexing remaining aux metadata.
- Study notes: constructor/destructor callback pairing is important; the region auto-adds new instructions via `CreateInstCB` and removes erased ones from both main and aux storage via `EraseInstCB`.

## `sources/llvm-project/llvm/lib/SandboxIR/Tracker.cpp`
- Purpose: provides reversible change tracking for SandboxIR edits, plus debug-only IR snapshot checking.
- Important symbols: `IRSnapshotChecker`, `Tracker::save/revert/accept`, change records such as `PHIRemoveIncoming`, `PHIAddIncoming`, `EraseFromParent`, `RemoveFromParent`, `MoveInstr`, `InsertIntoBB`, `CreateAndInsertInst`, `SwitchAddCase`, `SwitchRemoveCase`, `CatchSwitchAddHandler`, `ShuffleVectorSetMask`, `CmpSwapOperands`.
- Dependencies: depends on LLVM structural hashing, LLVM IR mutation APIs, and SandboxIR instruction/value wrappers; many revert paths call back into SandboxIR mutators.
- Integration role: this is the transactional backbone behind `Ctx.getTracker().emplaceIfTracking<...>()`, enabling pass experimentation with later rollback or acceptance.
- Risks: correctness depends on every mutating wrapper recording the right change object; revert logic is re-entrant and assumes tracker state suppresses accidental re-recording; `accept()` finalizes all pending changes and clears every snapshot rather than committing nested scopes independently.
- Study notes: `EraseFromParent` preserves detached instructions by removing them from blocks and dropping references, only calling `deleteValue()` on accept; snapshot diffing is only active in debug builds with `EXPENSIVE_CHECKS`.

## `sources/llvm-project/llvm/lib/SandboxIR/Type.cpp`
- Purpose: wraps LLVM type factories and type transforms in SandboxIR `Type` objects.
- Important symbols: scalar/integer/byte/float factory helpers on `Type`, `PointerType::get`, `ArrayType::get`, `StructType::get`, `VectorType` helpers, `FixedVectorType::get`, `ScalableVectorType::get`, `IntegerType::get`, `ByteType::get`.
- Dependencies: delegates entirely to LLVM `Type` APIs and relies on `Context::getType(...)` for wrapper interning.
- Integration role: canonical type bridge used by instruction/constant wrappers and builders.
- Risks: essentially all validation is deferred to LLVM; callers must already know the expected concrete subclass for `cast<>` to be safe.
- Study notes: vector helpers mirror LLVM’s element-width reshaping APIs, so they are useful when studying how SandboxIR tracks vector ABI/type transformations without adding new policy.

## `sources/llvm-project/llvm/lib/SandboxIR/Use.cpp`
- Purpose: wraps `llvm::Use` so SandboxIR can expose operand edits, swaps, and debug printing.
- Important symbols: `Use::get`, `set`, `getOperandNo`, `swap`, debug-only `dumpOS`.
- Dependencies: requires `Context` for value lookup and `Tracker` for reversible `UseSet` / `UseSwap`.
- Integration role: low-level operand handle used by `User`, `Value`, and instruction mutation code.
- Risks: `Use::set()` records tracking but does not invoke `Context::runSetUseCallbacks`; higher-level APIs like `User::setOperand()` and `Value::replaceAllUsesWith()` do, so direct `Use` mutation can bypass callback observers.
- Study notes: debug dumping is useful for inspecting whether a use points at an unmapped def/user inside a partially built context.

## `sources/llvm-project/llvm/lib/SandboxIR/User.cpp`
- Purpose: implements SandboxIR user-side operand/use iteration and user mutation helpers.
- Important symbols: `OperandUseIterator`, `UserUseIterator`, `User::getOperandUseDefault`, `verifyUserOfLLVMUse`, `classof`, `setOperand`, `replaceUsesOfWith`.
- Dependencies: depends on `Use`, `Context`, and LLVM `User`/`Use` APIs.
- Integration role: this is the main abstraction for per-user operand traversal and targeted operand replacement inside SandboxIR.
- Risks: iteration can surface `nullptr` SandboxIR users if the corresponding LLVM users were not materialized; `replaceUsesOfWith()` does a manual callback/tracking scan before delegating to LLVM RUOW, so any mismatch between the scan and LLVM’s actual replacement behavior would desynchronize observers.
- Study notes: `classof` includes both explicit SandboxIR user classes and all instruction classes from the `.def` list, reflecting that every instruction is also treated as a `User`.

## `sources/llvm-project/llvm/lib/SandboxIR/Value.cpp`
- Purpose: base implementation for SandboxIR values: identity, use/user iteration, type lookup, and whole-value use replacement.
- Important symbols: constructor `Value::Value`, `use_begin`, `user_begin`, `getNumUses`, `getType`, `replaceUsesWithIf`, `replaceAllUsesWith`, debug UID/dump helpers.
- Dependencies: depends on `Context` for type/value lookup and on `User`/`Use` wrappers for iteration and callbacks.
- Integration role: foundational wrapper behavior shared by constants, users, instructions, arguments, blocks, and globals.
- Risks: replacement APIs assert exact type equality via the wrapped type objects; callback/tracking logic only applies where a SandboxIR user wrapper exists, so unmapped LLVM users are skipped by the observer layer.
- Study notes: the debug UID (`SB<n>.`) is assigned from context state at construction time and is only for diagnostics, not stable semantic identity.

## `sources/llvm-project/llvm/lib/Support/AArch64AttributeParser.cpp`
- Purpose: defines the AArch64 build-attribute tag-name map and extracts parsed attributes into a compact `AArch64BuildAttrSubsections` structure.
- Important symbols: `AArch64AttributeParser::returnTagsNamesMap`, free function `extractBuildAttributesSubsections`.
- Dependencies: `AArch64AttributeParser` and `AArch64BuildAttributes` enums/constants.
- Integration role: post-parse normalization layer for AArch64 object/build attribute data, especially pointer-auth and feature-bit fields relevant to target/ABI behavior.
- Risks: missing attributes default silently to `0` via `value_or(0)`; feature bits are packed positionally, so enum/tag changes must stay aligned with the shifts here.
- Study notes: only two subsections are handled here: `"aeabi_pauthabi"` and `"aeabi_feature_and_bits"`.

## `sources/llvm-project/llvm/lib/Support/AArch64BuildAttributes.cpp`
- Purpose: string/enum conversion helpers for AArch64 build-attribute vendors, subsection optionality, subsection types, and known tag names.
- Important symbols: `getVendorName/ID`, `getOptionalStr/ID`, `getSubsectionOptionalUnknownError`, `getTypeStr/ID`, `getSubsectionTypeUnknownError`, `getPauthABITagsStr/ID`, `getFeatureAndBitsTagsStr/ID`.
- Dependencies: `llvm::StringSwitch` and enums/constants declared in `AArch64BuildAttributes.h`.
- Integration role: shared parsing/printing vocabulary for assembly/object build-attribute tooling.
- Risks: invalid vendor IDs hit `assert(0)` while most other unknown inputs degrade to empty string or `_NOT_FOUND`, so error handling is intentionally inconsistent between API directions.
- Study notes: `getTypeID()` accepts both lowercase and uppercase spellings for `uleb128` and `ntbs`; most other parsers are exact-string matches.

## `sources/llvm-project/llvm/lib/Support/ABIBreak.cpp`
- Purpose: defines a single link-visible sentinel variable selected by `LLVM_ENABLE_ABI_BREAKING_CHECKS`.
- Important symbols: `llvm::EnableABIBreakingChecks` or `llvm::DisableABIBreakingChecks`.
- Dependencies: compile-time configuration from `llvm/Config/abi-breaking.h`.
- Integration role: causes link/load failures when an API client and LLVM library disagree on ABI-breaking-check configuration.
- Risks: code is excluded under `_MSC_VER`, so this enforcement mechanism is non-uniform across toolchains.
- Study notes: the file is intentionally tiny because the ABI check works through symbol presence, not runtime logic.

## `sources/llvm-project/llvm/lib/Support/AMDGPUMetadata.cpp`
- Purpose: declares YAML serialization/deserialization for AMDGPU HSAMD metadata structures.
- Important symbols: YAML traits for `AccessQualifier`, `AddressSpaceQualifier`, `ValueKind`, `ValueType`, mapping traits for `Kernel::*::Metadata` and top-level `HSAMD::Metadata`, plus `HSAMD::fromString` / `toString`.
- Dependencies: `llvm/Support/YAMLTraits.h`, AMDGPU metadata schema types, and standard `std::optional`.
- Integration role: schema boundary between in-memory AMDGPU kernel metadata and YAML textual form used by tooling/serialization.
- Risks: many fields are defaulted on parse, so absent vs explicit zero/false is often collapsed; serialization omits empty attrs/args/code/debug collections when outputting; removed `ValueType` is accepted for backward-compatible parsing but deliberately not emitted.
- Study notes: required fields are enforced for key ABI-like kernel properties such as argument size/alignment and code-prop segment sizes/wavefront size.

## `sources/llvm-project/llvm/lib/Support/APFixedPoint.cpp`
- Purpose: implements fixed-point semantics and arithmetic/conversion logic for `APFixedPoint`.
- Important symbols: `FixedPointSemantics::print`, `toOpaqueInt`, `getFromOpaqueInt`, `fitsInFloatSemantics`, `getCommonSemantics`; `APFixedPoint::convert`, `compare`, `getMax/Min/Epsilon`, `add/sub/mul/div/shl`, `negate`, `convertToInt`, `convertToFloat`, `getFromIntValue`, `getFromFloatValue`, `toString`, `print`.
- Dependencies: `APInt`, `APSInt`, `APFloat`, `bit_cast`, `std::pow`, and low-level integer overflow/saturation helpers.
- Integration role: arithmetic utility layer for frontend/IR consumers that need target-independent fixed-point constant semantics, including saturation and unsigned-padding behavior.
- Risks: floating-point-based conversion/rescaling intentionally introduces rounding policy choices; division has no explicit zero-divisor guard in this file; saturation and overflow detection depend on careful range comparisons after widening and rescaling.
- Study notes: multiplication/division widen operands before operating; `getCommonSemantics()` is the key rule for mixed-semantics arithmetic; NaN input in `getFromFloatValue()` is treated as overflow and returns a default-constructed destination value.
