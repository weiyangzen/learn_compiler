## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.cpp`
Purpose: builds LLVM TableGen’s in-memory scheduling model from target records, including processor models, `SchedRead`/`SchedWrite` graphs, inferred scheduling classes, processor resources, and STI/TII predicate metadata.

Important symbols/configuration:
- `InstrsOp` and `InstRegexOp` extend `SetTheory` so `InstRW` dags can name instructions explicitly or via regex. `InstRegexOp` optimizes prefix matches by binary-searching sorted pseudo/non-pseudo instruction ranges.
- `CodeGenSchedModels::CodeGenSchedModels(...)` is the orchestration pipeline. Order matters: processors, RW collection, classes, itineraries, variants, resources, optional processor info, predicates, then completeness checks.
- `processSTIPredicate`, `constructOperandMask`, `collectSTIPredicates`, and `OpcodeInfo::addPredicateForProcModel` compress `InstructionEquivalenceClass` data into per-opcode predicate groups keyed by processor masks and operand masks.
- `collectSchedRW`, `expandRWSequence`, `expandRWSeqForProc`, `findOrInsertRW` normalize explicit and inferred RW sequences, including aliases and `WriteSequence`.
- `collectSchedClasses`, `createInstRWClass`, `inferSchedClasses`, `inferFromRW`, and the `PredTransitions` machinery expand `SchedVariant` and `InstRW` data into runtime scheduling transitions.
- `collectProcResources`, `addWriteRes`, `addReadAdvance`, `addProcResource`, `verifyProcResourceGroups` attach per-processor resource units/groups and validate overlapping resource groups.

Dependencies:
- Heavily coupled to `Record`, `RecordKeeper`, `CodeGenTarget`, `CodeGenInstruction`, `SetTheory`, `Regex`, `APInt`, and LLVM error/reporting APIs.
- Assumes instruction ordering/splitting from `CodeGenTarget` (`generic`, `pseudo`, `non-pseudo`) and record schema names like `Processor`, `InstRW`, `ItinRW`, `SchedAlias`, `SchedVariant`, `ProcResGroup`.

Integration role:
- This is the core source behind emitted machine scheduling models for backends and tools like subtarget emitters and `llvm-mca`-relevant processor metadata.
- It also bridges instruction predicates (`STIPredicate`, `TIIPredicate`) into structured forms consumable by downstream emitters.

Risks:
- Variant expansion is combinatorial in shape; the code tries to control growth with mutual-exclusion reasoning, but the algorithm is still sensitive to complex `SchedVariant` graphs.
- Many invariants are enforced with fatal errors or assertions, so malformed target descriptions fail hard rather than degrade gracefully.
- `getSchedRWIdx` is linear over vectors; correctness is prioritized over lookup efficiency here.
- Alias/variant overlap rules are subtle; duplicate processor-specific aliases or overlapping `InstRW` definitions are common authoring hazards.

Study notes:
- Read constructor call order first; most later helpers assume prior phases populated maps/vectors.
- The most nontrivial logic is in `PredTransitions`: it breadth-first expands variant operands into predicate-guarded scheduling transitions.
- `checkCompleteness()` explains the model author’s contract for a “complete” processor model.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenSchedule.h`
Purpose: declares the data model used by TableGen scheduling analysis: per-RW descriptors, scheduling classes, processor models, register files, predicate grouping, and the `CodeGenSchedModels` façade.

Important symbols/configuration:
- `CodeGenSchedRW` represents explicit or inferred read/write types; flags distinguish reads vs writes, aliases, variants, variadic behavior, and sequences.
- `CodeGenSchedTransition` models runtime transitions from one scheduling class to another, induced by `SchedVariant` predicates.
- `CodeGenSchedClass` is the main instruction scheduling bucket. It can represent itinerary-only, global RW-based, `InstRW`-refined, or inferred variant classes.
- `CodeGenRegisterCost` and `CodeGenRegisterFile` expose register-pressure metadata for external consumers.
- `CodeGenProcModel` aggregates per-processor itineraries, resource defs, `WriteRes`/`ReadAdvance` maps, unsupported features, register files, retire/load/store queue info.
- `PredicateInfo`, `OpcodeInfo`, `OpcodeGroup`, and `STIPredicateFunction` capture processor-sensitive instruction predicate groupings.
- `CodeGenSchedModels` owns all collected scheduling state and exposes lookup/build helpers such as `findRWs`, `expandRWSequence`, `addSchedClass`, `findProcResUnits`, and `getSTIPredicates`.

Dependencies:
- Pulls in `Record.h`, `SetTheory.h`, `APInt`, dense containers, and `CodeGenInstruction`/`CodeGenTarget` forward declarations.
- Public API assumes callers understand LLVM TableGen record classes like `SchedWrite`, `SchedReadAdvance`, `ProcResourceUnits`, `Processor`, `Instruction`.

Integration role:
- Header-level contract for scheduling-aware TableGen backends and support code.
- Encodes the ownership layout that `CodeGenSchedule.cpp` fills and that emitters read.

Risks:
- Many fields are cross-phase mutable vectors/maps with ordering invariants; misuse outside the intended build sequence would be fragile.
- Several semantics are encoded by sentinel values, especially processor index `0` meaning “generic/all processors”.

Study notes:
- The comments on `CodeGenSchedClass` and `CodeGenProcModel` are especially useful; they explain the four scheduling-class categories and inferred-model behavior.
- `STIPredicateFunction::addOpcode` groups adjacent opcodes only when `OpcodeInfo` predicate lists are identical; ordering from the `.cpp` side is therefore significant.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.cpp`
Purpose: wraps the target-level TableGen record set and exposes validated, cached views of instructions, registers, scheduling models, parsers/writers, and value types.

