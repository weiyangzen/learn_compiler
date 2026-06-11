## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTable.h`
- Purpose: core declaration hub for GlobalISel match-table generation. It models emitted table records, matcher trees, predicate/action/renderer objects, and the type abstractions used while lowering TableGen rules into a bytecode-like table interpreted later by `GIMatchTableExecutorImpl.h`.
- Important symbols/configuration: `MatchTableRecord` encodes output formatting plus semantic markers like labels/jump targets; `MatchTable` tracks contents, label indices, current size, coverage mode, and combiner mode; `LLTCodeGen`, `LLTCodeGenOrTempType`, `KnownTypes`, and `TypeIDValues` bridge TableGen-visible types to runtime LLT references; `optimizeRuleset` and matcher subclasses (`GroupMatcher`, `SwitchMatcher`, `RuleMatcher`) define the optimization/emission pipeline.
- Dependencies: heavy dependence on LLVM TableGen and CodeGen types (`Record`, `CodeGenInstruction`, `CodeGenRegisterClass`, `TreePredicateFn`, `LowLevelType`, `MVT`), ADT containers, and runtime-emitted enum/value conventions. Many declarations imply out-of-line implementations elsewhere.
- Integration role: this is the shared IR between pattern parsing/lowering and executor emission. `RuleMatcher` aggregates matched instructions, operand bindings, temp IDs, required features/HwMode, C++ predicates, and actions; renderers/actions then serialize into a `MatchTable` consumed by the generated executor.
- Risks: correctness depends on many stateful invariants not enforced by types alone: `finalize()` before optimized grouped/switch emission, label definition before use, `CurrentSize` matching encoded width, `KnownTypes`/`TypeIDValues` being initialized globally, `NextTempTypeIdx` descending into negative IDs, and `recordsOperand()`/`canHoistOutsideOf()` driving safe predicate motion. Several APIs `llvm_unreachable` on misuse.
- Study notes: read this as a declarative bytecode compiler. First understand `RuleMatcher` ownership/state, then predicate kinds, then renderers/actions, then the two higher-level optimizers (`GroupMatcher`, `SwitchMatcher`).

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.cpp`
- Purpose: emits the concrete C++ pieces of a `GIMatchTableExecutor`-derived class: type tables, feature bitsets, complex predicate tables, custom renderer tables, and the serialized match table accessor.
- Important symbols/configuration: `AllowExtendedLLT` is a command-line toggle feeding `LLT::setUseExtended`; `emitSubtargetFeatureBitsetImpl` splits features into module-vs-function recomputation buckets and emits `FeatureBitsets[]`; `emitTypeObjects`, `emitComplexPredicates`, `emitCustomOperandRenderers`, and `emitMatchTable` materialize runtime lookup tables.
- Dependencies: uses `GlobalISelMatchTable.h`, `SubtargetFeatureInfo`, `CodeGenHelpers`, and the target-specific virtual hooks declared in the emitter base header.
- Integration role: called after match-table construction to generate the executor implementation that knows how to interpret the serialized table and resolve emitted IDs into predicate bitsets, LLTs, complex matchers, and custom renderers.
- Risks: feature-bitset deduplication depends on deterministic sorting by feature names and `HwModeIdx`; emitted enum/table order must stay synchronized with IDs embedded in the match table; `setupGeneratedPerFunctionState` assumes target-specific `computeAvailableFunctionFeatures` exists and matches the emitted feature partitioning.
- Study notes: this file is mostly table plumbing. The main logic worth tracing is how required rule features become compact enum IDs plus `PredicateBitset` array entries.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/GlobalISelMatchTableExecutorEmitter.h`
- Purpose: abstract base for backends that emit target-specific `GIMatchTableExecutor` subclasses.
- Important symbols/configuration: the templated `emitCxxPredicateFns` helper generates enum IDs plus `switch`-based predicate functions; wrapper helpers specialize that pattern for MI, MO, and immediate predicates; public APIs emit executor impl fragments, predicate bitset declarations, temporary state fields, and feature initialization.
- Dependencies: `SubtargetFeatureInfo`, `ArrayRef`, `StringRef`, `Twine`, and backend-provided target info via pure virtuals like `getTarget()`, `getClassName()`, and predicate/custom-action emitters.
- Integration role: centralizes the common emission skeleton so target backends only provide target-specific predicate bodies, extra implementation, and custom action hooks.
- Risks: generated code assumes predicate bodies return explicitly; otherwise the helper inserts `llvm_unreachable`. The enum space is local to emitted functions, so ID consistency depends on callers using exactly the same predicate order as when encoding the match table.
- Study notes: read this before the `.cpp` file; it explains the contract target-specific selector/combiner emitters must implement.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.cpp`
- Purpose: parses TableGen DAG-based MIR pattern syntax into the `gi::Pattern` hierarchy used by the GlobalISel combiner/pattern machinery.
- Important symbols/configuration: `parsePatternList` handles `match`/`apply`/`pattern`-style lists; `parseInstructionPattern` recognizes instructions, intrinsics, PatFrags, and builtins; `parseWipMatchOpcodeMatcher` handles the temporary `wip_match_opcode` escape hatch; `parseInstructionPatternMIFlags` parses `(MIFlags ...)`; `parsePatFrag` uses a static cache to avoid reparsing fragment definitions.
- Dependencies: `PatternParser.h`, `Patterns.h`, `CombinerUtils.h`, `CodeGenTarget`, `CodeGenIntrinsics`, TableGen `DagInit`/`Init`/`Record`, and LLVM diagnostic helpers.
- Integration role: this is the front door from declarative TableGen syntax into typed pattern objects. It resolves intrinsic opcodes, validates operand encodings, creates anonymous names, and records seen PatFrags for later processing.
- Risks: parsing is strict and schema-sensitive; malformed operand naming or MIFlags usage immediately errors. The static `ParsedPatFrags` cache stores `nullptr` for failed parses, so subsequent attempts silently re-hit prior failure state. `wip_match_opcode` is explicitly a hack and weakens structural guarantees.
- Study notes: follow the parser in order: list parsing, instruction/patfrag parsing, operand parsing, then PatFrag parameter/alternative parsing. The error paths are part of the intended semantics.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/PatternParser.h`
- Purpose: declares the MIR pattern parser API and its private helpers.
- Important symbols/configuration: `PatternParser` holds `CodeGenTarget`, current diagnostic locations, and a mutable `SeenPatFrags` set; main public entrypoint is `parsePatternList`; `getSeenPatFrags()` exposes fragment dependencies discovered during parse.
- Dependencies: lightweight interface over `Patterns.h` concepts plus TableGen nodes (`DagInit`, `Init`, `StringInit`, `Record`) and `SMLoc`.
- Integration role: provides a reusable parser object for backends that need to interpret GICombine-style match/apply DAGs while preserving location context and discovered fragment usage.
- Risks: `SeenPatFrags` is mutable state on the parser instance; callers must not assume parse operations are independent if they reuse the same parser object across unrelated analyses.
- Study notes: the header makes the parser’s scope clear: it parses syntax into pattern objects, not matcher bytecode.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.cpp`
- Purpose: implements the pattern object model: typed operands, C++ snippet patterns, instruction/intrinsic patterns, PatFrag definitions/uses, builtins, operand tables, and lightweight type checking.
- Important symbols/configuration: `PatternType::get` parses LLT/special operand types including `GITypeOf` and `GIVariadic`; `CXXPattern::expandCode` performs code-expansion substitution; `InstructionPattern::checkSemantics` assigns def/use roles by operand position; `OperandTypeChecker` propagates and validates named operand types; `PatFrag::checkSemantics` enforces fragment restrictions; `BuiltinPattern::KnownBuiltins` currently supports `GIReplaceReg` and `GIEraseRoot`.
- Dependencies: `Patterns.h`, `CXXPredicates`, code expansion utilities, `CodeGenInstruction`, `CodeGenIntrinsic`, debug/diagnostic support.
- Integration role: these objects are the semantic IR produced by `PatternParser` and consumed by later combiner/selector lowering. They preserve structure and typed operand relationships before conversion into matchers/actions.
- Risks: PatFrag semantics are intentionally narrow: no nested PatFrags, no `wip_match_opcode`, no builtin use inside fragments, and only one root. Special types are rejected in several contexts. Type propagation relies on consistent `StringRef` operand naming and explicit diagnostics rather than richer typing.
- Study notes: the most valuable path is `InstructionOperand` -> `InstructionPattern` -> `OperandTable` -> `PatFrag`/`PatFragPattern`. That is the bridge from parsed syntax to reusable semantic fragments.

## `sources/llvm-project/llvm/utils/TableGen/Common/GlobalISel/Patterns.h`
- Purpose: declares the full GlobalISel pattern hierarchy and helper types used by parser/emitter code.
- Important symbols/configuration: `PatternType` models plain LLTs plus special operand types; `Pattern` is the base with kinds `AnyOpcode`, `CXX`, `CodeGenInstruction`, `PatFrag`, `Builtin`; `InstructionOperand` carries optional immediate/name/type plus def/use marking; `InstructionPattern` abstracts operand-bearing patterns; `OperandTable`, `MIFlagsInfo`, `OperandTypeChecker`, `PatFrag`, `PatFragPattern`, and `BuiltinPattern` provide the semantic scaffolding.
- Dependencies: LLVM ADTs, `Record`, `SMLoc`, `CodeExpansions`, `CodeGenInstruction`, and `CodeGenIntrinsic`.
- Integration role: defines the stable semantic objects used across parse, validation, code expansion, and later matcher/action lowering.
- Risks: several APIs assume prior semantic validation, especially around operand counts, `PatternType` accessors, and PatFrag root rules. `PatternType` stores data in a union-like field, so callers must respect `Kind` checks.
- Study notes: use this header as the conceptual map for the GlobalISel combiner pattern subsystem; the `.cpp` file mainly enforces the invariants declared here.

## `sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.cpp`
- Purpose: implements hardware-mode-parameterized wrappers for value types, register sizing, register classes, subregister ranges, encodings, and registers.
- Important symbols/configuration: `getModeName` prints `*` for default mode; `ValueTypeByHwMode` parses `HwModeSelect` records and pointer address spaces; `RegSizeInfoByHwMode`, `RegClassByHwMode`, `SubRegRangeByHwMode`, `EncodingInfoByHwMode`, and `RegisterByHwMode` lift record data into per-mode maps with validation.
- Dependencies: `InfoByHwMode.h`, `CodeGenRegisters`, `CodeGenTarget`, `Record`, `MVT`, and diagnostics.
- Integration role: shared utility layer for TableGen backends needing to interpret target descriptions that vary by `HwMode`. It normalizes mode selection and performs consistency checks early.
- Risks: many comparisons only inspect one representative mode after assuming normalized/default behavior; duplicate mode entries are fatal. `RegisterByHwMode` validates register membership against a possibly mode-varying register class and will hard-fail on mismatches.
- Study notes: focus on constructor behavior; most logic is “parse once, validate hard, then behave like a map with default fallback.”

## `sources/llvm-project/llvm/utils/TableGen/Common/InfoByHwMode.h`
- Purpose: declares the generic `InfoByHwMode` container plus concrete per-mode wrappers used across instruction-selection TableGen code.
- Important symbols/configuration: `InfoByHwMode<InfoT>` owns a `std::map<unsigned, InfoT>` keyed by mode, supports default-mode fallback in `get()`, `makeSimple()`, and `union_modes`; concrete wrappers specialize for `MVT`, `RegSizeInfo`, `SubRegRange`, encoding records, register classes, and registers.
- Dependencies: `CodeGenHwModes`, `MachineValueType`, LLVM ADTs, and forward declarations for register-related codegen types.
- Integration role: provides the common API that lets backend code consume either per-mode or single-mode data uniformly.
- Risks: non-const `get()` mutates the map by materializing copied default entries for missing modes; several helpers assume default mode is stored first in the map. Callers that care about immutability or map size changes need to use the const path.
- Study notes: understand the template once; the concrete wrappers are mostly typed parsers layered on top.

## `sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.cpp`
- Purpose: parses `InstructionEncoding` records into a normalized encoding description for decoder generation and related binary tooling.
- Important symbols/configuration: `findOperandDecoderMethod` derives decoder functions from explicit `DecoderMethod`, register classes, or `RegClassByHwMode`; `parseFixedLenEncoding` and `parseVarLenEncoding` compute `KnownBits` plus `SoftFailMask`; `parseFixedLenOperands` and `parseVarLenOperands` derive operand bit fields, constant bits, tied-operand behavior, and decoder completeness.
- Dependencies: `InstructionEncoding.h`, `CodeGenInstruction`, `VarLenCodeEmitterGen`, `Record`, `BitsInit`, `DagInit`, `KnownBits`, and TableGen diagnostics.
- Integration role: converts declarative instruction encodings into structured data for decoder emission and validation. It is the main analysis layer between target encoding records and generated disassembler/decoder logic.
- Risks: fixed-length parsing enforces strong consistency between `Size`, `Inst`, and `SoftFail`, and fatally rejects extra nonzero/unknown upper bits. Operand discovery is name-based and sensitive to tied/suboperand naming. The `HasNoEncoding` fallback intentionally papers over certain empty fields and is marked as temporary behavior.
- Study notes: separate the problem into two passes: instruction-level known bits/soft-fail, then operand contribution mapping. The operand field reconstruction logic in `addOneOperandFields` is the most subtle part.

## `sources/llvm-project/llvm/utils/TableGen/Common/InstructionEncoding.h`
- Purpose: declares the structured representation of a parsed instruction encoding.
- Important symbols/configuration: `EncodingField` describes a span mapping from instruction bits to operand bits; `OperandInfo` stores name, decoder, constant bits, completeness, and per-field mappings; `InstructionEncoding` exposes encoding metadata (`InstBits`, `SoftFailMask`, decoder method, operand info) and the parsing helpers used by the constructor.
- Dependencies: LLVM ADTs, `KnownBits`, APInt via `KnownBits`, and forward declarations for TableGen/codegen structures.
- Integration role: downstream code can reason about opcode masks, mandatory bits, operand extraction, and whether custom or generated decoders are required, without reinterpreting raw TableGen records.
- Risks: `OperandInfo::Name` is a `StringRef`, so lifetime depends on underlying record data stability. `getMandatoryBits()` assumes `SoftFailMask` semantics are “may vary” rather than “must fail,” which callers need to interpret correctly.
- Study notes: this header is compact; pair it with the `.cpp` constructor to see how each field is derived.

## `sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.cpp`
- Purpose: defines ordering for TableGen `Option` records before emission.
- Important symbols/configuration: `IsOptionRecordsLess` sorts by sentinel status, then option name via `StrCmpOptionName`, then prefixes via `StrCmpOptionPrefixes`, then kind precedence; equivalent options trigger diagnostics and `PrintFatalError`.
- Dependencies: `OptEmitter.h`, `OptionStrCmp`, `Record`, and TableGen error reporting.
- Integration role: provides deterministic and validated option ordering for backends that emit command-line option tables.
- Risks: equivalence is treated as fatal only when precedence and prefixes match after prior comparisons; malformed record schemas for `Kind`, `Sentinel`, `Precedence`, `Prefixes`, or `Name` would surface here as hard failures.
- Study notes: small but important for reproducible emission and duplicate detection.

## `sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.h`
- Purpose: minimal declaration of the option-record ordering helper.
- Important symbols/configuration: single API `IsOptionRecordsLess(const Record *, const Record *)`.
- Dependencies: only forward-declares `Record`.
- Integration role: lets multiple emitters sort option records consistently without pulling implementation details into headers.
- Risks: none beyond the comparator contract; callers should use it consistently for stable ordering.
- Study notes: this file exists purely to expose the comparator.

## `sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.cpp`
- Purpose: turns declarative TableGen predicate/statement records into C++ source expressions and function bodies for MC or MachineInstr contexts.
- Important symbols/configuration: `PredicateExpander` supports expansion of immediate/register/opcode checks, boolean composition, TII calls, MC-only fallbacks, and statement forms like return statements and opcode switches; `STIPredicateExpander` builds full STI predicate methods with declarations/definitions, delegation, opcode grouping, and optional opcode-mask updates.
- Dependencies: `PredicateExpander.h`, schedule predicate structures (`STIPredicateFunction`, `OpcodeGroup`, `PredicateInfo`), `Record`, and raw stream utilities.
- Integration role: shared codegen utility for backends that need to emit target instruction predicates from TableGen record trees rather than hardcode them manually.
- Risks: everything is string-emitted C++, so schema mismatches or unsupported record subclasses end in `llvm_unreachable` or fatal errors. Negation state is mutable and must be carefully flipped/restored across recursive expansion. MC expansion intentionally degrades some predicates to `false`.
- Study notes: the core pattern is record-subclass dispatch in `expandPredicate`; `STIPredicateExpander` layers control-flow generation around that expression emitter.

## `sources/llvm-project/llvm/utils/TableGen/Common/PredicateExpander.h`
- Purpose: declares the generic predicate-expansion engine and the STI-specific function emitter.
- Important symbols/configuration: `PredicateExpander` tracks three emission modes: by-ref vs pointer, negated vs normal, and MC vs MachineInstr; it exposes granular `expandCheck*` helpers plus recursive `expandPredicate`/`expandStatement`; `STIPredicateExpander` adds class prefixing and definition/declaration control.
- Dependencies: LLVM `ArrayRef`, `StringRef`, `raw_ostream`, and forward declarations for scheduling predicate structures.
- Integration role: shared interface for TableGen backends that need to expand predicate records into concrete C++.
- Risks: API is stateful; callers that toggle negate/by-ref/MC flags must restore them correctly around nested expansion. Unsupported predicate record classes are not recoverable.
- Study notes: read this as a code-emission DSL wrapper over TableGen predicate records.

## `sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.cpp`
- Purpose: gathers predicate-backed subtarget features and emits helper code/tables for feature-bit computation and predicate checking.
- Important symbols/configuration: `SubtargetFeatureInfo::getAll` filters `Predicate` defs to assembler-relevant, nontrivial ones; `emitSubtargetFeatureBitEnumeration` emits bit indices including optional HwMode bits; `emitComputeAvailableFeatures` and `emitComputeAssemblerAvailableFeatures` generate runtime feature-bitset builders; `emitPredicateCheck` and `emitMCPredicateCheck` emit inline condition checks from `CondString` or `AssemblerCondDag`.
- Dependencies: `SubtargetFeatureInfo.h`, `Types.h`, `Record`, llvm-config, and diagnostics.
- Integration role: shared feature-metadata layer used by selector/matcher emitters and assembler-related generators to convert declarative predicates into compact bitsets and runtime tests.
- Risks: there are two parallel predicate representations (`CondString` and `AssemblerCondDag`) with different emitters and capabilities. `emitFeaturesAux` only handles specific dag operators (`not`, `any_of`, `all_of`, feature defs); invalid dags fatal out.
- Study notes: the important split is “feature discovery/indexing” vs “code emission from those features.” HwMode bits are injected as synthetic feature bits.

## `sources/llvm-project/llvm/utils/TableGen/Common/SubtargetFeatureInfo.h`
- Purpose: declares the subtarget-feature metadata structure and code-emission helpers.
- Important symbols/configuration: `SubtargetFeatureInfo` stores `TheDef` and assigned `Index`, derives enum names/bit names, exposes `mustRecomputePerFunction()`, and provides the static emitters used throughout TableGen backends.
- Dependencies: `Record`, `StringRef`, `LessRecordByID`, and STL containers.
- Integration role: the canonical description of “a predicate feature that participates in instruction matching,” plus the utility API for generating feature enums, tables, and runtime checks.
- Risks: feature indices are externally significant once emitted into generated tables; callers must preserve deterministic enumeration order from `getAll()` and subsequent maps.
- Study notes: this header is the feature-bitset contract that GlobalISel executor emission builds on.
