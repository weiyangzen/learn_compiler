## `sources/llvm-project/llvm/utils/TableGen/AsmWriterEmitter.cpp`
- Purpose: TableGen backend for `gen-asm-writer`; builds target asm-printer source by generating `getMnemonic`, `printInstruction`, register-name lookup, and alias-printing support from `CodeGenTarget` / `AsmWriterInst` data.
- Important symbols: `AsmWriterEmitter`, `EmitGetMnemonic`, `EmitPrintInstruction`, `EmitGetRegisterName`, `EmitPrintAliasInstruction`, `FindUniqueOperandCommands`, `EmitInstructions`, `PrintCases`; `IAPrinter` encodes alias conditions and operand substitutions into compact string payloads.
- Dependencies/integration/risk/study notes: relies heavily on `SequenceToOffsetTable`, `CodeGenInstruction`, `CodeGenInstAlias`, `RegisterByHwMode`, `MCOperandPredicate`, and target `AsmWriter` record fields such as `AsmWriterClassName`, `Variant`, `PassSubtarget`; code-size reduction comes from 64-bit packed opcode info plus shared string tables; risks are dense bit packing limits, alias ambiguity removal, fallback switch emission for non-packed operands, and many fatal paths when records are inconsistent.

## `sources/llvm-project/llvm/utils/TableGen/Basic/ARMTargetDefEmitter.cpp`
- Purpose: `gen-arm-target-def` backend emitting shared ARM/AArch64 architecture, extension, FMV, CPU, and alias metadata for parsers/backends.
- Important symbols: `collectImpliedFeatures`, `checkFeatureTree`, `emitARMTargetDef`; generated blocks are gated by macros such as `EMIT_ARCHEXTKIND_ENUM`, `EMIT_EXTENSIONS`, `EMIT_FMV_INFO`, `EMIT_EXTENSION_DEPENDENCIES`, `EMIT_ARCHITECTURES`, `EMIT_CPU_ALIAS`, `EMIT_CPU_INFO`.
- Dependencies/integration/risk/study notes: consumes `SubtargetFeature`, `Extension`, `Architecture64`, `ProcessorModel`, `ProcessorAlias`, `FMVExtension`; validates default-extension closure and alias consistency, sorts extensions alphabetically, and emits `ArchInfo`/`ExtensionBitset` initializers; risk areas are recursive implied-feature traversal, special-case hacks (`AEK_RCPC` -> `AEK_RCPC3`, `"generic"`, `"apple-latest"`), and hard failures if profiles or architecture feature lists are malformed.

## `sources/llvm-project/llvm/utils/TableGen/Basic/Attributes.cpp`
- Purpose: `gen-attrs` backend generating attribute name macros, enum ranges, function-attribute compatibility helpers, and property tables from attribute records.
- Important symbols: `Attributes::emitTargetIndependentNames`, `emitFnAttrCompatCheck`, `emitAttributeProperties`; macro-controlled outputs include `GET_ATTR_NAMES`, `GET_ATTR_ENUM`, `GET_ATTR_COMPAT_FUNC`, `GET_ATTR_PROP_TABLE`.
- Dependencies/integration/risk/study notes: reads `EnumAttr`, `TypeAttr`, `IntAttr`, `ConstantRangeAttr`, `ConstantRangeListAttr`, `StrBoolAttr`, `ComplexStrAttr`, plus `CompatRule`/`MergeRule`; preserves the attribute ordering expected by `llvm::Attribute::operator<`; risk is schema misuse, especially invalid property combinations (`IntersectAnd` only on enum attrs, `IntersectMin` only on int attrs).

## `sources/llvm-project/llvm/utils/TableGen/Basic/CMakeLists.txt`
- Purpose: defines the minimal `LLVMTableGenBasic` object library used by `llvm-min-tablegen`.
- Important symbols/config: `LLVM_LINK_COMPONENTS` limited to `Support` and `TableGen`; sources include emitters such as `ARMTargetDefEmitter.cpp`, `Attributes.cpp`, `DirectiveEmitter.cpp`, `IntrinsicEmitter.cpp`, `RISCVTargetDefEmitter.cpp`, `RuntimeLibcallsEmitter.cpp`, `TargetFeaturesEmitter.cpp`, and support code like `CodeGenIntrinsics.cpp`.
- Dependencies/integration/risk/study notes: `target_include_directories` exports parent directory as `Basic/*`; comments explicitly constrain dependencies to keep this library small and independent of `vt_gen`; risk is accidental dependency growth breaking the “minimal tblgen” boundary.

