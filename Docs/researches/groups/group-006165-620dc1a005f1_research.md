## `sources/llvm-project/llvm/include/llvm/AsmParser/LLParser.h`
- Purpose: central declaration for the `.ll` text parser; owns lexer state, module/index targets, forward-reference tables, and the full parse surface for module, summary-index, type, metadata, function, and instruction grammar.
- Important symbols: `ValID` is the parser’s untyped value reference carrier for locals/globals, literals, constants, inline asm, and struct constants; `LLParser` exposes `Run`, `parseStandaloneConstantValue`, `parseTypeAtBeginning`, and `parseDIExpressionBodyAtBeginning`; nested `PerFunctionState` tracks per-function numbered values, forward refs, and basic blocks.
- Configuration/state: dual lexers (`OPLex`, `Lex`) suggest parsing decisions depend on opaque-pointer handling; `UpgradeDebugInfo`, `SeenNewDbgInfoFormat`, and `SeenOldDbgInfoFormat` gate debug-info upgrade/validation behavior; optional `SlotMapping` and `AsmParserContext` preserve naming/source-location context across parses.
- Dependencies: tightly coupled to LLVM IR classes (`Module`, `Function`, `Instruction`, `Metadata`, `Type`, `Attributes`, `ModuleSummaryIndex`) plus `LLLexer`, `NumberedValues`, and `AsmParserContext`.
- Integration role: this is the internal engine behind the public APIs declared in `Parser.h`; it also doubles as a summary-index parser, not just a module parser.
- Risks: extremely stateful header with many forward-reference maps and manual resolution paths; correctness depends on end-of-module/index validation and `PerFunctionState` cleanup; debug metadata handling is explicitly special-cased (`TempDIAssignIDAttachments`), which is a likely maintenance hotspot.
- Study notes: read this as a grammar map. The method groups reveal the supported language surface: top-level entities, summary index, types, constants/metadata, function headers/bodies, then per-instruction parsers.

## `sources/llvm-project/llvm/include/llvm/AsmParser/LLToken.h`
- Purpose: master token-kind enum for LLVM IR assembly lexing.
- Important symbols: `lltok::Kind` covers punctuation, keywords, calling conventions, attributes, memory-effect tokens, opcodes, metadata forms, summary-index keywords, and typed/value-carrying token classes like `LabelID`, `GlobalVar`, `Type`, `APFloat`, and `APSInt`.
- Configuration/data generation: attribute tokens are injected from `llvm/IR/Attributes.inc` via macro expansion, so token coverage tracks LLVM attribute definitions automatically.
- Dependencies: consumed by `LLLexer`/`LLParser`; coupled to IR concepts such as attributes, calling conventions, atomics, debug records, and summary-index syntax.
- Integration role: establishes the stable vocabulary between lexer and parser; parser helpers like `parseToken`, fast-math parsing, and instruction dispatch depend on these enum members.
- Risks: this enum is effectively ABI between lexer and parser internals; adding syntax requires coordinated lexer/parser changes, and token-name reuse already shows constraints (`kw_ninf` reused by nofpclass comments, etc.).
- Study notes: the ordering groups are useful: punctuation -> IR/module keywords -> attributes -> opcodes -> metadata -> summary index -> literal/token payload classes.

## `sources/llvm-project/llvm/include/llvm/AsmParser/NumberedValues.h`
- Purpose: tiny utility for mapping unnamed numeric IR slots to values while tracking the next legal slot number.
- Important symbols: `NumberedValues<T>` stores `DenseMap<unsigned, T> Vals` and `unsigned NextUnusedID`; API is `getNext()`, `get(ID)`, and `add(ID, V)`.
- Dependencies: only `llvm/ADT/DenseMap.h`; template is generic over stored pointer/value type.
- Integration role: reused by parser state for unnamed globals, local SSA values, and slot persistence (`LLParser`, `PerFunctionState`, `SlotMapping`).
- Risks: `add` asserts `ID >= NextUnusedID` and unconditionally advances `NextUnusedID = ID + 1`; this enforces monotonic insertion order and would reject out-of-order slot definitions in debug builds.
- Study notes: intentionally minimal; it is not a general bidirectional symbol table, only a sparse monotonic slot allocator/lookup.

