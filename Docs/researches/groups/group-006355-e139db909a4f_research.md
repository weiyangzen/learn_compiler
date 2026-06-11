## `sources/llvm-project/llvm/lib/LTO/ThinLTOCodeGenerator.cpp`
Purpose: legacy ThinLTO backend driver for the old LTO API. It builds the combined summary index, computes preservation/import/export decisions, runs per-module promotion/internalization/import/optimization/codegen, and optionally caches outputs.

Important symbols/configuration:
- `saveTempBitcode`, `loadModuleFromInput`, `verifyLoadedModule`, `crossImportIntoModule`, `optimizeModule`, `codegenModule` are the core stage helpers.
- `ModuleCacheEntry` wraps cache-key construction, cache load, and cache write using `computeLTOCacheKey` and `writeToOutput`.
- `ProcessThinLTOModule` is the per-module pipeline: promote, finalize/internalize, import, type-test update, optimize, then either emit bitcode or object code.
- Global CLI opts drive behavior: `ThreadCount`, remarks flags, `LTORunCSIRInstr`, `LTOCSIRProfile`, `SampleProfileFile`, `LTODiscardValueNames`.
- `ThinLTOCodeGenerator::run()` splits work into sequential thin-link/index analysis and parallel backend execution.

Dependencies:
- Uses LLVM summaries/import infrastructure (`ModuleSummaryIndex`, `FunctionImporter`, `ComputeCrossModuleImport`, `thinLTO*` helpers, WPD/devirt helpers).
- Uses `PassBuilder` and new PM for the ThinLTO optimization pipeline, but `legacy::PassManager` for final machine code emission.
- Depends on `lto::InputFile`, `TargetMachineBuilder`, `ThreadPool`, cache pruning, optimization remarks, and object/bitcode readers/writers.

Integration role:
- This is the main bridge between linker-provided bitcode inputs and final ThinLTO object files or in-memory buffers.
- It also exposes smaller legacy API operations such as `promote`, `crossModuleImport`, `internalize`, `optimize`, `emitImports`, and `gatherImportedSummariesForModule`.

Risks:
- Several paths still note missing linker information (`FIXME` around `ClearDSOLocalOnDeclarations`, WPD visibility, dynamic exports), so behavior is conservative.
- `report_fatal_error` is used widely; many failures are process-fatal instead of recoverable.
- Cache correctness depends on summary hashes and resolution state; stale or missing module hashes disable caching entirely.
- Concurrent backend lambdas capture shared state; code explicitly pre-seeds maps to make threaded access safe, so changes here are concurrency-sensitive.

Study notes:
- Read `run()` first; most helper functions exist to support its two-phase model.
- Pay attention to the distinction between summary/index mutations done before backend launch and module IR mutations done inside `ProcessThinLTOModule`.
- The preserved-symbol flow is GUID-based, not name-based, after conversion from input-file symbol tables.

## `sources/llvm-project/llvm/lib/LTO/UpdateCompilerUsed.cpp`
Purpose: preserves user-supplied libcalls and asm-referenced globals by appending them to `llvm.compiler.used`, preventing later optimization/internalization from deleting them.

Important symbols/configuration:
- `PreserveLibCallsAndAsmUsed` scans functions, globals, and aliases.
- `initializeLibCalls` collects runtime library names from both `TargetLibraryInfo` and per-subtarget `TargetLowering` libcalls.
- `findLibCallsAndAsm` preserves non-declaration, non-private globals if they match known libcall names or mangled names present in `AsmUndefinedRefs`.
- Public entrypoint is `llvm::updateCompilerUsed`.

Dependencies:
- Uses `TargetMachine`, `TargetSubtargetInfo`, `TargetLowering`, `TargetLibraryInfo`, `Mangler`, and `appendToCompilerUsed`.

Integration role:
- This is an LTO utility invoked before aggressive IPO passes so link-time transforms do not drop definitions that later lowering or inline asm may require.

Risks:
- Matching is name-based; if runtime expectations or asm naming are wrong, preservation can be incomplete or over-conservative.
- Declarations/private linkage are skipped entirely, which is correct for current intent but important when debugging “missing symbol” issues.

Study notes:
- The libcall set comes from both generic C runtime knowledge and target-specific lowering hooks; both matter.
- Alias handling is explicit only for function aliases when checking libcall preservation.

## `sources/llvm-project/llvm/lib/LineEditor/CMakeLists.txt`
Purpose: defines the `LLVMLineEditor` component and conditionally links libedit support.