Important symbols/configuration:
- `getValueType` and `getEnumName` map between TableGen value-type records and `MVT`.
- `CodeGenTarget::CodeGenTarget` enforces a single `Target` definition and caches `Fusion` records.
- `getAsmParser`, `getAsmWriter`, and parser/writer variant helpers are controlled by `cl::opt` selectors `asmparsernum` and `asmwriternum`.
- `getRegBank`, `getRegisterByName`, `getRegisterClass`, `getRegisterVTs`, `ReadLegalValueTypes` expose register-bank and legal-type data lazily.
- `getSchedModels()` lazily constructs `CodeGenSchedModels`.
- `ReadInstructions` and `ComputeInstrsByEnum` populate instruction wrappers, assign enum values, count pseudos, and define ordering slices used elsewhere.
- `reverseBitsForLittleEndianEncoding` mutates `InstructionEncoding` records to reverse bit order for little-endian encoded targets.

Dependencies:
- Depends on `CodeGenInstruction`, `CodeGenRegisters`, `CodeGenSchedule`, `CodeGenHwModes`, `RecordKeeper`, command-line support, and generated `GenVT.inc`/`TargetOpcodes.def`.
- `ComputeInstrsByEnum` relies on fixed/generic opcodes existing in the record set and on instruction namespace and pseudo flags.

Integration role:
- Central access layer for nearly every common TableGen backend.
- Its instruction ordering APIs directly support `CodeGenSchedule.cpp`’s regex/prefix logic and enum emission.

Risks:
- `reverseBitsForLittleEndianEncoding` mutates TableGen records in place; the file comments already mark this as a workaround.
- Many getters fatal on bad indexes or missing definitions; command-line selection errors surface at generation time.
- `GetInstByName` calls `Records.getDef(Name)` before checking `Rec`, so callers rely on the record existing.

Study notes:
- The instruction ordering contract matters: fixed generic opcodes first, then target pseudos, then non-pseudos, both lexicographically sorted within their buckets.
- Lazy initialization dominates the class design; the `.h` makes more sense after reading this implementation.

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenTarget.h`
Purpose: declares the main target wrapper API used by LLVM TableGen backends and the `ComplexPattern` helper for SelectionDAG pattern metadata.

Important symbols/configuration:
- `CodeGenTarget` stores the `Target` record, instruction map/cache, register bank, legal value types, `CodeGenHwModes`, macro fusions, and lazily built `CodeGenSchedModels`.
- Accessors expose target-wide configuration such as register renaming, interval registers, asm parser/writer choice, little-endian encoding, variable-length encodings, and instruction property guessing.
- Instruction APIs define stable enum-order slices: `getGenericInstructions`, `getTargetPseudoInstructions`, and `getTargetNonPseudoInstructions`.
- Register helpers normalize direct `RegisterClass`, `RegisterOperand`, and `RegClassByHwMode` references.
- `ComplexPattern` stores SelectionDAG matcher metadata: value type, arity, selector name, root nodes, SDNP property bits, synthetic complexity, and `WantsRoot`/`WantsParent`.

Dependencies:
- Includes `CodeGenInstruction.h`, hardware-mode support, codegen intrinsic support, and machine value type definitions.
- Forward-declares scheduling and register-bank components to keep the public header lighter.

Integration role:
- Primary shared abstraction layer for common TableGen code.
- Provides the target/instruction/register context consumed by scheduling, GlobalISel match table generation, and other backends.

Risks:
- Many APIs are cache-backed and rely on ordered initialization inside private helpers.
- `getInitValueAsRegClass(..., AssumeRegClassByHwModeIsDefault=true)` is explicitly documented as a hack; callers inherit that ambiguity.

Study notes:
- The comment on `getInstructions()` is the strongest source of truth for instruction ordering guarantees.
- `ComplexPattern` is intentionally lightweight here; its real behavior is mostly in consumers.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.cpp`
Purpose: implements pooling and stable ID assignment for expanded C++ predicate/custom-action snippets used by GlobalISel MIR pattern generation.

