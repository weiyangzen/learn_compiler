## `sources/llvm-project/llvm/include/llvm/Support/CheckedArithmetic.h`
- Purpose: header-only checked integer arithmetic wrappers that return `std::optional<T>` instead of silently overflowing.
- Important symbols: internal `checkedOp` builds `llvm::APInt` values from native integers, invokes an APInt overflow-reporting member (`sadd_ov`, `ssub_ov`, `smul_ov`, `uadd_ov`, `umul_ov`), and converts back with `getSExtValue()` or `getZExtValue()`.
- Configuration/constraints: enabled only for integral `T` with bit width `<= 64`; signed and unsigned APIs are split (`checkedAdd`/`checkedMul` vs `checkedAddUnsigned`/`checkedMulUnsigned`).
- Dependencies: strongly coupled to `llvm/ADT/APInt.h`; uses `<optional>` and `<type_traits>` SFINAE.
- Integration role: gives Support clients a uniform overflow-checked API without relying on compiler builtins.
- Risks/study notes: the helper lives in an anonymous namespace inside a header, so every translation unit gets its own internal-linkage copy; no divide/mod helpers exist here; 64-bit cap is explicit and should be remembered when reviewing arbitrary-precision code paths.

## `sources/llvm-project/llvm/include/llvm/Support/Chrono.h`
- Purpose: Support-layer chrono aliases, `time_t` conversion helpers, stream insertion declarations, and `format_provider` specializations for time points and durations.
- Important symbols: `sys::TimePoint`, synthetic `UtcClock`/`UtcTime`, `toUtcTime`, `toTimeT`, `toTimePoint`, `operator<<` overloads, and `format_provider<std::chrono::duration<...>>`.
- Configuration/formatting: duration format strings support unit selection (`h`, `m`, `s`, `ms`, `us`, `ns`) plus `+`/`-` to show or hide units; time formatting extends `strftime` with `%L`, `%f`, `%N`.
- Dependencies: depends on `Compiler.h`, `FormatProviders.h`, `<chrono>`, `<ctime>`, `<ratio>`; formatting integrates with LLVM’s `formatv` infrastructure.
- Integration role: standardizes time and duration printing across LLVM without requiring callers to handle platform-specific `system_clock` precision quirks.
- Risks/study notes: `UtcClock` is a workaround for pre-C++20 UTC support rather than a full timezone model; `consumeShowUnit` asserts on malformed styles, so bad format strings are programmer errors, not recoverable runtime errors.

## `sources/llvm-project/llvm/include/llvm/Support/CodeGen.h`
- Purpose: central enum/option vocabulary for code generation settings that must be shared across LLVM subsystems.
- Important symbols: relocation/code/PIC/PIE/TLS models, `ExceptionHandling`, `FloatABI::ABIType`, `EABI`, `CodeGenOptLevel`, `CodeGenFileType`, `FramePointerKind`, `ZeroCallUsedRegsKind`, `UWTableKind`, CFG modes, Win64 unwind mode.
- Configuration: `CodeModel::Model` is explicitly documented as synchronized with `CodeGenCWrappers.h`; `CodeGenOpt::getLevel` and `parseLevel` convert integers/chars to `CodeGenOptLevel`.
- Dependencies: minimal, only `<cstdint>` and `<optional>`, making this suitable as a low-level shared header.
- Integration role: ABI-like common language for targets, drivers, pass builders, and C wrappers.
- Risks/study notes: many enum numeric values are semantically stable once exposed to wrappers or CLI parsing; `parseLevel` only rejects chars below `'0'`, relying on `getLevel` to reject values above `3`.

## `sources/llvm-project/llvm/include/llvm/Support/CodeGenCoverage.h`
- Purpose: declaration of a small utility that tracks which TableGen-generated codegen rules fired.
- Important symbols: `CodeGenCoverage`, `RuleCoverage` `BitVector`, `setCovered`, `isCovered`, `covered()`, `parse`, `emit`, `reset`.
- Dependencies: directly on `llvm/ADT/BitVector.h`; also references `MemoryBuffer`, `StringRef`, and `iterator_range` through declarations or included ADT facilities.
- Integration role: likely used by generated backend logic and diagnostics tooling to persist/read coverage state for rule-based codegen.
- Risks/study notes: implementation is entirely out-of-line here, so file format, error policy, and backend name matching are not visible; `covered()` exposes set-bit iteration, implying sparse traversal is the intended consumption pattern.

