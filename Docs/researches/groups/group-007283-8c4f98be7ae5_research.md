## `sources/llvm-project/llvm/utils/TableGen/InstrInfoEmitter.cpp`
- Purpose: `-gen-instr-info` backend that emits target instruction enums, `MCInstrDesc` tables, `TargetInstrInfo`/MC helper methods, operand metadata, predicate verifiers, and related lookup helpers.
- Important symbols/configuration: `InstrInfoEmitter`, `ExpandMIOperandInfo` CLI flag, `buildTargetSpecializedPseudoInstsMap()`, `GetOperandInfo()`, `emitOperandNameMappings()`, `emitOperandTypeMappings()`, `emitLogicalOperandSizeMappings()`, `emitTIIHelperMethods()`, `emitMCIIHelperMethods()`, `emitFeatureVerifier()`, `emitRecord()`.
- Dependencies: `CodeGenDAGPatterns`, `CodeGenInstruction`, `CodeGenSchedule`, `CodeGenTarget`, `PredicateExpander`, `SubtargetFeatureInfo`, `SequenceToOffsetTable`, TableGen helpers/emitters.
- Integration role: emits many guarded fragments such as `GET_INSTRINFO_ENUM`, `GET_INSTRINFO_MC_DESC`, `GET_INSTRINFO_HEADER`, `GET_INSTRINFO_CTOR_DTOR`, named-operand helpers, logical operand mappings, MC predicate helpers, verifier code, and the final map table.
- Risks: hard failures for unsupported `PointerLikeRegClass` usage, duplicate pseudo overrides, invalid `TSFlags`, and table-size overflows; feature verification only considers predicates imported into `SubtargetFeatureInfo`; X86-only operand-type emission is intentionally special-cased.
- Study notes: `MCInstrDesc` storage is tightly packed via `InstrTable` plus `OpInfoBase`; pseudo instructions can be replaced by target-specialized overrides before operand emission; named operand tables deduplicate identical mappings and skip fixed/predefined instructions through a dummy row.

## `sources/llvm-project/llvm/utils/TableGen/MacroFusionPredicatorEmitter.cpp`
- Purpose: `-gen-macro-fusion-pred` backend that turns `Fusion` records into predicate declarations/definitions for macro-op fusion checks.
- Important symbols/configuration: `MacroFusionPredicatorEmitter`, `emitMacroFusionDecl()`, `emitMacroFusionImpl()`, `emitPredicates()`, and the per-target handlers `emitFirstPredicate()`, `emitSecondPredicate()`, `emitBothPredicate()`. `IsCommutable` controls operand-commutation fallback logic.
- Dependencies: `CodeGenTarget`, `PredicateExpander`, TableGen `Record` APIs, `TargetInstrInfo` commutation helpers in emitted code.
- Integration role: emits `GET_<Target>_MACRO_FUSION_PRED_DECL` and `GET_<Target>_MACRO_FUSION_PRED_IMPL` sections for inclusion by target macro-fusion logic.
- Risks: unsupported `FusionTarget` or predicate subclasses are fatal; `FirstMI` may be null and only `WildcardPred` explicitly guards that case; raw code predicates bypass structural validation.
- Study notes: emitted predicates work on `MachineInstr` objects, not `MCInst`; `PredicateExpander` is configured with `setExpandForMC(false)` and `setByRef(false)`; `MRI` is always sourced from `SecondMI.getMF()`.

## `sources/llvm-project/llvm/utils/TableGen/OptionParserEmitter.cpp`
- Purpose: `-gen-opt-parser-defs` backend that emits `OptTable`-style option metadata, string tables, prefix/subcommand tables, completion values, and marshalling metadata.
- Important symbols/configuration: helpers `getOptionName()`, `getOptionPrefixedName()`, `writeStrTableOffset()`, `writeCstring()`, `emitHelpTextsForVariants()`; `MarshallingInfo` encapsulates `OPTION_WITH_MARSHALLING` emission, enum-value tables, and normalized/default/implied-value behavior.
- Dependencies: `Common/OptEmitter.h`, `llvm::opt::OptTable`, `StringToOffsetTable`, record sorting via `IsOptionRecordsLess`, `InterleavedRange`.
- Integration role: emits macro-guarded sections such as `OPTTABLE_STR_TABLE_CODE`, `OPTTABLE_PREFIXES_TABLE_CODE`, `OPTTABLE_SUBCOMMAND_IDS_TABLE_CODE`, `OPTTABLE_VALUES_CODE`, `OPTION`, per-option marshalling macros, `SIMPLE_ENUM_VALUE_TABLE`, and `OPTTABLE_SUBCOMMANDS_CODE`.
- Risks: visibility-help storage is hard-capped by asserts; `Values` parsing is simple comma splitting with no escaping model; marshalling requires consistent `KeyPath`/`DefaultValue`/`ValueMerger` setup; normalized value counts must match parsed value counts.
- Study notes: options are sorted for parser emission, then marshalling-capable options are re-sorted back to original record ID order to preserve dependency topology; group flags/visibility are merged directly into each option’s emitted flags.