## `sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.cpp`
- Purpose: parses `Intrinsic` records into validated `CodeGenIntrinsic` objects and builds sorted target-grouped intrinsic tables.
- Important symbols: `CodeGenIntrinsicContext`, `CodeGenIntrinsicTable`, `CodeGenIntrinsicMap`, `CodeGenIntrinsic::setProperty`, `setDefaultProperties`, `getValueAsIRMemLocation`, `CheckDuplicateIntrinsics`, `CheckTargetIndependentIntrinsics`, `CheckOverloadSuffixConflicts`, `doesSuffixLookLikeMangledType`.
- Dependencies/integration/risk/study notes: depends on `RecordKeeper`, `SDNodeProperties`, `MemoryEffects`, overload/type-info records, and intrinsic property defs; enforces name/prefix rules, overload index validity, return/parameter constraints, and argument pretty-printer metadata; notable risks are subtle overload-suffix conflicts, property-order-sensitive memory effect composition, and many fatal validations intended to stop malformed `.td` schemas early.

## `sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.h`
- Purpose: public support layer for intrinsic-related TableGen backends.
- Important symbols: `CodeGenIntrinsic` with signature, memory effects, boolean flags, `ArgAttrKind`, `ArgAttribute`, `PrettyPrintArgInfo`; container helpers `CodeGenIntrinsicTable` and `CodeGenIntrinsicMap`.
- Dependencies/integration/risk/study notes: ties intrinsic parsing to `SDNodeProperties`, `DenseMap`, `SmallVector`, and LLVM mod/ref enums; this header defines the data contract consumed by `IntrinsicEmitter.cpp` and other emitters; study focus should be on index conventions (`ArgumentAttributes`, pretty-print arg indices) and how per-record flags map onto emitted IR metadata.

## `sources/llvm-project/llvm/utils/TableGen/Basic/DirectiveEmitter.cpp`
- Purpose: paired `gen-directive-decl` / `gen-directive-impl` backend for directive languages; emits enums, lookups, clause validation, leaf-construct tables, and frontend-specific glue for LLVM/Flang/Clang.
- Important symbols: `DirectiveLanguage::HasValidityErrors`, `generateEnumClass`, `generateEnumBitmask`, `generateGetKind`, `generateGetName`, `generateIsAllowedClause`, `emitLeafTable`, `generateDirectiveClauseSets`, `generateFlangClausesParser`, `emitDirectivesBasicImpl`.
- Dependencies/integration/risk/study notes: consumes `DirectiveLanguage`, `Directive`, `Clause`, `VersionedClause`, `Spelling`, and frontend metadata fields; outputs many macro-gated fragments (`GEN_DIRECTIVES_IMPL`, `GEN_FLANG_*`, `GEN_CLANG_*`); main risks are duplicate clause declarations, default-spelling/default-value requirements, association reduction errors for compound directives, and versioned spelling/leaf-table behavior that is sensitive to record ordering and naming.

## `sources/llvm-project/llvm/utils/TableGen/Basic/IntrinsicEmitter.cpp`
- Purpose: `gen-intrinsic-enums` and `gen-intrinsic-impl` backend generating intrinsic enums, type-signature encodings, name/target tables, attribute builders, pretty-printer hooks, and builtin-to-intrinsic maps.
- Important symbols: `IntrinsicEmitter::EmitEnumInfo`, `EmitIITInfo`, `EmitTargetInfo`, `EmitIntrinsicToNameTable`, `EmitGenerator`, `EmitAttributes`, `EmitPrettyPrintArguments`, `EmitIntrinsicToBuiltinMap`, plus `ComputeTypeSignature` and `encodePacked`.
- Dependencies/integration/risk/study notes: built on `CodeGenIntrinsicTable`, `SequenceToOffsetTable`, `StringToOffsetTable`, `MemoryEffects`, and command-line option `-intrinsic-prefix`; uses compact fixed or long IIT encodings, deduplicated attribute sets, and sorted builtin lookup tables; risks include packing-width limits, exact ordering requirements for enum IDs and binary search, and correctness of builtin common-prefix stripping.