## `sources/llvm-project/llvm/include/llvm/Support/CommandLine.h`
- Purpose: LLVM’s full command-line framework for defining options, parsers, categories, subcommands, response-file expansion, and help/version printing.
- Important symbols: global entrypoints like `ParseCommandLineOptions`, `PrintHelpMessage`, `ResetCommandLineParser`; core types `Option`, `opt`, `list`, `bits`, `alias`, `OptionCategory`, `SubCommand`, `ExpansionContext`; parser hierarchy `generic_parser_base`, `basic_parser`, and many `parser<T>` specializations.
- Configuration model: behavior is assembled through modifier objects (`desc`, `value_desc`, `init`, `location`, `cat`, `sub`, `callback`, `values`, `multi_val`) and enum flags controlling occurrence count, value expectation, visibility, formatting, and misc parsing.
- Dependencies: broad Support/ADT surface including `StringRef`, `Twine`, `raw_ostream`, `StringSaver`, containers, and VFS; this is a high-fanout header.
- Integration role: foundational infrastructure for LLVM tools and libraries that register options nonlocally and share a global parser state.
- Risks: heavy template/header surface means compile-time cost and global-state coupling; option registration order matters in places (`removeArgument`, default assignment, alias setup); response/config expansion has nuanced platform tokenization rules that callers must match.
- Study notes: focus on three layers separately: `Option` lifecycle and flag enforcement, parser specializations for value decoding, and storage policies (`opt_storage`, `list_storage`, `bits_storage`) that explain external vs embedded state.

## `sources/llvm-project/llvm/include/llvm/Support/Compiler.h`
- Purpose: compiler/platform abstraction header defining feature-detection helpers, visibility/export macros, sanitizer hooks, and portability attributes used across LLVM headers and sources.
- Important symbols: `LLVM_ABI`, `LLVM_TEMPLATE_ABI`, `LLVM_LIBRARY_VISIBILITY`, `LLVM_ATTRIBUTE_*`, `LLVM_LIKELY`/`LLVM_UNLIKELY`, `LLVM_BUILTIN_UNREACHABLE`, sanitizer build macros, `LLVM_THREAD_LOCAL`, `LLVM_ENABLE_EXCEPTIONS`, packing/thread/debug helpers.
- Configuration: behavior is driven by preprocessor probes (`__has_*`, compiler IDs, build flags from `llvm-config.h`); Windows shared-library export/import handling is a major branch.
- Dependencies: `llvm/Config/llvm-config.h`, `<stddef.h>`, and optional sanitizer/MSVC headers.
- Integration role: this is one of the most central ABI-relevant headers; many public declarations rely on these macros for symbol visibility and calling semantics.
- Risks: macro interactions are subtle and platform-dependent; changing export logic or attribute spelling can break shared-library ABI, warning behavior, or toolchain support; some macros intentionally only exist when supported, so downstream code may branch on macro definition.
- Study notes: read it as policy, not utility code; the highest-value areas are visibility/export macros, sanitizer feature toggles, and debug/dump-related annotations.

## `sources/llvm-project/llvm/include/llvm/Support/Compression.h`
- Purpose: API surface for zlib/zstd compression and decompression in LLVM Support.
- Important symbols: `DebugCompressionType`, `compression::Format`, per-backend namespaces `zlib` and `zstd`, `Params`, `getReasonIfUnsupported`, generic `compress`, and overloaded `decompress`.
- Configuration: `Params` selects format, level, and optional zstd long-distance matching; helper `formatFor` maps debug-section compression type to generic format.
- Dependencies: `ArrayRef`, `SmallVectorImpl`, `Error`, `Compiler.h`, `DataTypes.h`.
- Integration role: shared backend-neutral compression layer, especially for compressed debug sections and other binary payload handling.
- Risks/study notes: availability is build-time dependent and queried through `isAvailable()`/`getReasonIfUnsupported`; `formatFor(DebugCompressionType::None)` is intentionally unreachable, so callers must validate before mapping.