## `sources/llvm-project/llvm/include/llvm/AsmParser/Parser.h`
- Purpose: public API surface for parsing LLVM textual assembly, summary indexes, standalone constants/types, and partial expressions.
- Important symbols: `parseAssemblyFile`, `parseAssemblyString`, `parseAssembly`, `parseAssemblyInto`; `ParsedModuleAndIndex`; summary-index variants; `parseConstantValue`, `parseType`, `parseTypeAtBeginning`, `parseDIExpressionBodyAtBeginning`.
- Configuration: `DataLayoutCallbackTy` allows callers to override or rewrite datalayout strings during parsing; optional `SlotMapping` and `AsmParserContext` let callers preserve slot/source mappings.
- Dependencies: forward declarations for IR and diagnostics types; includes `AsmParserContext.h` and uses `function_ref` plus `std::optional<std::string>` callback semantics.
- Integration role: boundary between clients and `lib/AsmParser`; most consumers should enter here rather than instantiate `LLParser` directly.
- Risks: comments explicitly note parsing does not verify semantic validity; users must run the verifier separately. The `NoUpgradeDebugInfo` entry point is intentionally unsafe and only for `llvm-as` testing.
- Study notes: `parseAssemblyInto` is the lowest-level incremental interface; the rest are convenience wrappers around memory-buffer based parsing.