Important symbols/configuration:
- `HAVE_LIBEDIT` gates `link_libs = LibEdit::LibEdit`.
- `add_llvm_component_library(LLVMLineEditor ...)` builds from `LineEditor.cpp`.
- `LINK_COMPONENTS` only requires `Support`.

Dependencies:
- Build-time dependency on `LibEdit::LibEdit` when available.

Integration role:
- This file controls whether `LineEditor.cpp` builds with a real interactive backend or only the fallback `fgets` implementation.

Risks:
- Feature set changes materially with `HAVE_LIBEDIT`; runtime behavior differs without any source-level API split.

Study notes:
- Small but important: this is a compile-time capability switch, not a runtime probe.

## `sources/llvm-project/llvm/lib/LineEditor/LineEditor.cpp`
Purpose: implements LLVM’s line editor abstraction, including completion support, persistent history, and a fallback mode when libedit is unavailable.

Important symbols/configuration:
- `LineEditor::getDefaultHistoryPath` chooses `~/.<prog>-history`.
- `ListCompleterConcept::complete` computes common-prefix insertion or completion listing.
- Under `HAVE_LIBEDIT`, `InternalData` holds `History`, `EditLine`, prompt state, and deferred completion output.
- `ElCompletionFn` is the key libedit tab-completion hook; it either inserts text or stages/display completion lists using a two-step cursor trick.
- Without libedit, `readLine()` is a manual prompt + `fgets` loop; history operations become no-ops.

Dependencies:
- Uses LLVM support/path utilities and, conditionally, libedit `histedit.h`.

Integration role:
- Provides REPL-style input services to LLVM tools while allowing the same API to function on systems without libedit.

Risks:
- Completion display logic depends on hardcoded control characters and comments explicitly note it breaks if users rebind keys in libedit.
- Fallback mode loses history and advanced editing entirely.
- Destructor always writes a trailing newline to output, which is observable UI behavior.

Study notes:
- The libedit backend is more stateful than the public API suggests.
- Completion semantics are based on `TypedText` versus `DisplayText`; insertion may differ from the shown menu.

## `sources/llvm-project/llvm/lib/Linker/CMakeLists.txt`
Purpose: defines the `LLVMLinker` component.

Important symbols/configuration:
- Sources are `IRMover.cpp` and `LinkModules.cpp`.
- `DEPENDS intrinsics_gen`.
- `LINK_COMPONENTS` include `Core`, `Object`, `Support`, `TransformUtils`, and `TargetParser`.

Dependencies:
- Requires generated intrinsics and core IR/object/link utilities.

Integration role:
- This is the build manifest for LLVM IR module linking infrastructure.

Risks:
- Nothing dynamic here; main relevance is the dependency boundary for the linker library.

Study notes:
- `TransformUtils` is required because `IRMover` relies on `ValueMapper`.

## `sources/llvm-project/llvm/lib/Linker/IRMover.cpp`
Purpose: implements the low-level IR mover/linker that clones globals, remaps types/metadata, merges module flags, and supports lazy materialization during IR linking and ThinLTO importing.

Important symbols/configuration:
- `TypeMapTy` is central: it builds source-to-destination type mappings, deduplicates identified structs, and handles isomorphism/name-collision cases.
- `IRLinker` owns linking state: `ValueMap`, `IndirectSymbolValueMap`, `Mapper`, worklists, shared metadata map, import mode, and RAUW deferral.
- `linkGlobalValueProto`, `linkGlobalValueBody`, `linkFunctionBody`, `linkAppendingVarProto`, and `linkModuleFlagsMetadata` are the major linking operations.
- `prepareCompileUnitsForImport` strips some debug-info payloads during ThinLTO import to avoid redundant imported metadata.
- `updateAttributes` removes `nocallback` from linked functions/call sites because the cross-module guarantee no longer holds.

Dependencies:
- Heavy use of IR classes, `ValueMapper`, metadata APIs, module flags upgrade helpers, `ModuleSymbolTable`, and target triples.
- Consumes `IRMover` containers like `IdentifiedStructTypeSet` and `NamedMDNodesT`.

Integration role:
- This is the engine underneath higher-level `Linker::linkModules` and ThinLTO import flows. `IRMover::move()` constructs an `IRLinker` and executes the transfer into the composite module.

Risks:
- Type-mapping and struct deduplication are delicate; the code mutates source struct names to reduce renaming churn.
- Metadata linking is staged after body linking, and late references are intentionally blocked with `DoneLinkingBodies`; changes can easily reintroduce invalid references.
- Appending globals and module flags have specialized merge rules with fatal errors on incompatible combinations.
- Lazy materialization plus deferred RAUW means ordering matters; premature deletion would invalidate mapper-held pointers.