## `sources/llvm-project/llvm/include/llvm/Support/ConvertEBCDIC.h`
- Purpose: declarations for conversion between UTF-8 and EBCDIC-1047.
- Important symbols: `ConverterEBCDIC::convertToEBCDIC` returning `std::error_code`, and `convertToUTF8` returning `void`.
- Dependencies: `SmallVector`, `StringRef`, `Compiler.h`, `<system_error>`.
- Integration role: specialized charset bridge likely needed for z/OS or EBCDIC-hosted tooling paths.
- Risks/study notes: asymmetrical error API is notable: UTF-8->EBCDIC reports errors, EBCDIC->UTF8 does not in this declaration set; correctness details and invalid-sequence policy are entirely in the unseen implementation.

## `sources/llvm-project/llvm/include/llvm/Support/ConvertUTF.h`
- Purpose: imported Unicode conversion interface plus LLVM-specific wrappers for UTF-8/16/32 and Windows codepage bridges.
- Important symbols: fundamental types (`UTF8`, `UTF16`, `UTF32`), `ConversionResult`, `ConversionFlags`, low-level `Convert*` routines, validators (`isLegalUTF8Sequence`, `isLegalUTF8String`), helpers like `convertUTF8Sequence`, `ConvertUTF8toWide`, `convertUTF16ToUTF8String`, `convertUTF32ToUTF8String`, `convertUTF8ToUTF16String`.
- Configuration: strict vs lenient conversion is explicit; the header documents malformed-sequence behavior in detail.
- Dependencies: `Compiler.h`, standard strings, optional `<system_error>` on Windows, plus forward-declared LLVM container/string types.
- Integration role: canonical encoding conversion layer used by parsers, filesystem/path utilities, diagnostics, and Windows interop.
- Risks: pointer-based APIs require callers to manage bounds and updated cursor pointers correctly; partial vs full UTF-8-to-UTF-32 functions differ only in incomplete-sequence handling, which is easy to misuse.
- Study notes: the comments are part of the contract here; for review work, separate the legacy low-level Unicode API from the higher-level LLVM wrappers, which are the likely call sites in modern code.

## `sources/llvm-project/llvm/include/llvm/Support/CrashRecoveryContext.h`
- Purpose: crash-containment API for running code in a recoverable context with optional resource cleanup registration.
- Important symbols: `CrashRecoveryContext`, `RunSafely`, `RunSafelyOnThread`, `RunSafelyOnNewStack`, `HandleExit`, `RetCode`, `DumpStackAndCleanupOnFailure`; cleanup hierarchy `CrashRecoveryContextCleanup`, `CrashRecoveryContextCleanupBase`, destructor/delete/release-ref cleanup classes, and `CrashRecoveryContextCleanupRegistrar`.
- Dependencies: `STLFunctionalExtras.h` for `function_ref`, `Compiler.h`.
- Integration role: infrastructure for tools or subsystems that need best-effort isolation around crashing work while still reclaiming resources.
- Risks: API explicitly says recovery is best-effort and platform-dependent; after `RunSafely` returns `false`, program state should be treated as compromised; manual cleanup registration is needed because normal destructors may not run on crash.
- Study notes: the registrar pattern is the key design point; understand how `GetCurrent()` gates cleanup creation and how cleanups are detached on normal scope exit.

## `sources/llvm-project/llvm/include/llvm/Support/DJB.h`
- Purpose: Bernstein hash helpers, especially for DWARF accelerator table compatibility.
- Important symbols: inline `djbHash(StringRef, uint32_t H = 5381)` and declared `caseFoldingDjbHash`.
- Dependencies: `StringRef`, `Compiler.h`.
- Integration role: tiny hashing utility with a stable algorithm used by debug-info-related consumers.
- Risks/study notes: algorithm is intentionally simple and not cryptographic; case-folding variant exists because DWARF 5 requires specific folded hashing rules, so callers should not substitute generic lowercase transforms without checking the implementation.