## `sources/llvm-project/llvm/utils/TableGen/OptionRSTEmitter.cpp`
- Purpose: `-gen-opt-rst` backend that renders `Option`/`OptionGroup` records into reStructuredText option documentation.
- Important symbols/configuration: `emitOptionRst()` groups options by `OptionGroup`, prints `.. option::` directives, emits metavariables, and appends allowed-values prose when `Values` is set.
- Dependencies: `Common/OptEmitter.h` for option ordering, `StringMap`, TableGen `Record` APIs.
- Integration role: documentation-only generator; it does not emit parser/runtime tables.
- Risks: only the first prefix is shown for multi-prefix options; group iteration follows `StringMap` ordering rather than manifest/source order; help text is normalized by appending a trailing period when missing.
- Study notes: ungrouped options are placed under an `OPTIONS` section; if `MetaVarName` is absent but `Values` exists, the emitter synthesizes `<value>`.

## `sources/llvm-project/llvm/utils/TableGen/PseudoLoweringEmitter.cpp`
- Purpose: `-gen-pseudo-lowering` backend that generates `AsmPrinter::lowerPseudoInstExpansion` for lowering pseudo `MachineInstr`s to concrete `MCInst`s.
- Important symbols/configuration: `OpData` union with `MapKind { Operand, Imm, Reg }`, `PseudoExpansion`, `addOperandMapping()`, `evaluateExpansion()`, `emitLoweringEmitter()`.
- Dependencies: `CodeGenInstruction`, `CodeGenTarget`, `IndexedMap`, `StringMap`, TGTimer, TableGen error/reporting utilities.
- Integration role: scans `PseudoInstExpansion`/`Instruction` records, validates `ResultInst` DAGs, and emits one opcode-switch lowering fragment for the target `AsmPrinter`.
- Risks: only single-instruction expansions are supported; destination instructions cannot be pseudo or codegen-only; operand name/type/suboperand mismatches are fatal; unsupported DAG arg kinds hit `llvm_unreachable`.
- Study notes: `zero_reg` is treated specially and emitted as register `0`; `RegisterByHwMode` lowers via a runtime hw-mode resolver; variadic destination instructions append remaining source operands after the mapped fixed operands.

## `sources/llvm-project/llvm/utils/TableGen/RegisterBankEmitter.cpp`
- Purpose: `-gen-register-bank` backend that emits register-bank IDs, coverage masks, size tables, and `RegisterBankInfo` glue for GlobalISel.
- Important symbols/configuration: local `RegisterBank` wrapper, `visitRegisterBankClasses()` traversal, `emitHeader()`, `emitBaseClassDefinition()`, `emitBaseClassImplementation()`.
- Dependencies: `CodeGenRegisters`, `CodeGenTarget`, `InfoByHwMode`, `BitVector`, `MathExtras`, TGTimer.
- Integration role: emits `GET_REGBANK_DECLARATIONS`, `GET_TARGET_REGBANK_CLASS`, and `GET_TARGET_REGBANK_IMPL` fragments for `<Target>GenRegisterBankInfo`.
- Risks: ambiguous or missing regclass-to-bank mappings are encoded as `InvalidRegBankID`; bank/class name collisions only warn even though they can make MIR ambiguous; bank “size” is derived from the largest spill size in the bank, not a true register-width model.
- Study notes: membership expansion includes explicit classes, subclasses, and compatible subreg-classes; coverage arrays are bitsets over register-class enum values; the constructor asserts emitted bank indices match their declared IDs.