Important symbols/configuration:
- `CXXPredicateCode::getSorted` returns pool entries ordered by `ID`, not by hash or source text.
- `CXXPredicateCode::get` interns by `hash_value(Code)` and assigns `ID = Pool.size()` on first insert.
- Constructor derives `BaseEnumName` as `"GICombiner" + std::to_string(ID)`.
- Two static pools exist: `AllCXXMatchCode` and `AllCXXCustomActionCode`.

Dependencies:
- Uses LLVM hashing and STL algorithms; depends on declarations in `CXXPredicates.h`.

Integration role:
- Supports later emission stages that need deduplicated C++ predicate bodies and stable enum-like identifiers.

Risks:
- Pool key is only `hash_code`, not the full string; collisions would merge distinct code bodies incorrectly.
- Static global pools imply process-wide state and ordering sensitivity across a generator run.

Study notes:
- The file is intentionally tiny; the main design choice to notice is hash-based interning without collision verification.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CXXPredicates.h`
Purpose: declares the storage object for expanded C++ predicate snippets used by GlobalISel matchers and combiner custom actions.

Important symbols/configuration:
- `CXXPredicateCodePool` is a `DenseMap<hash_code, unique_ptr<CXXPredicateCode>>`.
- Static entry points separate match predicates from custom-action code: `getMatchCode`, `getCustomActionCode`, `getAllMatchCode`, `getAllCustomActionsCode`.
- Public immutable fields are `Code`, `ID`, and `BaseEnumName`.
- `needsUnreachable()` is a simple code-shape heuristic: emit an unreachable path unless the snippet starts with `return`.
- `getEnumNameWithPrefix` lets emitters customize the enum symbol prefix while reusing the stable base name.

Dependencies:
- Uses `DenseMap`, LLVM hashing, `StringRef`, and standard memory/string/vector types.

Integration role:
- Header contract for any GlobalISel backend that emits or references pooled user-supplied C++ fragments.

Risks:
- The comment says code is expected to be pre-trimmed by `CXXPattern`; this class does not sanitize or normalize input itself.
- API exposes static mutable global state; tests or multi-phase generators must manage lifetime assumptions externally.

Study notes:
- Pair this with the `.cpp` to understand that uniqueness is hash-based and ordering is ID-based.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpander.cpp`
Purpose: expands `${name}` placeholders inside emitted code strings for GlobalISel pattern backends.