## `sources/llvm-project/llvm/include/llvm/Support/DOTGraphTraits.h`
- Purpose: customization point for rendering arbitrary graph types to Graphviz `.dot`.
- Important symbols: `DefaultDOTGraphTraits` with many static/template hooks (`getGraphName`, `getNodeLabel`, `getEdgeAttributes`, `renderNodesUsingHTML`, `addCustomGraphFeatures`, etc.) and specialization hook `template <typename Ty> struct DOTGraphTraits`.
- Dependencies: only `<string>`, keeping the trait surface lightweight.
- Integration role: policy layer consumed by graph-writing utilities to adapt visualization for CFGs, call graphs, and other LLVM graph structures.
- Risks/study notes: most APIs are template/static and compile-time selected, so mistakes show up as missing specializations rather than runtime dispatch; `isSimple()` is the only stored instance state and influences formatting decisions in subclasses.

## `sources/llvm-project/llvm/include/llvm/Support/DXILABI.h`
- Purpose: stable DXIL ABI constants/enums that must match the external DXIL format.
- Important symbols: `ResourceClass`, `ResourceDimension`, `ResourceKind`, `ElementType`, `ExtPropTags`, `SamplerType`, `SamplerFeedbackType`, `MinWaveSize`, `MaxWaveSize`, `getResourceClassName`.
- Dependencies: `StringRef`, `<cstdint>`.
- Integration role: shared vocabulary for DXIL IR/metadata/object handling where numeric stability matters.
- Risks/study notes: enum values are ABI-sensitive by design; reordering or renumbering would be a format break. `ResourceKind::NumEntries` suggests code may size tables from it, so it is more than documentation.

## `sources/llvm-project/llvm/include/llvm/Support/DataExtractor.h`
- Purpose: endian-aware binary decoding helper over a caller-owned byte buffer, with both raw-offset and error-sticky cursor APIs.
- Important symbols: `Uint24`, `DataExtractor`, nested `Cursor`, string readers (`getCStrRef`, `getFixedLengthString`, `getBytes`), integer readers (`getUnsigned`, `getU8/U16/U24/U32/U64`, signed variants), LEB128 readers, `skip`, `eof`, offset validation helpers.
- Configuration: extractor stores only `StringRef Data` and `IsLittleEndian`; callers supply sizes and offsets explicitly.
- Dependencies: `StringRef`, `Compiler.h`, `DataTypes.h`, `Error.h`.
- Integration role: core binary-parsing utility for object/debug/attribute parsers; the cursor form reduces repetitive error plumbing in sequential decoders.
- Risks: bounds correctness depends on `prepareRead`; many functions return zero/default on failure, so callers must honor `Error`/`Cursor` state instead of treating returned values alone as authoritative.
- Study notes: the `Cursor` contract is the most important part of this header; it is intentionally sticky and move-only in its error handling via `takeError()`.

## `sources/llvm-project/llvm/include/llvm/Support/DataTypes.h`
- Purpose: thin Support-layer forwarding header for fixed-size C types defined in `llvm-c/DataTypes.h`.
- Important symbols: none beyond the include itself.
- Dependencies: only `llvm-c/DataTypes.h`.
- Integration role: resolves layering constraints so Support clients can include fixed-width type definitions through the Support path.
- Risks/study notes: this file is intentionally trivial; the real portability/type definitions live in the C API header, not here.

## `sources/llvm-project/llvm/include/llvm/Support/Debug.h`
- Purpose: conditional debug-printing infrastructure that compiles away in non-assert builds.
- Important symbols: `DebugFlag`, `EnableDebugBuffering`, `dbgs()`, `printDebugLog()`, `isCurrentDebugType`, `setCurrentDebugType`, `setCurrentDebugTypes`, `DEBUG_WITH_TYPE`, `LLVM_DEBUG`.
- Configuration: active behavior is gated by `#ifndef NDEBUG`; `LLVM_DEBUG(...)` requires `DEBUG_TYPE` to be defined by the including source.
- Dependencies: `Compiler.h`, forward-declared `raw_ostream`.
- Integration role: standard debug tracing mechanism across LLVM passes and support code, with command-line-controlled filtering.
- Risks/study notes: debug-only code disappears in release builds, so side effects inside `LLVM_DEBUG` blocks are bugs; level-aware `isCurrentDebugType` exists, but `LLVM_DEBUG` hardcodes level `1`.

