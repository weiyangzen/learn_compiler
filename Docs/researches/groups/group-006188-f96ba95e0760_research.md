## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeRawSymbol.h`
Base native implementation of `IPDBRawSymbol`; it defines the full raw PDB symbol query surface and stores the shared identity state `Session`, `Tag`, and `SymbolId`. Key points are the `initialize()` hook used by `SymbolCache`, the many overridable accessors/finders, and the `dump` interface for structural inspection. Dependencies are the generic PDB interfaces plus `NativeSession`; integration-wise this is the abstraction every native symbol subclass hangs off. Risk/study note: most methods are declared but not specialized here, so default/unsupported-property behavior lives elsewhere and is central to correctness.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSession.h`
Concrete `IPDBSession` for LLVM’s native PDB reader; it is the top-level façade for opening PDB/EXE inputs, symbol lookup, line lookup, source-file lookup, and table enumeration. Important members are owned `PDBFile`, `BumpPtrAllocator`, `SymbolCache`, the cached global scope id `ExeSymbol`, `LoadAddress`, and the `IntervalMap` from VA ranges to module indices. Dependencies include `PDBFile`, `SymbolCache`, DBI/module stream types, and `IPDBSession`; integration-wise this is the anchor object used by raw symbols and higher-level `PDBSymbol` wrappers. Risk/study note: address translation and module-range bookkeeping are subtle and correctness-sensitive, especially around load addresses and section contribution parsing.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSourceFile.h`
Native implementation of `IPDBSourceFile`, binding a PDB file id to a `codeview::FileChecksumEntry`. Important symbols are the stored `Session`, `FileId`, and value-copied `Checksum`, which back filename, checksum text/type, and compiland enumeration. It depends on CodeView checksum records and `NativeSession`; integration-wise it is the source-file object handed out by session/source-file queries and by `SymbolCache`. Risk/study note: checksum formatting and file-id identity are not shown here, so consumers should treat these accessors as thin wrappers over DBI/C13 data.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSymbolEnumerator.h`
Represents one enum constant as a native raw symbol. Key data are the owning `NativeTypeEnum &Parent` and copied `codeview::EnumeratorRecord Record`; overridden accessors expose name, value, type id, parent ids, data kind, and CV qualifier flags. Dependencies are `NativeRawSymbol`, `NativeTypeEnum`, and CodeView type records; integration-wise this is produced when enumerating children of enum types. Risk/study note: value conversion goes through `Variant`, so signedness and width handling matter.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeArray.h`
Native raw symbol for CodeView array types. Important fields are `Record` (`codeview::ArrayRecord`) and the owning type index `Index`; overridden methods expose element type, index type, qualifiers, element count, and byte length. It depends on `NativeRawSymbol` and CodeView type metadata; integration-wise it backs user-facing `PDBSymbolTypeArray`. Risk/study note: count/length semantics can differ for unusual CV array encodings, so callers should distinguish element count from byte size.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeBuiltin.h`
Represents builtin/simple types plus CV modifier flags. Important members are duplicated `Session`, `Mods`, `Type`, and `Length`; it overrides `getSymTag`, builtin type reporting, size, and CV const/volatile/unaligned qualifiers. Dependencies are minimal: `NativeRawSymbol`, `PDBTypes`, and CodeView modifier options. Integration role is as the native implementation of primitive PDB types and as the underlying type for enums and other constructs. Risk/study note: this class shadows `Session` even though the base already has one, which is easy to misuse in implementation.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeEnum.h`
Native raw symbol for enum types, including both full enum records and modified/unqualified wrappers. Key state is `Index`, optional `Record`, optional `Modifiers`, and optional backpointer `UnmodifiedType`; it also exposes child enumeration and underlying builtin-type access via `getUnderlyingBuiltinType()`. Dependencies include CodeView enum/modifier records and `NativeTypeBuiltin`; integration-wise it bridges CV enum storage to PDB enum symbol semantics. Risk/study note: the dual-constructor design means many accessors must branch on whether this object is a true enum record or a modifier view.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeFunctionSig.h`
Native representation of function-signature types for both free procedures and member functions. Important pieces are the `initialize()` hook, the tagged union of `ProcedureRecord`/`MemberFunctionRecord`, cached `ClassParentId`, `Index`, parsed `ArgList`, and `IsMemberFunction`; `initializeArgList` suggests post-construction type-collection work. Dependencies include CodeView procedure/member-function/arg-list records and `NativeRawSymbol`; integration-wise it is the source for function signature child argument symbols. Risk/study note: union lifetime management and delayed initialization are the main hazards.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypePointer.h`
Native raw symbol for pointer and reference types, with support for both simple and non-simple CodeView pointer encodings. Important fields are `TI` and optional `PointerRecord Record`; overrides expose pointee type, size, CV qualifiers, reference/rvalue-reference flags, member-pointer classification, and inheritance flavor for member pointers. Dependencies are CodeView type indices/records and `NativeRawSymbol`; integration-wise it backs `PDBSymbolTypePointer`. Risk/study note: behavior differs materially when `Record` is absent, so simple-type pointers likely use implicit decoding paths.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeTypedef.h`
Native raw symbol for typedef aliases backed by a `codeview::UDTSym`. Important surface is minimal: stored `Record`, name lookup, and aliased type id. Dependencies are `NativeRawSymbol` and CodeView symbol records; integration-wise this is the native layer behind `PDBSymbolTypeTypedef`. Risk/study note: this uses a symbol record rather than a type record, which is worth remembering when tracing where typedefs come from in PDB data.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeUDT.h`
Native raw symbol for class/struct/union UDTs plus modifier wrappers. Key fields are `Index`, optional `Class` or `Union`, optional `Modifiers`, `UnmodifiedType`, and a cached `TagRecord *Tag` used to unify access across class-like records. Dependencies are CodeView class/union/modifier records and `NativeRawSymbol`; integration-wise it implements most structural UDT queries later surfaced by `PDBSymbolTypeUDT` and layout helpers. Risk/study note: optional record storage plus raw `Tag` aliasing makes object-state invariants important.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeVTShape.h`
Native raw symbol for virtual-table shape metadata. Important members are `TI` and `VFTableShapeRecord Record`; accessors expose qualifier flags and entry count. Dependencies are CodeView vftable-shape records and `NativeRawSymbol`; integration-wise this is referenced by base-class and UDT symbols that need vftable layout metadata. Risk/study note: only shape/count information is present here, not actual slot targets.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBFile.h`
Low-level PDB/MSF container object implementing `msf::IMSFFile`. Important responsibilities include header parsing, stream-directory parsing, random stream creation, block I/O, and lazy access to major PDB streams (`Info`, `Dbi`, `Tpi`, `Ipi`, `Globals`, `Publics`, `Symbols`, `/names`, injected sources). Dependencies are MSF abstractions, binary streams, allocators, and raw stream classes; integration-wise `NativeSession` depends on this for all container-level access. Risk/study note: lazy stream caching and writable block operations imply tricky lifetime and consistency rules.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBFileBuilder.h`
Writer-side builder for constructing a PDB/MSF container and its core streams. Important state includes builders for MSF/Info/DBI/GSI/TPI/IPI, a `PDBStringTableBuilder`, named-stream tracking, and injected-source staging via `InjectedSourceDescriptor`, `InjectedSourceTable`, and commit helpers. Dependencies include hash tables, named streams, memory buffers, and stream-builder classes; integration-wise this is the assembly point for emitting a new PDB. Risk/study note: injected-source bookkeeping mixes string-table ids, normalized names, and content streams, so serialization order matters.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTable.h`
Reader for the `/names` stream. Important APIs expose header fields, string-by-id and id-by-string lookup, the raw id array, and the underlying `DebugStringTableSubsectionRef`; internal phases are `readHeader`, `readStrings`, `readHashTable`, and `readEpilogue`. Dependencies are binary stream readers, endian-aware arrays, and CodeView string-table helpers. Integration-wise this is used by `PDBFile` and other readers that need stable string ids. Risk/study note: the header stores raw pointers/references into stream-backed data, so lifetime depends on the backing stream remaining valid.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PDBStringTableBuilder.h`
Writer for the `/names` stream. Important pieces are `StringTableHashTraits`, id/string lookup, serialized-size calculation, and staged commit steps for header, strings, hash table, and epilogue; storage is a `DebugStringTableSubsection`. Dependencies are binary stream writers and CodeView string-table helpers; integration-wise `PDBFileBuilder` uses this to assign stable string ids across emitted streams. Risk/study note: hash-table serialization must stay format-compatible with `PDBStringTable::reload`.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PublicsStream.h`
Reader for the public-symbol stream, layered over `GlobalsStream` hashing infrastructure. Important members are `PublicsTable`, `AddressMap`, `ThunkMap`, `SectionOffsets`, and `Header`; `findByAddress` is the key lookup API and explicitly handles duplicate-address cases such as ICF. Dependencies include mapped block streams, `SymbolStream`, `PublicSym32`, and raw public-stream types. Integration-wise this supports fast public symbol resolution from addresses. Risk/study note: address maps return the first matching symbol only, so identical-code-folding ambiguity is a documented limitation.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawConstants.h`
Central constants/enums for raw PDB/MSF parsing and emission. It defines stream indices, version stamps (`PdbRaw_*Ver`), feature flags, debug-header kinds, and `OMFSegDescFlags` with LLVM bitmask support. Dependencies are light: `BitmaskEnum` and CodeView basics. Integration-wise these constants parameterize almost every raw reader/writer. Risk/study note: numeric values are part of on-disk ABI and must remain exact.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawError.h`
Error-domain extension for raw PDB parsing/writing. Important pieces are the `raw_error_code` enum, `RawErrCategory()`, `make_error_code`, and `RawError` as an `ErrorInfo<..., StringError>` specialization with a dedicated `ID`. Dependencies are LLVM `Error` support and standard `is_error_code_enum`. Integration-wise this gives raw PDB code a typed, category-aware failure mechanism. Risk/study note: callers need to preserve the distinction between structured `raw_error_code`s and generic string errors.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawTypes.h`
Defines the packed/raw structs that mirror DBI/TPI/GSI/string-table and source-header on-disk layouts. Important symbols include `SectionContrib`, `DbiStreamHeader`, `ModuleInfoHeader`, `PublicsStreamHeader`, `TpiStreamHeader`, `InfoStreamHeader`, `PDBStringTableHeader`, and injected-source headers, plus bitfield-mask helper structs like `DbiFlags` and `DbiBuildNo`. Dependencies are endian wrappers and CodeView GUID/type records; integration-wise this is the ABI contract for raw parsing and writing. Risk/study note: padding, field sizes, and explicit `static_assert`s show these layouts are serialization-critical.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/SymbolCache.h`
Core native symbol interning/cache layer. Important state includes the stable `Cache` of `NativeRawSymbol`s, maps from type indices/field-list members/global offsets/symbol-table offsets/addresses to `SymIndexId`, compiland/source-file caches, and line-table caches; key creation helpers are `createSymbol`, `createSymbolForType`, `createSimpleType`, and `getOrCreateFieldListMember`. Dependencies span `NativeSession`, DBI data, CodeView record deserialization, interval maps, and `PDBSymbol`; integration-wise nearly every symbol query funnels through this object. Risk/study note: id stability, deferred initialization, and mixed mutable caches make invariants and thread-safety assumptions important.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/SymbolStream.h`
Thin reader/writer for the symbol-record stream. Important APIs are `reload`, `readRecord(offset)`, `getSymbols(bool *HadError)`, and `commit`, with stored `CVSymbolArray SymbolRecords` and backing mapped stream. Dependencies are CodeView symbol arrays and mapped block streams. Integration-wise this is consumed by globals/publics/native symbol lookup code. Risk/study note: offset-based record access means callers must already understand stream-local symbol offsets.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiHashing.h`
Hash helpers for TPI/IPI type records. `hashTypeRecord` computes a type-record hash, while `TagRecordHash` bundles both full-record and forward-decl hashes for class/enum/union records using a small tagged union and `getRecord()`. Dependencies are CodeView type records and LLVM `Expected`; integration-wise this supports type lookup, deduplication, and forward-ref resolution. Risk/study note: the hand-rolled union in `TagRecordHash` needs careful lifetime handling in implementation.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStream.h`
Reader for TPI/IPI streams. Important state is the `TpiStreamHeader`, `CVTypeArray`, `LazyRandomTypeCollection`, type-record substream, optional hash stream data (`HashValues`, `TypeIndexOffsets`, `HashAdjusters`, `HashMap`), and query APIs like `findFullDeclForForwardRef`, `findRecordsByName`, `getType*`, and `supportsTypeLookup()`. Dependencies include `PDBFile`, CodeView types, binary substreams, and raw TPI constants. Integration-wise this is the type backbone for the native symbol cache. Risk/study note: type lookup can be unavailable or partially populated depending on hash-stream presence and validity.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/TpiStreamBuilder.h`
Writer for TPI/IPI streams. Important data are accumulated type-record buffers/hashes/index offsets, chosen `VerHeader`, and the allocated hash-stream index; public methods add records, finalize layout, compute serialized length, and commit to an MSF buffer. Dependencies are MSF builder/layout classes, binary stream refs, and CodeView type records. Integration-wise this is the emission counterpart to `TpiStream`. Risk/study note: record counts, byte sizes, and index-offset tables must stay synchronized exactly.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDB.h`
Minimal entry points for opening a PDB or an EXE and producing an `IPDBSession`. Important configuration is `PDB_ReaderType`, which selects between DIA and native backends. Dependencies are `IPDBSession`, `PDBTypes`, and LLVM `Error`; integration-wise this is the public API boundary for consumers that do not want backend-specific construction. Risk/study note: the comment says only DIA was supported when written, so backend availability/version skew should be checked in implementations.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBContext.h`
`DIContext` adapter for PDB-backed debug info. Important members are the owning `IPDBSession` and methods overriding line lookup, inlining lookup, locals lookup, and dumping; helper `getFunctionName` suggests symbol-level name decoration control. Dependencies are `DIContext`, COFF object files, and PDB session APIs. Integration-wise this lets generic LLVM debug-info consumers treat PDB similarly to DWARF. Risk/study note: this header shows PDB support is COFF-oriented, so object-format assumptions are part of the contract.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBExtras.h`
Formatting helpers for PDB enums, variants, versions, and tag statistics, plus generic `dumpSymbolField`. Important exports are many `operator<<` overloads and `dumpPDBSourceCompression`. Dependencies are `raw_ostream`, CodeView enums, and `PDBTypes`; integration-wise dumpers and symbol pretty-printers rely on this header. Risk/study note: output stability matters if tools/tests compare text dumps.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymDumper.h`
Abstract visitor-style dumper for user-facing `PDBSymbol` subclasses. It declares per-concrete-type `dump` methods plus `dumpRight` hooks for type spellings, and stores `RequireImpl` to control fallback behavior. Dependencies are `PDBTypes`, raw ostream forward declarations, and the symbol class family. Integration-wise each `PDBSymbol` delegates pretty-printing through this interface. Risk/study note: adding new symbol classes requires updating this surface to avoid silent generic dumps.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbol.h`
Base class for public PDB symbol wrappers over `IPDBRawSymbol`. Important mechanics are the forwarding macros, `create/createAs` factories, `OwnedRawSymbol` vs borrowed `RawSymbol`, child enumeration helpers, and symbol-id based navigation helpers. Dependencies include `IPDBRawSymbol`, `PDBExtras`, casting support, and `IPDBSession`; integration-wise this is the typed façade that user code sees instead of `NativeRawSymbol`. Risk/study note: ownership mode and dynamic downcast behavior are central when extending or debugging symbol creation.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolAnnotation.h`
Concrete wrapper for `PDB_SymType::Annotation`. It is a very thin façade exposing address, data-kind, RVA, and VA accessors via forwarding macros and a dumper entry point. Dependencies are only `PDBSymbol`/`PDBTypes`; integration-wise it gives typed access to annotation records. Risk/study note: `getValue` is intentionally not forwarded here, implying annotation payload handling may be special or unsupported.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolBlock.h`
Typed wrapper for lexical block symbols. Important forwarded fields are address/length, lexical parent, location type, name, RVA, and VA. Dependencies are the common symbol wrapper infrastructure. Integration-wise it represents scoped code ranges under functions/compilands. Risk/study note: block nesting semantics depend entirely on the raw symbol backend.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCompiland.h`
Typed wrapper for compiland/module symbols. Exposes edit-and-continue state, lexical parent, library name, module name, plus explicit helpers for source file name/full path. Dependencies are `PDBSymbol`, `PDBTypes`, and `raw_ostream` declarations. Integration-wise this is the module-level node that session source-file and line-number queries refer back to. Risk/study note: source-file helpers are higher-level conveniences whose exact fallback behavior is not visible here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCompilandDetails.h`
Typed wrapper for detailed compiler/build metadata associated with a compiland. Important fields include frontend/backend `VersionInfo`, compiler name, language, platform, many codegen/debug feature flags, lexical parent, and source filename. Dependencies are standard symbol wrappers and `VersionInfo`. Integration-wise it exposes build provenance distinct from the compiland node itself. Risk/study note: a dense cluster of booleans suggests backend-specific interpretation quirks.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCompilandEnv.h`
Wrapper for per-compiland environment-variable entries. It forwards lexical parent and name, and exposes a typed `getValue()` convenience. Dependencies are minimal. Integration-wise these symbols provide build-environment metadata under a compiland. Risk/study note: value typing is string-only here even though raw symbol `Variant` exists elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCustom.h`
Wrapper for compiler-specific/custom symbols that do not fit standard categories. The only extra API is `getDataBytes(SmallVector<uint8_t, 32> &)`. Dependencies include `SmallVector` and raw-symbol forwarding. Integration-wise this is an escape hatch for vendor-defined symbol payloads. Risk/study note: consumers must understand the opaque byte format themselves.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolData.h`
Typed wrapper for variable/data symbols. Important forwarded properties include access, address forms, storage/location details, data kind, type, bit position, token, constant value, qualifiers, and parent relationships; extra helpers are `getLineNumbers()` and `getCompilandId()`. Dependencies include `IPDBRawSymbol` and line-number enumeration. Integration-wise this is the main abstraction for locals, params, globals, and members. Risk/study note: many mutually exclusive location forms exist, so callers must inspect `getLocationType()` before interpreting offsets/registers/slots.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolExe.h`
Typed wrapper for the PDB’s executable/global-scope symbol. Important fields are age, GUID, private-symbol/CTypes flags, machine type, name, signature, symbols file name, and pointer byte size; there is also a private `dumpChildren` helper. Dependencies are standard symbol wrappers and `raw_ostream`. Integration-wise this is the root scope returned by `IPDBSession::getGlobalScope()`. Risk/study note: pointer size is derived behavior, not a raw field.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFunc.h`
Typed wrapper for function-instance symbols. Important surface includes address/range info, calling-convention-related flags, class/lexical parent, frame/register properties, inline/noreturn/security/debug flags, undecorated name, virtual-ness, signature symbol access, plus helpers `isDestructor()`, `getArguments()`, `getLineNumbers()`, and `getCompilandId()`. Dependencies include `PDBSymbolTypeFunctionSig`, `PDBSymbolData`, and child enumeration. Integration-wise this is the central callable/code symbol abstraction. Risk/study note: the large flag surface means consumers should not assume all booleans are meaningful for every language/backend.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFuncDebugEnd.h`
Typed wrapper for function-end debug-boundary records. It exposes address/location info and a subset of function flags relevant to end markers. Dependencies are minimal. Integration-wise it models special boundary symbols under function scopes. Risk/study note: this is not the function itself, just a marker, so name/type information is intentionally absent.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFuncDebugStart.h`
Typed wrapper for function-start debug-boundary records. Like `FuncDebugEnd`, it exposes location data and selected function attributes. Dependencies and role mirror the end-marker type. Risk/study note: clients should treat start/end markers symmetrically but separately from code-range ownership.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolLabel.h`
Typed wrapper for label symbols. It forwards address/location/name plus selected function-like flags such as custom calling convention and no-return/no-inline markers. Dependencies are only the common symbol layer. Integration-wise it represents local code labels in function scopes. Risk/study note: labels sharing some function flags hints at raw-record reuse in the underlying PDB format.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolPublicSymbol.h`
Typed wrapper for public/exported symbol records. Important forwarded properties are address, code/function classification, length, lexical parent, managed/MSIL flags, name, RVA/VA, and undecorated name. Dependencies are standard symbol wrappers. Integration-wise this is the user-facing view over public-symbol stream lookups. Risk/study note: public symbols are often less richly typed than full function/data symbols.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolThunk.h`
Typed wrapper for thunk symbols. It exposes addressing, class/lexical parent, type, target address triplet (section/offset/RVA/VA), thunk ordinal, virtual-base offset, and qualifier/virtual flags. Dependencies are the common symbol framework. Integration-wise it models compiler/linker-generated call indirections. Risk/study note: target-vs-source address interpretation is easy to confuse here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeArray.h`
User-facing wrapper for array types. Important properties are array-index type, element type, count, length, rank, lexical parent, and CV qualifiers; it also supports both left and right dump rendering. Dependencies are the generic symbol wrapper and dumper API. Integration-wise this wraps `NativeTypeArray` for formatted type display/navigation. Risk/study note: `rank` is exposed but native support is not visible in this subset.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeBaseClass.h`
Wrapper for base-class relationship symbols. Important fields include access, owning class parent, referenced base type, UDT kind, offsets, virtual-base metadata, qualifier flags, and assorted UDT feature flags. Dependencies include `IPDBRawSymbol` and standard symbol infra. Integration-wise it is a relationship node used by UDT layout and class browsing. Risk/study note: virtual-base handling spans multiple ids/offsets and is a common source of confusion.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeBuiltin.h`
Wrapper for builtin/primitive types. It forwards builtin kind, size, lexical parent, and CV qualifiers; it also has an explicit virtual destructor. Dependencies are minimal. Integration-wise it is the public view of native builtin type symbols and underlies many other type relationships. Risk/study note: lexical parent on builtin types is present in the interface even though it may often be null/zero.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeCustom.h`
Wrapper for custom/OEM-defined type symbols. It exposes OEM id and OEM symbol id only. Dependencies are the common symbol infrastructure. Integration-wise this is the typed escape hatch for nonstandard type records. Risk/study note: meaningful interpretation requires out-of-band vendor knowledge.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeDimension.h`
Wrapper for dimension/bounds records. It exposes lower and upper bound ids, likely for array-dimension metadata. Dependencies are minimal. Integration-wise this is a small auxiliary symbol kind used by richer type renderers. Risk/study note: bounds are ids, not values, so resolution requires further symbol traversal.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeEnum.h`
Wrapper for enum types. Important properties include name, length, lexical/class parent, unmodified type, underlying builtin type, qualifiers, source-definition line, and many UDT-style capability flags. Dependencies include `IPDBLineNumber` and `PDBSymbolTypeBuiltin`. Integration-wise it provides the typed public API over `NativeTypeEnum`. Risk/study note: this class mixes enum-specific and generic UDT-like flags, so consumers should not assume every flag is semantically rich.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFriend.h`
Wrapper for friend declarations. It exposes owning class parent, friend name, and referenced type id. Dependencies are minimal. Integration-wise this is a relationship node under UDTs. Risk/study note: friend entities can be types or functions depending on underlying data, but only generic type-id access is surfaced here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFunctionArg.h`
Wrapper for function-argument type nodes. It exposes class parent, lexical parent, and argument type id. Dependencies are minimal. Integration-wise this is what `PDBSymbolTypeFunctionSig::getArguments()` likely returns. Risk/study note: there is no name here, only type linkage.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFunctionSig.h`
User-facing function-signature type wrapper. Important methods are `getArguments()`, `dumpArgList`, `isCVarArgs`, return-type access, class parent, qualifiers, argument count, lexical parent, and `this` adjustment. Dependencies are standard symbol wrappers and `raw_ostream`. Integration-wise it is the principal type object associated with `PDBSymbolFunc`. Risk/study note: varargs detection and object-pointer behavior are implementation-defined elsewhere.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeManaged.h`
Wrapper for managed/.NET type symbols. It only exposes the type name. Dependencies are minimal. Integration-wise this is a specialized symbol kind for managed-language metadata. Risk/study note: the intentionally tiny API suggests many managed details are not modeled here.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypePointer.h`
User-facing wrapper for pointer/reference/member-pointer types. Important fields are pointee type, optional class parent, size, reference/rvalue flags, member-pointer classification, restricted/qualifier flags, and custom right-side dump behavior. Dependencies are the common symbol and dumper framework. Integration-wise it is the public view over `NativeTypePointer`. Risk/study note: pointer syntax rendering depends heavily on correct `dumpRight` behavior.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeTypedef.h`
Wrapper for typedef symbols. Important properties include name, aliased type id, UDT-related flags, builtin kind, length, virtual-table-shape id, lexical/class parent, reference/qualifier flags, and UDT kind. Dependencies are standard symbol wrappers. Integration-wise it exposes alias declarations in the public PDB symbol graph. Risk/study note: this interface inherits many UDT-like queries even though many typedefs are simple aliases.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeUDT.h`
Wrapper for user-defined types. Important properties are class parent, unmodified type, name, size, source-definition line, UDT kind, access, virtual-table shape, lexical nesting, and various UDT feature/qualifier flags. Dependencies include `IPDBRawSymbol` and standard symbol infra. Integration-wise it is the main public abstraction consumed by `UDTLayout`. Risk/study note: layout-sensitive consumers should combine this with child/base enumeration rather than rely on flags alone.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTable.h`
Wrapper for vtable symbols. It exposes class parent, lexical parent, type id, offset, and qualifiers. Dependencies are minimal. Integration-wise it represents concrete vtable members/items associated with UDT layout. Risk/study note: unlike `VTableShape`, this is about an actual symbol occurrence, not just slot count metadata.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeVTableShape.h`
Wrapper for vtable shape metadata. It exposes entry count, lexical parent, and qualifiers. Dependencies are minimal. Integration-wise it is the public API over `NativeTypeVTShape` and is referenced by base classes/UDTs. Risk/study note: count alone is insufficient to reconstruct target functions.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolUnknown.h`
Catch-all wrapper for unsupported or invalid symbol tags (`None` or `>= Max`). Its only special logic is the `classof` predicate and dumper entry point. Dependencies are minimal. Integration-wise it prevents factory failures when raw tags are outside the known enum range. Risk/study note: unknown-tag preservation is useful for forward compatibility.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolUsingNamespace.h`
Wrapper for `using namespace` declarations. It exposes lexical parent and imported namespace name. Dependencies are minimal. Integration-wise it models namespace-using directives in symbol trees. Risk/study note: it carries no resolved target symbol id, only the spelled name.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBTypes.h`
Central public PDB type system header. It defines symbol ids, enum aliases for reader types, table types, search flags, checksum/machine/lang/calling-convention/data-kind/symbol-kind/location/UDT/builtin/member-access enums, `VersionInfo`, and the `Variant` value container with numeric conversion helpers and custom string ownership. Dependencies include CodeView enums, raw PDB structs, `APFloat`/`APSInt`, and child-enumerator aliases. Integration-wise nearly every PDB API includes this header. Risk/study note: `Variant` manually manages `char*` storage and copies unions by value, so string ownership correctness is critical.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/UDTLayout.h`
Higher-level layout-analysis API for UDTs. Important classes are `LayoutItemBase`, `VBPtrLayoutItem`, `DataMemberLayoutItem`, `VTableLayoutItem`, `UDTLayoutBase`, `BaseClassLayout`, and `ClassLayout`; they compute used bytes, padding, child/base collections, virtual-base-pointer handling, and nested-layout expansion from `PDBSymbolTypeUDT` plus child symbols. Dependencies include many PDB symbol wrappers, `BitVector`, and container utilities. Integration-wise this is the structural view needed for class layout inspection tools. Risk/study note: elision, virtual bases, and padding accounting are subtle and highly dependent on correct child ordering/offsets.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/DIPrinter.h`
Abstract and concrete printers for `DIContext` symbolization results. Important pieces are the `Request` model, `PrinterConfig`, `PlainPrinterBase` helper flow, and concrete `LLVMPrinter`, `GNUPrinter`, and `JSONPrinter`. Dependencies are debug-info structs, JSON support, and `raw_ostream`; integration-wise this is the presentation layer used by symbolizer tools. Risk/study note: JSON mode accumulates an object list, while plain printers stream immediately, so behavior differs across formats.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Markup.h`
Parser/data model for log symbolizer markup. Important types are `MarkupNode` and `MarkupParser`, with support for ordinary text, tagged elements with fields, multiline tags, and ANSI SGR detection via `Regex`. Dependencies include `StringSet`, `SmallVector`, and regex support. Integration-wise this is the front end for post-processing symbolizer-marked logs. Risk/study note: returned `StringRef`s can alias current input or internal multiline buffers, so caller lifetime discipline matters.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/MarkupFilter.h`
Stateful filter that turns parsed markup into human-readable, symbolized output. Important concepts are module and mmap tracking, deferred contextual processing, PC semantics (`ReturnAddress` vs `PreciseCode`), SGR/color handling, and various `try*` handlers for markup tags. Dependencies include `MarkupParser`, `LLVMSymbolizer`, `BuildID`, and `WithColor`; integration-wise it is the consumer-facing transformation stage for markup logs. Risk/study note: it maintains substantial cross-line/module state, so malformed or partially ordered markup can degrade output.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/SymbolizableModule.h`
Abstract interface for a symbolizable debug module. It defines code/data/frame symbolization, symbol lookup by name, Win32-module detection, and preferred-base queries. Dependencies are `DIContext` types and sectioned addresses. Integration-wise `LLVMSymbolizer` talks to concrete modules only through this surface. Risk/study note: address semantics are module-relative and format-specific, so implementations must normalize carefully.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/SymbolizableObjectFile.h`
Concrete `SymbolizableModule` backed by an `object::ObjectFile` plus `DIContext`. Important internals are the symbol table cache (`SymbolDesc`, `FileSymbols`), DWARF/Wasm offset conversion, COFF export loading, and helpers deciding when to override debug names with symbol-table names. Dependencies include object-file APIs, `DIContext`, and LLVM `Error`; integration-wise this is the main symbolization implementation for object files. Risk/study note: object-format special cases are explicit here, especially PE/COFF, ELF local symbols, PPC64 `.opd`, and WebAssembly.

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Symbolize.h`
Top-level LLVM symbolizer API and cache manager. Important content includes `LLVMSymbolizer::Options`, overloads for code/data/frame/symbol lookup by object/path/build-id, module/object creation helpers, debug-file discovery helpers, build-id fetcher support, and the LRU-managed `CachedBinary`. Dependencies span `DIContext`, object binaries, build-id fetching, maps/ilist containers, and `SymbolizableModule`. Integration-wise this is the orchestration layer between binaries, debug info, caching, and formatting clients. Risk/study note: cache pruning invalidates previously returned debug-info references, which is an important lifetime contract.