Important symbols/configuration:
- `CodeExpander::emit` scans `Code` for `$`, newline, and backslash.
- Newlines are re-emitted with `Indent`, so emitted fragments can be nested cleanly in generated C++.
- `\\$` and `\\\\` preserve literal `$` and `\`; a lone backslash is consumed silently.
- `${var}` lookup uses `CodeExpansions`; missing variables trigger `PrintError`.
- Unterminated `${...` and likely-missing escapes trigger warnings/notes rather than immediate fatal errors.
- `ShowExpansions` optionally surrounds replacements with comment markers for debugging.

Dependencies:
- Uses `CodeExpansions`, `raw_ostream`, and TableGen diagnostic APIs.

Integration role:
- This is a low-level text templating utility used during generated C++ emission for GlobalISel matchers/actions.

Risks:
- Undefined expansion reports an error but the function still continues emitting using `lookup`, so downstream output may be partially malformed after diagnostics.
- Unterminated-variable detection is heuristic and based on split behavior, not a full parser.
- A bare trailing backslash is silently dropped.

Study notes:
- Behavior is deliberately minimal, not a general template engine.
- Indentation-on-newline is the key convenience feature.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpander.h`
Purpose: declares the `CodeExpander` utility and stream insertion helper.

Important symbols/configuration:
- Constructor captures the raw code fragment, expansion table, source locations, a debug flag, and optional indentation string.
- `emit(raw_ostream&)` is the only real operation.
- `operator<<` makes the expander composable in emitter code.

Dependencies:
- Depends on `CodeExpansions`, `SMLoc`, `raw_ostream`, `StringRef`, and `ArrayRef`.

Integration role:
- Simple façade around the expansion logic in the `.cpp`, used by code generators that want streaming semantics.

Risks:
- All inputs are non-owning references; caller must ensure referenced code/expansion storage outlives emission.

Study notes:
- This header is straightforward; the interesting semantics are entirely in `emit`.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CodeExpansions.h`
Purpose: defines the variable table consumed by `CodeExpander`.

Important symbols/configuration:
- Backed by `StringMap<std::string> Expansions`.
- `declare` is insert-only and intentionally ignores duplicates.
- `redeclare` overwrites existing values.
- `lookup`, `find`, `begin`, and `end` provide read access.

Dependencies:
- Uses `StringMap` and `StringRef`.

Integration role:
- Shared expansion dictionary for placeholder substitution during GlobalISel code emission.

Risks:
- `declare` silently preserves the first value; callers must know whether deduplication or overwrite is intended.
- No validation of variable names or expansion contents.

Study notes:
- The distinction between `declare` and `redeclare` is the only subtlety here.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.cpp`
Purpose: implements a tiny string interning helper for GlobalISel combiner support code.

Important symbols/configuration:
- `insertStrRef(StringRef S)` interns non-empty strings into a static `StringSet<> Pool` and returns a pooled `StringRef`.

Dependencies:
- Uses LLVM `StringSet`.

Integration role:
- Preserves string storage lifetime for APIs that want stable `StringRef`s without owning strings directly.

Risks:
- Static pool grows monotonically for the life of the process.
- Empty strings bypass pooling and return a default-constructed `StringRef`.

Study notes:
- The header’s FIXME is relevant: this is a lightweight substitute for `UniqueStringSaver`.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/CombinerUtils.h`
Purpose: declares a few convenience helpers for inspecting `Init`/`DagInit` shapes and the `insertStrRef` lifetime helper.

Important symbols/configuration:
- `isSpecificDef` checks whether an `Init` is a `DefInit` with a specific def name.
- `getDefOfSubClass` coerces a `DefInit` to `Record*` only if it is a subclass of a named class.
- `getDagWithSpecificOperator` and `getDagWithOperatorOfSubClass` do analogous checks for dag operators.
- `insertStrRef` is declared as a static-pool string copier.

Dependencies:
- Uses TableGen `Record.h` RTTI types and `StringRef`.

Integration role:
- Common parsing helpers for GlobalISel combiner backends working against heterogenous `Init`/dag payloads.

Risks:
- These helpers encode stringly-typed class/name checks; schema renames would silently break matching at compile time rather than through stronger typing.

Study notes:
- Useful as “shape probes” while reading larger matcher-import code elsewhere.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.cpp`
Purpose: implements the GlobalISel match-table optimizer and emitter: it canonicalizes rule ordering, groups/switches common predicates, and serializes matchers/actions into compact byte tables.

Important symbols/configuration:
- `emitEncodingMacrosDef/Undef` emit endian-aware byte encoding macros used by generated tables.
- `getNameForFeatureBitset` derives stable C++ names for feature-bitset constants.
- `optimizeRules<GroupMatcher>` and `optimizeRuleset` greedily group rules by shared predicates, then build switch-based dispatch on opcode/type-like values.
- `MatchTableRecord` and `MatchTable` handle low-level serialized table emission, labels, comments, ULEB128/int encoding, and byte-count tracking.
- `LLTCodeGen` wraps `LLT` emission to enum names and constructor expressions; `KnownTypes` is a shared global registry.
- `Matcher`, `GroupMatcher`, `SwitchMatcher`, `RuleMatcher`, `InstructionMatcher`, and many `PredicateMatcher` subclasses form the match-side IR.
- `RuleMatcher::emit` is the main rule serializer: feature checks, simple predicates, recorded operands, fold-safety checks, epilogue matchers, actions, coverage, and final `Done`/reject labels.
- Renderer and action classes (`CopyRenderer`, `BuildMIAction`, `EraseInstAction`, `ReplaceRegAction`, etc.) map the action IR to table opcodes.

Dependencies:
- Depends on many declarations from `GlobalISelMatchTable.h`, `CodeGenInstruction`, `CodeGenRegisters`, LLVM support libs (`Statistic`, `Debug`, `LEB128`, `ScopedPrinter`, `raw_ostream`), and TableGen diagnostics.
- Requires target instruction ordering/opcode values from `CodeGenTarget` through `InstructionOpcodeMatcher` support.

Integration role:
- This is the core implementation behind generated GlobalISel matcher/combiner tables.
- It connects pattern-imported matcher trees to final bytecode-like tables consumed by runtime match interpreters.

Risks:
- Large amounts of behavior rely on ordering and hoistability invariants; incorrect matcher optimization can change semantics.
- Many global/static data structures exist (`KnownTypes`, opcode/type maps, rule IDs), so generation order matters.
- `SwitchMatcher` only supports a subset of predicate kinds and only root-instruction hoisting in empty groups; unsupported shapes silently skip optimization rather than widening support.
- Combiner/table action emission contains many special cases (`mutate` vs `build`, root erase fast path, coverage differences), making regressions likely when adding new opcodes/actions.

Study notes:
- Read the file in layers: byte-table emission helpers, rule grouping/optimization, matcher hierarchy, then renderer/action emission.
- `RuleMatcher::optimize()` and `InstructionMatcher::optimize()` explain why predicates get reordered before emission.
- The comments around fold safety and mutation are important: several behaviors are conservative by design rather than fully proven.