## `sources/llvm-project/llvm/include/llvm/Support/DebugCounter.h`
- Purpose: infrastructure for selectively enabling/disabling repeated operations to isolate miscompiles or pass bugs.
- Important symbols: singleton `DebugCounter`, nested `CounterInfo`, `shouldExecute`, `parseChunks`, `printChunks`, state save/restore, `activateAllCounters`, `resetAllCounters`, and the `DEBUG_COUNTER` macro.
- Configuration: counters track inclusive interval chunks; empty chunk list means “always execute,” and negative count is documented as always-execute behavior.
- Dependencies: ADT containers, `IntegerInclusiveInterval`, `Debug.h`, `Compiler.h`, `raw_ostream`.
- Integration role: pass developers instrument interesting transformation points and use command-line options to bisect behavior within one pass invocation.
- Risks/study notes: registration currently assumes it happens before CLI parsing; counter state is mutable global singleton state, so tests must reset it to avoid leakage.

## `sources/llvm-project/llvm/include/llvm/Support/DebugLog.h`
- Purpose: richer debug logging macros built on `Debug.h`, with automatic prefixes, levels, file/line info, and newline handling.
- Important symbols: `LDBG(...)`, `LDBG_OS(...)`, internal macro machinery selecting argument forms, `impl::raw_ldbg_ostream`, `computePrefix`, `getShortFileName`.
- Configuration: only active in non-`NDEBUG` builds; default debug type falls back to `DEBUG_TYPE` if defined, otherwise current filename.
- Dependencies: `Debug.h`, `raw_ostream.h`, and type traits/string utilities indirectly through macro-generated lambdas and helper code.
- Integration role: convenience layer for standardized structured debug output without manual `dbgs() << "[" << ...` boilerplate.
- Risks: macro overloading is intentionally complex and type-sensitive; passing the wrong first argument shape can trigger compile-time confusion. The helpers allocate prefix strings and wrap streams, so this is heavier than plain `LLVM_DEBUG`.
- Study notes: separate the public macros from the implementation namespace; the core behavior is “conditionally build a prefixed raw_ostream that inserts the prefix after every newline.”

## `sources/llvm-project/llvm/include/llvm/Support/Discriminator.h`
- Purpose: bit-level helpers and constants for encoding/decoding source discriminators, including FS discriminator layout.
- Important symbols: `getPrefixEncodingFromUnsigned`, `getUnsignedFromPrefixEncoding`, `getNextComponentInDiscriminator`, `encodeComponent`, `encodingBits`; namespace `sampleprof::FSDiscriminatorPass`; bit-width constants and bit-range helpers.
- Dependencies: `Error.h` include is present but unused in visible code; otherwise plain assertions and integer logic.
- Integration role: shared utility for profile/sample-discriminator manipulation where exact bit layout matters.
- Risks/study notes: this is format-sensitive bit packing code with several magic widths (`8` base bits, `6` per FS pass); comments and assertions are part of the spec. `getN1Bits` includes a specific workaround for a historical compiler-folding bug.

## `sources/llvm-project/llvm/include/llvm/Support/DivisionByConstantInfo.h`
- Purpose: declarations for precomputing “magic number” strategies for replacing division by constants.
- Important symbols: `SignedDivisionByConstantInfo::get`, `UnsignedDivisionByConstantInfo::get`, and fields `Magic`, `ShiftAmount`, `IsAdd`, `PostShift`, `PreShift`, `Widen`.
- Dependencies: `APInt`, `Compiler.h`.
- Integration role: optimization support for codegen/IR transforms that lower division into multiply-shift sequences.
- Risks/study notes: semantics live entirely in out-of-line implementations, but the exposed fields show multiple unsigned strategies are supported, including even-divisor and widening optimizations.

## `sources/llvm-project/llvm/include/llvm/Support/Duration.h`
- Purpose: minimal wrapper around `std::chrono::milliseconds` to avoid exposing `<chrono>` directly through `raw_ostream`.
- Important symbols: `llvm::Duration`, constructor from `std::chrono::milliseconds`, `getDuration()`.
- Dependencies: `<chrono>` only.
- Integration role: tiny abstraction boundary to reduce header coupling.
- Risks/study notes: intentionally narrow; it wraps only milliseconds, not arbitrary duration templates.