Study notes:
- Start with `IRLinker::run()`, then trace `materialize()` and `linkGlobalValueProto()`.
- The import path is not just “partial linking”; it deliberately suppresses some inline asm and debug-info propagation.

## `sources/llvm-project/llvm/lib/Linker/LinkDiagnosticInfo.h`
Purpose: declares a linker-specific diagnostic wrapper used to route warnings/errors through LLVM’s `DiagnosticInfo` mechanism.

Important symbols/configuration:
- `LinkDiagnosticInfo : DiagnosticInfo` stores a `const Twine &Msg`.
- Constructor takes `DiagnosticSeverity` plus the message.
- `print(DiagnosticPrinter &)` emits the stored message.

Dependencies:
- Depends only on `llvm/IR/DiagnosticInfo.h`.

Integration role:
- Used by `IRMover.cpp` and `LinkModules.cpp` to emit linker diagnostics into the owning `LLVMContext`.

Risks:
- Stores a `Twine` reference, so callers must provide a safely-lived temporary per the immediate-diagnosis use pattern.

Study notes:
- This is intentionally tiny; the real behavior lives in the call sites that construct and diagnose it.

## `sources/llvm-project/llvm/lib/Linker/LinkModules.cpp`
Purpose: implements the higher-level module linker policy on top of `IRMover`, including symbol-resolution rules, COMDAT selection, lazy linking, and optional post-link internalization callbacks.

Important symbols/configuration:
- `ModuleLinker` drives the process with `ValuesToLink`, link `Flags`, `Internalize` set, and `InternalizeCallback`.
- `shouldLinkFromSource` encodes resolution policy across declarations, common/linkonce/weak/external cases.
- COMDAT handling is explicit through `computeResultingSelectionKind`, `getComdatResult`, `ReplacedDstComdats`, and `NonPrevailingComdats`.
- `addLazyFor` lazily pulls additional globals, especially COMDAT peers, and populates `Internalize`.
- Public APIs are `Linker::linkInModule`, static `Linker::linkModules`, and C API `LLVMLinkModules2`.

Dependencies:
- Uses `IRMover`, `Comdat`, `SetVector`, `StringSet`, and diagnostics via `LinkDiagnosticInfo`.

Integration role:
- This layer decides what should be linked before delegating the actual cloning/remapping to `IRMover`.
- It is the user-facing IR-module linker entrypoint used by C++ and C APIs.

Risks:
- COMDAT replacement is subtle, especially `Largest`, `ExactMatch`, `SameSize`, and `NoDeduplicate`.
- Some non-prevailing COMDAT members are rewritten to `AvailableExternallyLinkage` or cloned into private vars; this is correctness-sensitive.
- Errors are still surfaced as diagnostics plus `bool` status rather than structured `Error` to callers.

Study notes:
- Read `run()` for the overall flow: choose COMDAT winners, drop/adjust replaced defs, collect `ValuesToLink`, then call `Mover.move()`.
- `LinkOnlyNeeded` and `OverrideFromSrc` heavily change behavior; they are the main policy flags to keep in mind.

## `sources/llvm-project/llvm/lib/MC/CMakeLists.txt`
Purpose: defines the `LLVMMC` component and its major subdirectories.

Important symbols/configuration:
- Builds a large MC library from assembler/object-streamer/writer infrastructure plus DXContainer/ELF/GOFF/etc. backends.
- `LINK_COMPONENTS` are `BinaryFormat`, `DebugInfoDWARFLowLevel`, `Support`, `TargetParser`.
- `DEPENDS intrinsics_gen`.
- Adds `MCParser` and `MCDisassembler` subdirectories.

Dependencies:
- Central dependency hub for MC-layer object format support and assembler infrastructure.

Integration role:
- This file declares the compilation boundary for nearly all target-independent MC machinery.

Risks:
- Build composition is broad; object-format codepaths sit in the same component, so link-time or layering changes here affect many tools.

Study notes:
- Useful as an index of major MC implementation files and supported object/container formats.

## `sources/llvm-project/llvm/lib/MC/ConstantPools.cpp`
Purpose: implements per-section assembler constant pools with entry deduplication and emission.

Important symbols/configuration:
- `ConstantPool::addEntry` reuses entries for identical `MCConstantExpr` or `MCSymbolRefExpr` plus size.
- `emitEntries` naturally aligns each entry, emits a temp label, writes the value, and clears the pool.
- `AssemblerConstantPools` owns a `Section -> ConstantPool` map and supports emit-all, emit-current-section, cache clear, and add-entry operations.