## `sources/llvm-project/llvm/include/llvm/AsmParser/SlotMapping.h`
- Purpose: serializable snapshot of parser slot/name state so textual references can be parsed outside the original module body.
- Important symbols: `SlotMapping` stores `GlobalValues`, `MetadataNodes`, `NamedTypes`, and numbered `Types`.
- Dependencies: `NumberedValues`, `TrackingMDRef`, `StringMap`, and standard maps.
- Integration role: passed into parser entry points in `Parser.h` and restored inside `LLParser` to resolve `%0`/`@1`/`!2`-style references consistently across separate parse operations.
- Risks: only captures a subset of parser state visible here; callers must understand it is for unnamed globals/types/metadata plus named types, not arbitrary function-local state.
- Study notes: this is the persistence companion to `NumberedValues`; useful when embedding the parser in tools that parse fragments, constants, or types against an existing module context.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/AMDGPUMetadataVerifier.h`
- Purpose: declares a verifier/coercer for AMDGPU HSA metadata encoded as MsgPack.
- Important symbols: `AMDGPU::HSAMD::V3::MetadataVerifier` with `Strict` mode; internal helpers verify scalars, integers, arrays, map entries, kernel args, and kernels; public `verify(msgpack::DocNode&)`.
- Dependencies: `MsgPackReader.h` node types, `function_ref`, `StringRef`, and `std::optional`.
- Integration role: validation layer between raw MsgPack metadata and AMDGPU consumers; non-strict mode can normalize untyped metadata into expected shapes.
- Risks: behavior differs materially by `Strict`; callers need to know whether coercion is acceptable. Since helpers mutate `DocNode &`, verification may also normalize data, not just inspect it.
- Study notes: the header shows schema granularity: map-entry validation is key-based and kernel-centric, so the effective schema is hard-coded in the implementation rather than expressed declaratively here.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/COFF.h`
- Purpose: broad constant/structure catalog for COFF/PE/Win32 binary formats used across LLVM object, linker, and toolchain code.
- Important symbols: file/header structs (`header`, `BigObjHeader`, `DOSHeader`, `PE32Header`, `DataDirectory`), symbol/section/relocation structs, machine/characteristic/relocation enums, import-related structs, `GuardFlags`, `Feat00Flags`, and helpers like `isArm64EC`, `isAnyArm64`, `is64Bit`, `isReservedSectionNumber`, `encodeSectionName`.
- Dependencies: only low-level support headers and integer types; designed as a lightweight binary-layout definition header.
- Integration role: shared source of truth for COFF field layouts and numeric constants; many of these structs are wire-format representations and therefore ABI-sensitive.
- Risks: layout correctness is critical. The header uses raw POD structs without packing annotations here, so it relies on field ordering/types matching the spec exactly. Consumers must also handle endian and file-bounds validation elsewhere.
- Study notes: this file is split between object-file COFF and full PE image metadata. The helper methods on import-table entries are small but reveal intended field interpretation patterns.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainer.h`
- Purpose: definition hub for the DXContainer/DXBC binary format, DXIL program headers, root-signature structures, PSV metadata, and related enum utilities.
- Important symbols: container structs (`Header`, `PartHeader`, `BitcodeHeader`, `ProgramHeader`), `PartType`, `FeatureFlags`, root-signature enums and accessors, PSV stage/resource/signature structs across versions (`PSV::v0`..`v3`), `RTS0` root-signature structs across versions, `CompilerVersionHeader`, plus helpers like `parsePartType`, `isDebugProgramPart`, `getShaderStage`.
- Configuration/data generation: many enums are generated from `DXContainerConstants.def`; bitmask enums use LLVM’s bitmask helpers and accessor tables return `ArrayRef<EnumEntry<...>>`.
- Dependencies: `DXContainerConstants.def`, `DXILABI.h`, `Triple`, byte-swap helpers, and LLVM error/enum infrastructure.
- Integration role: shared schema for reading/writing DXIL containers and interpreting shader metadata; `swapBytes()` methods show this header is meant for direct binary deserialization with explicit endianness correction.
- Risks: versioned structs (`v0`/`v1`/`v2`/`v3`, `RTS0::v1`/`v2`/`v3`) make compatibility handling nontrivial. Several unions require stage/version context to interpret safely, and there are validation helpers because raw numeric values are not self-authenticating.
- Study notes: the file separates container framing, shader metadata, and root-signature payloads cleanly. Follow the `swapBytes()` methods to see which fields are serialized and how callers are expected to consume them.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DXContainerConstants.def`
- Purpose: X-macro database for DXContainer-related enums, flags, and descriptive value sets.
- Important symbols/configuration: lists for `CONTAINER_PART`, `SHADER_FEATURE_FLAG`, root-signature flags, descriptor/range/static-sampler flags, parameter kinds, shader visibility, sampler filters, address modes, comparison funcs, border colors, DXIL module flags, PSV semantic/component/resource enums, and compiler version flags.
- Dependencies: included multiple times under different macro definitions by `DXContainer.h`; comments document external provenance from D3D12 and DXC.
- Integration role: prevents duplicated numeric tables across enum declarations, string tables, validators, and other generated helpers.
- Risks: numeric values are protocol-level constants. Any edit changes binary/tooling interoperability. There is at least one visibly duplicated semantic value (`CullPrimitive` and `Invalid` both at `30`), which may be intentional for sentinel behavior but is worth verifying in implementation.
- Study notes: this file is authoritative data, not logic. Read it alongside the consuming enum definitions in `DXContainer.h` to understand how the X-macro expansion is used.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Dwarf.def`
- Purpose: master X-macro table for DWARF tags, attributes, forms, operations, languages, sections, vendor extensions, LLVM-specific extensions, and related metadata.
- Important symbols/configuration: requires at least one `HANDLE_DW_*` macro to be defined; supplies fallback empty macro definitions for many categories; ends by undefining all handler macros. Content spans standard DWARF plus many vendor namespaces and LLVM private extensions.
- Dependencies: consumed by `Dwarf.h` and other codegen/stringification/version/vendor tables; also references AMDGPU address-space constants via predicate macros in some inclusion contexts.
- Integration role: single source of truth for enum generation, stringification, versioning, and vendor attribution across LLVM’s DWARF support.
- Risks: extremely high fan-out. Changing one entry affects multiple generated enums and helper tables. Macro contract is strict; incorrect include setup triggers a compile-time error.
- Study notes: this file encodes both data and metadata about data: each entry usually carries numeric ID, symbolic name, version, vendor, and sometimes semantic kind or predicates.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/Dwarf.h`
- Purpose: public DWARF constants/utility API built on `Dwarf.def`, including enums, conversions, predicates, formatting/parsing hooks, and form/layout helpers.
- Important symbols: large enum families (`Tag`, `Attribute`, `Form`, `LocationAtom`, `SourceLanguage`, `CallingConvention`, etc.), language conversion helpers `toDW_LANG`/`toDW_LNAME`, classification helpers (`isCPlusPlus`, `isFortran`, `isC`), `FormParams`, form-size/version/vendor query APIs, stringification/parsing APIs, and `format_provider` specialization for DWARF enums.
- Dependencies: `Dwarf.def`, AMDGPU address-space support, target `Triple`, formatting/error-handling support.
- Integration role: the typed facade over the raw DWARF tables; consumers use this instead of including `Dwarf.def` directly for most logic.
- Risks: many switch-based helpers deliberately enumerate every language/tag family to get compiler warnings on extension, so maintenance burden is high but intentional. The header mixes stable standard constants with LLVM-private opcodes and extensions, so callers must distinguish portable from LLVM-specific values.
- Study notes: `FormParams` and `getFixedFormByteSize` are the practical pieces for binary readers/writers; the language conversion helpers capture LLVM’s current mapping between DWARF v5 and draft v6 language encodings.

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/DynamicTags.def`
- Purpose: X-macro database for ELF dynamic table tags, including generic, Android, GNU, Solaris, and architecture-specific entries.
- Important symbols/configuration: requires `DYNAMIC_TAG`; optional override macros for AArch64, Hexagon, MIPS, PPC, PPC64, RISC-V, SPARC, and marker tags; defines core tags (`NEEDED`, `RELA`, `RUNPATH`, etc.), RELR/CREL-related tags, versioning tags, and large MIPS-specific ranges.
- Dependencies: intended for repeated inclusion under different macro expansions; cleans up helper macros at the end.
- Integration role: centralizes numeric `DT_*` values for enum/string-table generation and avoids duplicated architecture-specific lists.
- Risks: values here are ABI constants for ELF tooling. Comments note experimental status for some entries (`CREL`, Android RELR), so downstream consumers must treat them carefully for compatibility.
- Study notes: the split between `DYNAMIC_TAG`, `*_DYNAMIC_TAG`, and `DYNAMIC_TAG_MARKER` is the key design point; it lets consumers preserve architecture/marker distinctions when generating code.