## `sources/llvm-project/llvm/include/llvm/Support/DynamicLibrary.h`
- Purpose: portable API for loading shared libraries and resolving symbols, including explicit symbol injection.
- Important symbols: `sys::DynamicLibrary`, `getPermanentLibrary`, `addPermanentLibrary`, `getLibrary`, `closeLibrary`, `SearchForAddressOfSymbol`, `AddSymbol`, `SearchOrdering`, `SearchOrder`.
- Configuration: distinguishes permanent libraries from closeable libraries; search order can prefer linker symbols or loaded libraries in different sequences.
- Dependencies: `Compiler.h`, `<string>`, forward-declared `StringRef`.
- Integration role: core plugin/runtime extension mechanism across platforms, including Windows-specific support for registering main-program symbols.
- Risks: ownership/lifetime semantics differ between permanent and regular loads; invalid-handle state uses a sentinel address, not `nullptr`, so callers must use `isValid()`.
- Study notes: the public API is intentionally OS-neutral; platform-specific handle semantics are hidden behind `void *Data`.

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserCompact.h`
- Purpose: abstract base for parsing compact ELF build attributes with optional pretty-printing and attribute lookup.
- Important symbols: `ELFCompactAttrParser`, pure-virtual `handler`, `integerAttribute`, `stringAttribute`, `parse`, `getAttributeValue`, `getAttributeString`, internal maps `attributes` and `attributesStr`.
- Dependencies: `ArrayRef`, `Compiler.h`, `DataExtractor`, `ELFAttributeParser`, `ELFAttributes`, `Error`, `optional`, `unordered_map`.
- Integration role: reusable parser skeleton for vendor-specific compact attribute sections; subclasses provide tag handling through `handler`.
- Risks: destructor force-consumes `cursor.takeError()` via boolean cast, so unhandled cursor errors are suppressed rather than surfaced at destruction; implementation relies on `DataExtractor` cursor discipline.
- Study notes: vendor string, tag-name map, and `ScopedPrinter` are the visible extension points; this header stores parsed results in-memory for later querying.

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserExtended.h`
- Purpose: parser for extended ELF build attribute sections with subsection-aware storage and lookup.
- Important symbols: `ELFExtendedAttrParser`, `parse`, subsection storage `SubSectionVec`, tag-name mapping `TagsNamesMap`, and overloads of `getAttributeValue`/`getAttributeString` with optional subsection names.
- Dependencies: `ArrayRef`, `Compiler.h`, `DataExtractor`, `ELFAttributeParser`, `ELFAttributes`, `Error`, `optional`, `vector`.
- Integration role: concrete parser/data store for the richer extended ELF attribute format, unlike the compact parser’s subclass-driven tag handling.
- Risks/study notes: destructor mirrors the compact parser’s silent cursor-error consumption; lookup semantics differ depending on whether the caller specifies a subsection name, so call sites need to know which attribute format they are dealing with.

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttributeParser.h`
- Purpose: tiny virtual base interface for ELF attribute parsers.
- Important symbols: virtual `parse`, `getAttributeValue`, `getAttributeString`, with subsection-aware and subsection-agnostic overloads returning `std::optional`.
- Dependencies: `ArrayRef`, `StringRef`, `bit.h` for `llvm::endianness`, `Error`.
- Integration role: abstraction point letting code consume compact or extended attribute parsers through one interface.
- Risks/study notes: default implementations are no-op / `nullopt`, so callers must not assume parsing or lookup is meaningful unless they know the concrete subclass.

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttributes.h`
- Purpose: shared data structures and small helpers for ELF build attribute names and parsed content.
- Important symbols: `TagNameItem`, `TagNameMap`, `BuildAttributeItem`, `BuildAttributeSubSection`, `SubsectionAndTagToTagName`, and `ELFAttrs::{attrTypeAsString, attrTypeFromString, AttrType, AttrMagic}`.
- Dependencies: `ArrayRef`, `StringRef`, `Compiler.h`, `<optional>`.
- Integration role: schema-like support layer used by both compact and extended ELF attribute parsers and any printers/querying code around them.
- Risks/study notes: parsed extended attributes store either numeric or text payloads in a tagged struct; `Format_Version = 0x41` is a magic constant that readers/writers must preserve exactly.