## `sources/llvm-project/llvm/utils/TableGen/RegisterInfoEmitter.cpp`
- Purpose: `-gen-register-info` multifile backend generating register enums, MC register descriptors, target register classes/info, DWARF mappings, pressure-set data, subregister composition helpers, and callee-saved masks.
- Important symbols/configuration: `RegisterInfoEmitter`, CLI flag `RegisterInfoDebug`, staged outputs `runEnums()`, `runMCDesc()`, `runTargetHeader()`, `runTargetDesc()`, plus helpers `EmitRegMappingTables()`, `EmitRegMapping()`, `EmitRegUnitPressure()`, `emitComposeSubRegIndices()`, `emitComposeSubRegIndexLaneMask()`, `debugDump()`.
- Dependencies: `CodeGenRegBank`, `CodeGenHwModes`, `SequenceToOffsetTable`, `SetTheory`, `LaneBitmask`, `MVT`, many LLVM ADT containers; constructor calls `RegBank.computeDerivedInfo()`.
- Integration role: returns four generated files: `Enums.inc`, `MCDesc.inc`, `Header.inc`, `TargetDesc.inc`; these define `MCRegisterInfo` tables/init, `TargetRegisterInfo` subclass overrides, register-class instances, mapping tables, and register category helpers.
- Risks: many encodings assume 16-bit/packed-table limits; duplicate DWARF assignments only warn; subregister composition tables can grow dense for complex targets; category-driven helpers return `false` when the corresponding category is absent.
- Study notes: sequence tables aggressively pool suffixes/offsets for subregs, superregs, regunits, and VT lists; callee-saved masks include `OtherPreserved` plus all constant physical registers; minimal physreg-class mapping and base-class mapping are emitted separately.

## `sources/llvm-project/llvm/utils/TableGen/SDNodeInfoEmitter.cpp`
- Purpose: `-gen-sd-node-info` backend that emits target SDNode enum values and compact `SDNodeInfo` descriptor tables.
- Important symbols/configuration: CLI options `sdnode-namespace` and `warn-on-skipped-nodes`; `NodesByName` groups nodes by enum suffix; `haveCompatibleDescriptions()` filters groups; `emitEnum()`, `emitNodeNames()`, `emitTypeConstraints()`, `emitDescs()`.
- Dependencies: `CodeGenDAGPatterns` for `SDNodeInfo`, `CodeGenTarget`, `StringToOffsetTable`, `SequenceToOffsetTable`.
- Integration role: emits `GET_SDNODE_ENUM` and `GET_SDNODE_DESC` fragments, including node-name strings, `VTByHwMode` data, `SDTypeConstraint` pools, `SDNodeDesc[]`, and a static `SDNodeInfo` instance.
- Risks: nodes with the same enum name but incompatible prototypes/selected flags are dropped entirely; nodes with differing type constraints are kept but emitted as unconstrained; malformed namespace-qualified enum names are skipped.
- Study notes: compatibility intentionally ignores non-constraint properties like associative/commutative flags; constraint sequences are reversed before pooling to improve suffix-sharing in `SequenceToOffsetTable`.

## `sources/llvm-project/llvm/utils/TableGen/SearchableTableEmitter.cpp`
- Purpose: `-gen-searchable-tables` backend that emits generic constexpr tables plus lookup functions, using either dense direct indexing or binary search.
- Important symbols/configuration: `GenericEnum`, `GenericField`, `SearchIndex`, `GenericTable`; core helpers `primaryRepresentation()`, `compareBy()`, `parseSearchIndex()`, `collectEnumEntries()`, `collectTableEntries()`, `emitLookupFunction()`.
- Dependencies: optional `CodeGenTarget` for `Instruction`/`Intrinsic` handling, `CodeGenIntrinsics`, `MapVector`, `DenseMap`, `Record` parsing.
- Integration role: supports modern `GenericEnum`/`GenericTable`/`SearchIndex` records and legacy `SearchableTable` subclasses; emits `GET_<GUARD>_DECL` / `GET_<GUARD>_IMPL` blocks and trailing `#undef`s.
- Risks: unsupported field types or bad `TypeOf_*` annotations are fatal; case-insensitive string handling forbids primary-key string lookups and forces secondary indices; dense direct lookup only applies to single-field contiguous numeric/enum/instruction keys; instruction ordering explicitly does not fully handle predefined instructions.
- Study notes: secondary indices are emitted as `{key..., _index}` arrays pointing back into the primary table; enums default to sorted-name numbering when no explicit value field is provided; legacy searchable tables derive lookup methods from `SearchableFields`.