Dependencies:
- Uses `MCStreamer`, `MCSection`, `MCExpr`, `MCContext`, and data-region directives.

Integration role:
- Shared MC utility for targets/assemblers that need literal pool style emission into the current section.

Risks:
- Deduplication only handles simple constant and symbol-ref expressions; more complex expressions always create new entries.
- Cache clearing is section-local and explicit, so reordering emission can affect reuse.

Study notes:
- The returned expression is always a symbol reference to the emitted temp label, not the original constant.

## `sources/llvm-project/llvm/lib/MC/DXContainerInfo.cpp`
Purpose: serializes selected DXContainer metadata payloads such as debug names and compiler version info.

Important symbols/configuration:
- `writeStruct` writes class-type structs with host-endian swapping on big-endian hosts.
- `writeString` writes a null-terminated string.
- `DebugName` tracks filename length and serializes its parameter block plus truncated filename.
- `CompilerVersion` initializes from LLVM version macros, `LLVM_REVISION`, `PACKAGE_VERSION`, and updates `ContentSizeInBytes`.

Dependencies:
- Uses DXContainer binary format structs/macros and endian utilities.

Integration role:
- Helper serialization layer for DXIL/DXContainer metadata parts emitted by MC DXContainer writers.

Risks:
- Content-size accounting is manual; `updateContentSize()` must stay in sync with actual string serialization.
- Endianness handling assumes the contained structs implement `swapBytes()` correctly.

Study notes:
- `CompilerVersion` payload is two NUL-terminated strings concatenated after the fixed parameter struct.

## `sources/llvm-project/llvm/lib/MC/DXContainerPSVInfo.cpp`
Purpose: builds and serializes DXContainer PSV runtime/signature metadata.

Important symbols/configuration:
- `FindSequence` deduplicates repeated index subsequences by scanning an accumulated `uint32_t` buffer.
- `ProcessElementList` populates the DXContainer string table, final signature elements, and shared index buffer.
- `PSVRuntimeInfo::finalize` computes counts, builds string/index tables, assigns name offsets, optionally records entry name, and byte-swaps for big-endian hosts.
- `PSVRuntimeInfo::write` serializes version-dependent runtime info layouts, resources, strings, indices, signature elements, and various mask vectors.
- `Signature::write` emits classic DXBC signature headers/elements plus a sorted string table.

Dependencies:
- Uses DXContainer PSV structs, `StringTableBuilder`, endian stream helpers, and `Triple::EnvironmentType`.

Integration role:
- Feeds DXIL/DXBC container writers with serialized PSV/signature parts used by shader tools and consumers.

Risks:
- Serialization layout depends on PSV version; incorrect version selection changes struct sizes and resource binding records.
- `FindSequence` is O(n*m); fine for small metadata, but it is purely linear scanning.
- `finalize()` must be called before `write()`; this is asserted, not auto-enforced.

Study notes:
- The code separates semantic-name string-table building from final offset patching; read `finalize()` before `write()`.

## `sources/llvm-project/llvm/lib/MC/DXContainerRootSignature.cpp`
Purpose: serializes DXContainer root signatures, including root parameters, descriptor tables, and static samplers.

Important symbols/configuration:
- `writePlaceholder` and `rewriteOffsetToCurrentByte` implement forward-offset patching inside an in-memory buffer.
- `RootSignatureDesc::computeRootParametersOffset` and `computeStaticSamplersOffset` calculate serialized layout sizes based on version and parameter types.
- `write()` emits a root-signature header, parameter headers with deferred offsets, then parameter payloads and sampler payloads.
- Version gates matter for `RootDescriptor`, `DescriptorRange`, and static sampler layouts.

Dependencies:
- Uses DXContainer RTS0 structs and little-endian stream writers.

Integration role:
- Supports MC DXContainer output by turning structured root-signature descriptions into binary container parts.

Risks:
- Offset math is manual and version-sensitive; `assert(Offset == computeStaticSamplersOffset())` is the main consistency check.
- The writer assumes little-endian serialized format and patches offsets directly into the buffer.

Study notes:
- This file is easiest to understand as a “layout calculator + patching serializer”; offset placeholders are the key mechanism.

## `sources/llvm-project/llvm/lib/MC/ELFObjectWriter.cpp`
Purpose: implements ELF relocatable object emission, including ELF headers, section layout, symbol tables, relocations, compressed debug sections, group sections, addrsig, and optional split DWO output.