## `sources/llvm-project/llvm/utils/TableGen/Basic/RISCVTargetDefEmitter.cpp`
- Purpose: `gen-riscv-target-def` backend emitting RISC-V extension/profile/processor/tune-feature data for parser and ISA-info consumers.
- Important symbols: `emitRISCVExtensions`, `emitImpliedExtensionTable`, `printMArch`, `emitRISCVProfiles`, `emitRISCVProcs`, `emitRISCVExtensionBitmask`, `emitRISCVTuneFeatures`, `emitRISCVConfigurableTuneFeatures`.
- Dependencies/integration/risk/study notes: reads `RISCVExtension`, `RISCVProfile`, processor model/tune-feature records, and uses `RISCVISAUtils::OrderedExtensionMap` plus `StringToOffsetTable`; generated outputs are macro-gated (`GET_SUPPORTED_EXTENSIONS`, `GET_SUPPORTED_PROFILES`, `GET_TUNE_FEATURES`, etc.); risks are duplicate tune directives, XLen inference assumptions in `printMArch`, bitmask uniqueness enforced only under `NDEBUG`, and the apparent emission bug where configurable tune features write two opening records per feature without a visible close in this snippet.

## `sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcalls.cpp`
- Purpose: constructs in-memory representations of runtime-libcall definitions and implementations, including default implementation mapping and set-theory expansion support.
- Important symbols: `RuntimeLibcalls::RuntimeLibcalls`, `LibcallPredicateExpander::expand`; maps include `Def2RuntimeLibcall`, `Def2RuntimeLibcallImpl`, and `LibCallToDefaultImpl`.
- Dependencies/integration/risk/study notes: depends on `RuntimeLibcalls.h`, `RecordKeeper`, `SetTheory`, and `AvailabilityPredicate`; implementations are sorted by function name then record name for deterministic enum assignment; risks are duplicate/default inconsistencies and explicitly unhandled nested predicate combination cases reported via `PrintError`.

## `sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcalls.h`
- Purpose: declarations for runtime-libcall metadata wrappers and predicate utilities shared by the emitter.
- Important symbols: `AvailabilityPredicate`, `LibcallPredicateExpander`, `RuntimeLibcall`, `RuntimeLibcallImpl`, `LibcallsWithCC`, `RuntimeLibcalls`.
- Dependencies/integration/risk/study notes: wraps raw `Record` access behind emit helpers like `emitEnumEntry`, `emitSetImplCall`, `emitTableEntry`; `RuntimeLibcallImpl::emitSetCallingConv` is a stub here, so calling-convention behavior is handled elsewhere; study focus should be on enum/value ownership and the record-to-wrapper maps that the emitter later relies on.

## `sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcallsEmitter.cpp`
- Purpose: `gen-runtime-libcalls` backend generating runtime-libcall enums, string tables, perfect-hash lookup by implementation name, reverse mappings, and target runtime-library selection code.
- Important symbols: `RuntimeLibcallEmitter`, `PredicateWithCC`, `emitGetRuntimeLibcallEnum`, `emitGetInitRuntimeLibcallNames`, `emitNameMatchHashTable`, `computePerfectHashParameters`, `constructPerfectHashTable`, `emitSystemRuntimeLibrarySetCalls`.
- Dependencies/integration/risk/study notes: relies on `RuntimeLibcalls`, `SetTheory`, `StringToOffsetTable`, `xxh3_64bits`, and record-driven predicates/calling conventions; perfect-hash lookup is collision-bounded rather than mathematically perfect, with a fast size precheck for misses; risks include conflicting implementations for the same provided libcall, fragile predicate/CC grouping, and emitted control flow that depends on top-level and subset predicates being mutually coherent.

## `sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.cpp`
- Purpose: converts `Properties` lists on SD pattern operator records into a packed bitmask.
- Important symbols: `parseSDPatternOperatorProperties`; uses `StringSwitch` over names like `SDNPCommutative`, `SDNPMayLoad`, `SDNPMemOperand`, `SDNPVariadic`.
- Dependencies/integration/risk/study notes: paired directly with `SDNodeProperties.h` enum values and reused by intrinsic parsing; failure mode is strict `PrintFatalError` on unknown property names, so enum/string drift would break code generation immediately.

## `sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.h`
- Purpose: defines the `SDNP` bit positions and parser declaration for SelectionDAG node properties.
- Important symbols: `enum SDNP` and `parseSDPatternOperatorProperties`.
- Dependencies/integration/risk/study notes: correctness depends on synchronization with the string cases in `SDNodeProperties.cpp`; emitted/consuming code assumes these enum ordinals are stable bit indices.