## `sources/llvm-project/llvm/include/llvm/Debuginfod/BuildIDFetcher.h`
Concrete `object::BuildIDFetcher` that uses debuginfod to resolve build ids to local debug-file paths. The only added behavior is overriding `fetch`, while inheriting debug-file-directory handling from the base fetcher. Dependencies are `llvm/Object/BuildID.h`. Integration-wise this plugs into `LLVMSymbolizer` via `setBuildIDFetcher`. Risk/study note: actual network/cache policy is outside this header.

## `sources/llvm-project/llvm/include/llvm/Debuginfod/Debuginfod.h`
Public client/server support for debuginfod. Important APIs cover environment-driven URL/cache/timeout discovery, artifact-specific and generic fetch functions, plus server-side/logging classes `DebuginfodLog`, `DebuginfodCollection`, and `DebuginfodServer` for indexing binaries/debug binaries by build id. Dependencies include HTTP server support, build ids, threading primitives, timers, and memory buffers. Integration-wise it underpins remote debug artifact discovery for symbolization workflows. Risk/study note: concurrency and stale-index update behavior are part of the interface surface, not just implementation detail.

## `sources/llvm-project/llvm/include/llvm/Demangle/Demangle.h`
Public demangling API for Itanium, Microsoft, Rust, and D symbol manglings, plus heuristic `demangle()` and `ItaniumPartialDemangler` for AST-backed partial queries. Important configuration is `MSDemangleFlags` and the status enum shared with the C-style demanglers. Dependencies are standard strings/views and `DemangleConfig.h`. Integration-wise this is a standalone library also used by symbolization/presentation code. Risk/study note: returned `char *` buffers are heap-allocated and must be freed by callers.

## `sources/llvm-project/llvm/include/llvm/Demangle/DemangleConfig.h`
Configuration/portability macros for the demangler library, intentionally avoiding `LLVMSupport` dependencies except for `llvm-config.h`. Important symbols are compiler-feature probes, `DEMANGLE_*` attributes, `DEMANGLE_NAMESPACE_*`, `DEMANGLE_ASSERT`, and `DEMANGLE_ABI` export control. Dependencies are compile-time environment macros and `llvm-config.h`. Integration-wise this header defines the build/ABI behavior of all exported demangling functions. Risk/study note: visibility/export rules differ across static/shared and Windows/non-Windows builds, so ABI mismatches often start here.