Important symbols/configuration:
- `ELFWriter` owns write state for one pass (`AllSections`, `NonDwoOnly`, or `DwoOnly`) and provides header/section/symbol/relocation emission.
- `SymbolTableWriter` handles `.symtab` entry encoding and optional `.symtab_shndx` population for large section indices.
- `computeSymbolTable` classifies locals/externals, writes `STT_FILE` entries, assigns symbol indices, and records section indices.
- `writeSectionData` optionally compresses `.debug_*` sections and sets `SHF_COMPRESSED`.
- `recordRelocation` decides relocation type, addend handling, section-symbol rewriting, rename application (`.symver`), and stores relocation entries.
- `executePostLayoutBinding` finalizes `.symver`, `.weakref`, and addrsig symbol adjustments after assembly layout.

Dependencies:
- Uses large portions of MC (`MCAssembler`, `MCSectionELF`, `MCSymbolELF`, `MCExpr`, target object writer hooks), ELF binary structs, compression support, and endian writers.

Integration role:
- This is the core target-independent ELF `.o` writer used by MC assembly/object emission.
- `MCAsmBackend` chooses this writer for ELF targets and split-DWO ELF output.

Risks:
- There are many format- and target-specific special cases: MIPS relocation packing, TLS/mergeable-section symbol rules, Thumb-bit symbol values, `.symver` renaming, compressed debug section headers, and SHN_XINDEX handling.
- DWO mode forbids relocations into or out of `.dwo` sections.
- Section-symbol rewriting is optimization-sensitive; wrong choices can break linker behavior on mergeable/TLS/IFUNC cases.

Study notes:
- Read `writeObject()` first to get ordering: header, section data, groups, symtab, relocations, addrsig, strtab, then section headers.
- `recordRelocation()` is the main correctness hotspot for assembler fixups.

## `sources/llvm-project/llvm/lib/MC/GOFFObjectWriter.cpp`
Purpose: emits GOFF object files for z/OS-style targets, including record-framed output, symbol definition records, text records, relocation directory records, and end records.

Important symbols/configuration:
- `GOFFOstream` abstracts fixed-size physical records and logical-record continuation flags; it buffers one physical record at a time.
- `GOFFSymbol` is a write-only carrier for ESD record fields across SD/ED/LD/PR/ER symbol kinds.
- `GOFFWriter` drives emission: header, symbol definitions, text records, relocations, end record.
- `TextStream` adapts `raw_ostream` to chunk section contents into GOFF TXT logical records.
- `recordRelocation` in `GOFFObjectWriter` computes fixed immediate values or stores `GOFFRelocationEntry` records for later compressed RLD emission.

Dependencies:
- Uses GOFF binary definitions, GOFF MC section/symbol/attribute classes, endian helpers, and EBCDIC conversion.

Integration role:
- Target-independent MC object writer implementation for GOFF; selected by `MCAsmBackend` for `Triple::GOFF`.

Risks:
- GOFF record framing and continuation flags are manual; incorrect buffering corrupts the file format.
- Symbol names are converted to EBCDIC and length-limited; oversized names are fatal.
- Some relocation classes have strict section/definition rules and report errors instead of recovering.

Study notes:
- The file has two distinct layers: physical record writing (`GOFFOstream`) and semantic object construction (`GOFFWriter`).
- Relocations are compressed by reusing previous IDs/offsets inside RLD items, so sort order matters.

## `sources/llvm-project/llvm/lib/MC/MCAsmBackend.cpp`
Purpose: provides target-independent `MCAsmBackend` default behavior and object-writer dispatch for different object formats.

Important symbols/configuration:
- `createObjectWriter` switches on `TargetObjectWriter->getFormat()` and constructs Mach-O, COFF, ELF, SPIR-V, Wasm, GOFF, XCOFF, or DXContainer writers.
- `createDwoObjectWriter` only supports COFF, ELF, and Wasm; other formats fatal-error.
- `getFixupKindInfo` returns builtin fixup metadata for generic data/sec-rel fixups.
- `maybeAddReloc` records relocations when a fixup is unresolved.
- `isDarwinCanonicalPersonality` encodes Mach-O-specific personality-symbol canonicalization.
- `getSubtargetInfo` fetches per-fragment subtarget state.

Dependencies:
- Depends on all target-independent object-writer classes and `Triple` object-format enumeration.

Integration role:
- This is the factory/utility layer between assembler backends and concrete object writers.
- Target-specific backends subclass this and inherit default fixup/relocation behavior unless overridden.

Risks:
- Format dispatch is exhaustive and fatal on unknown formats; adding a new object format requires updating this switch.
- Default `fixupNeedsRelaxationAdvanced` is conservative (`!Resolved`), so target backends needing finer behavior must override.

Study notes:
- This file is mostly glue, but it is the central place where MC output format selection happens.