## `sources/llvm-project/llvm/utils/TableGen/Basic/SequenceToOffsetTable.h`
- Purpose: generic compression utility for emitting many terminated sequences into one array while reusing suffix storage.
- Important symbols: template `SequenceToOffsetTable<SeqT, Less>`, `add`, `layout`, `get`, `emitStringLiteralDef`, `emit`; ordering is managed by `SeqLess`, suffix detection by `isSuffix`.
- Dependencies/integration/risk/study notes: used visibly by asm-writer, intrinsic, and target-library-info emitters; layout must happen exactly once after all `add` calls, and `get` requires the queried sequence to have been added or be a suffix of one that was; risk is subtle misuse of the add/layout lifecycle or assumptions about terminator/default element behavior.

## `sources/llvm-project/llvm/utils/TableGen/Basic/TableGen.cpp`
- Purpose: top-level shared `tblgen_main` implementation and a few generic backends for printing records/enums/sets.
- Important symbols/config: CLI options `-class`, backend registrations in static `TableGen::Emitter::Opt X[]`, `tblgen_main`, helper emitters `printRecords`, `printEnums`, `printSets`.
- Dependencies/integration/risk/study notes: wires into `TableGenMain`, `SetTheory`, and `InitLLVM`; also disables LeakSanitizer via `__lsan_is_turned_off`; integration role is process entry for both `llvm-tblgen` and `llvm-min-tblgen`, with minimal logic beyond backend dispatch.

## `sources/llvm-project/llvm/utils/TableGen/Basic/TableGen.h`
- Purpose: tiny shared declaration surface for the top-level TableGen entry point.
- Important symbols: `int tblgen_main(int argc, char **argv);`
- Dependencies/integration/risk/study notes: intentionally minimal; it is the bridge between shared basic library code and executable frontends.

## `sources/llvm-project/llvm/utils/TableGen/Basic/TargetFeaturesEmitter.cpp`
- Purpose: `gen-target-features` backend emitting target subtarget-feature enums and sorted key/value tables for features and processors.
- Important symbols: `TargetFeaturesEmitter`, constructor validation of single `Target`, `enumeration`, `printFeatureMask`, `printFeatureKeyValues`, `printCPUKeyValues`, `run`.
- Dependencies/integration/risk/study notes: depends on `SubtargetFeature`, `Processor`, `BasicSubtargetFeatureKV`, `BasicSubtargetSubTypeKV`, and constants like `MAX_SUBTARGET_FEATURES` / `MAX_SUBTARGET_WORDS`; feature masks are fixed-size bitsets, so record count limits are enforced; risk lies in reliance on record order for enum numbering and on sorted string-key tables for downstream lookup.

## `sources/llvm-project/llvm/utils/TableGen/Basic/TargetFeaturesEmitter.h`
- Purpose: declarations for `TargetFeaturesEmitter` and associated type aliases/helpers.
- Important symbols: `LessRecordFieldFieldName`, `FeatureMapTy`, `TargetFeaturesEmitter` method declarations.
- Dependencies/integration/risk/study notes: header exposes the emitter contract used by the backend registration in `.cpp`; notable issue in the visible snippet is naming inconsistency between `LessRecordFieldFieldName` here and `LessRecordFieldName()` usage in the implementation, which is worth checking elsewhere before assuming this file compiles in isolation.

## `sources/llvm-project/llvm/utils/TableGen/Basic/TargetLibraryInfoEmitter.cpp`
- Purpose: `gen-target-library-info` backend generating `LibFunc` enums plus compressed string/signature tables for target library calls.
- Important symbols: `TargetLibraryInfoEmitter`, `emitTargetLibraryInfoEnum`, `emitTargetLibraryInfoStringTable`, `emitTargetLibraryInfoSignatureTable`.
- Dependencies/integration/risk/study notes: uses `StringToOffsetTable`, `SequenceToOffsetTable`, `SetTheory` includes, and `TargetLibCall` / `FuncArgType` records; preserves input order by sorting on record ID, deduplicates signatures via shared offsets, and emits both implementation declarations and definitions via macro gates; risk areas are ABI sensitivity of enum order and correctness of signature canonicalization, especially the special `NoFuncArgType` / `Void` baseline.
