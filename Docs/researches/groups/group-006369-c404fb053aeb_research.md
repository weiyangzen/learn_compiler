## `sources/llvm-project/llvm/lib/Object/Object.cpp`
- Purpose: C API bridge for LLVM’s object/binary library, exposing binary creation, object/section/symbol/relocation iteration, and basic accessors through `llvm-c/Object.h`.
- Important symbols: `wrap`/`unwrap` helpers reinterpret opaque C handles to C++ types; `LLVMCreateBinary`, `LLVMCreateObjectFile`, `LLVMGetSections`, `LLVMGetSymbols`, `LLVMGetRelocations`, and the `LLVMGet*` accessors are the public surface.
- Dependencies/integration: delegates almost everything to `Binary`, `ObjectFile`, `MachOUniversalBinary`, and iterator types from `llvm/Object/*`; ownership is manual via `new`/`delete`, `strdup`, and `safe_malloc`.
- Risks: many failures call `report_fatal_error` instead of returning recoverable errors; pointer lifetime of returned `const char *` often depends on backing object/section storage; `LLVMGetRelocationValueString` is a stub returning `""`; `LLVMCreateObjectFile` consumes the passed memory buffer and drops detailed parse errors.

## `sources/llvm-project/llvm/lib/Object/ObjectFile.cpp`
- Purpose: format-independent `ObjectFile` base implementation plus the central file-magic dispatch for constructing concrete object readers.
- Important symbols: `ObjectFile::createObjectFile(...)` switches on `file_magic`; `makeTriple()` derives a target triple from object metadata; `getSymbolValue`, `hasDebugInfo`, `getRelocatedSection`, and `isReflectionSectionStrippable` provide default/shared behavior.
- Dependencies/integration: routes to ELF/Mach-O/COFF/XCOFF/Wasm/DXContainer creators; depends on `BinaryFormat/Magic`, `Triple`, and per-format subclasses like `COFFObjectFile`.
- Risks: many default helpers intentionally return conservative results (`false`, `0`, identity relocation section); unsupported magic kinds collapse to `invalid_file_type`; some error paths still `consumeError` with TODO comments.

## `sources/llvm-project/llvm/lib/Object/OffloadBinary.cpp`
- Purpose: parse, write, and extract LLVM offload binary containers and discover embedded device images in objects, bitcode, archives, or raw offload blobs.
- Important symbols: `SharedMemoryBuffer`, `extractOffloadFiles`, `OffloadBinary::extractHeader`, `OffloadBinary::create`, `OffloadBinary::write`, `extractOffloadBinaries`, and the string/enum converters for `OffloadKind` and `ImageKind`.
- Dependencies/integration: integrates with `ObjectFile`, `Archive`, lazy IR module loading, ELF section typing, and `StringTableBuilder`; produces `OffloadFile` objects backed by shared memory.
- Risks: correctness depends on alignment checks and sometimes copying buffers to restore alignment; header/entry validation is explicit but limited to visible bounds checks; `areTargetsCompatible` only implements extra feature logic for AMDGPU and intentionally rejects exact matches.

## `sources/llvm-project/llvm/lib/Object/OffloadBundle.cpp`
- Purpose: read raw or compressed offload bundles, walk fat binaries, extract code objects, and compress/decompress bundle payloads.
- Important symbols: `extractOffloadBundle`, `OffloadBundleFatBin::readEntries/create/extractBundle`, `extractOffloadBundleFatBinary`, `extractCodeObject`, `extractOffloadBundleByURI`, and `CompressedOffloadBundle::{compress,decompress}` with versioned header parsing via `CompressedBundleHeader::tryParse`.
- Dependencies/integration: uses `ObjectFile`, `Archive`, IR parsing, `BinaryStreamReader`, compression backends, MD5, and `FileOutputBuffer`; works on bundle sections found in ELF/COFF objects.
- Risks: COFF fat-binary extraction is explicitly unsupported in one path; decompression verifies hashes only for verbose reporting, not as a hard failure path; version handling spans multiple header layouts and manual size accounting, so format drift is a study point.

## `sources/llvm-project/llvm/lib/Object/RecordStreamer.cpp`
- Purpose: `MCStreamer` implementation that records symbol definition/use/global/weak state while assembly is parsed, then materializes `.symver` aliases with matching bindings.
- Important symbols: state transitions in `markDefined`, `markGlobal`, `markUsed`; overrides of `emitLabel`, `emitAssignment`, `emitSymbolAttribute`; `SymverAliasMap`; `flushSymverDirectives`.
- Dependencies/integration: sits between MC layer and IR `Module`; uses `Mangler` plus IR `GlobalValue` lookup to recover linkage when assembly alone is insufficient.
- Risks: binding recovery is heuristic across asm and IR views; `.symver` handling has a TODO around raw `"@@@"` semantics; many streamer callbacks only record metadata and do not emit format-specific output.

## `sources/llvm-project/llvm/lib/Object/RecordStreamer.h`
- Purpose: declaration of the recording streamer and its symbol-state model.
- Important symbols: `enum State { NeverSeen, Global, Defined, DefinedGlobal, DefinedWeak, Used, UndefinedWeak }`, `Symbols`, `SymverAliasMap`, `flushSymverDirectives()`, and iterator typedefs for recorded symbols and aliases.
- Dependencies/integration: subclasses `MCStreamer`; depends on `Module`, `MCSymbol`, `MapVector`, and `StringMap`.
- Risks/study notes: several format-specific directives are overridden as no-ops to avoid base-class crashes during parsing; this makes the class intentionally incomplete as an emitter and best viewed as metadata collection infrastructure.

## `sources/llvm-project/llvm/lib/Object/RelocationResolver.cpp`
- Purpose: table of architecture/object-format-specific relocation support predicates and resolver functions, plus dispatch via `getRelocationResolver` and execution via `resolveRelocation`.
- Important symbols: `supports*`/`resolve*` pairs for ELF, COFF, Mach-O, and Wasm targets; `isAMDGPU`; `getELFAddend`; `getRelocationResolver`; `resolveRelocation`.
- Dependencies/integration: depends on `ObjectFile`, `RelocationRef`, per-format constants (`ELF.h`, `COFF.h`, `MachO.h`, `Wasm.h`), and `Triple`.
- Risks: support is intentionally partial and many unsupported targets return `{nullptr, nullptr}`; some paths hard-fail on addend extraction errors; several formulas have caveats (`FIXME` for MIPS32 implicit addends, Wasm mostly returning `LocData`); RELA handling special-cases LoongArch and RISC-V to preserve both `LocData` and `Addend`.

## `sources/llvm-project/llvm/lib/Object/SFrameParser.cpp`
- Purpose: endian-parameterized parser for SFrame unwind data with safe slicing, FDE/FRE traversal, and ABI-facing offset helpers.
- Important symbols: `getDataSlice*` helpers, `SFrameParser<E>::create`, `getAuxHeader`, `fdes`, `fres`, `FallibleFREIterator::inc`, `getAbsoluteStartAddress`, `getCFAOffset`, `getRAOffset`, `getFPOffset`, `getExtraOffsets`.
- Dependencies/integration: consumes `BinaryFormat/SFrame.h` structures directly from byte spans and returns `Expected`/`Error`; explicitly instantiates big- and little-endian parsers.
- Risks: only `sframe::Version::V2` is accepted; parsing relies on reinterpretation of raw bytes into packed structs; offset interpretation is explicitly ABI-specific and may need changes for new ABIs.

## `sources/llvm-project/llvm/lib/Object/SymbolSize.cpp`
- Purpose: compute symbol sizes across object formats, using native format metadata when available and address-gap heuristics otherwise.
- Important symbols: `compareAddress`, `getSectionID`, `getSymbolSectionID`, `computeSymbolSizes`.
- Dependencies/integration: special-cases `ELFObjectFileBase`, `XCOFFObjectFile`, and `WasmObjectFile`; for other formats it sorts `SymEntry` records and section-end sentinels.
- Risks: non-ELF/XCOFF/Wasm sizes are inferred from ordering, so equal-address aliases share the same derived size and gaps define symbol extent; value lookup failures are fatal.

## `sources/llvm-project/llvm/lib/Object/SymbolicFile.cpp`
- Purpose: factory and base implementation for “symbolic” files, i.e. binaries that at least expose symbols, including native objects, bitcode, and import libraries.
- Important symbols: `SymbolicFile::createSymbolicFile`, `isSymbolicFile`, constructor/destructor.
- Dependencies/integration: dispatches to `IRObjectFile`, `ObjectFile`, and `COFFImportFile`; when given relocatable native objects plus an `LLVMContext`, it probes for embedded bitcode via `IRObjectFile::findBitcodeInObject`.
- Risks: bitcode is only considered symbolic when a context is supplied; for ELF/Mach-O/COFF relocatables with embedded bitcode, the IR view can replace the native object view; unsupported magic kinds end in `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Object/TapiFile.cpp`
- Purpose: adapter turning a TextAPI `InterfaceFile` plus architecture selection into a `SymbolicFile` of exported/imported symbols.
- Important symbols: helper `getFlags`/`getType`; `TapiFile` constructor populating `Symbols`; `moveSymbolNext`, `printSymbolName`, `getSymbolType`, `getSymbolFlags`, `symbol_begin/end`.
- Dependencies/integration: depends on `llvm/TextAPI/*` and Mach-O naming conventions, especially Objective-C class/metaclass/ivar prefixes.
- Risks: this is symbol-only metadata, not a real object layout; Objective-C symbol synthesis has a macOS+i386 special case using ObjC1 naming, which is important when comparing against modern ObjC2 outputs.

## `sources/llvm-project/llvm/lib/Object/TapiUniversal.cpp`
- Purpose: parse a text-based stub “universal” container and flatten its top-level plus inlined documents into arch-specific library entries.
- Important symbols: `TapiUniversal` constructor, `FlattenObjectInfo` lambda, `ObjectForArch::getAsObjectFile`, `TapiUniversal::create`.
- Dependencies/integration: uses `TextAPIReader::get` to obtain an `InterfaceFile`, then produces `TapiFile` views per architecture/document entry.
- Risks: constructor reports parse failure through an out-parameter `Error`; `ObjectForArch` relies on stored document indices and asserts on index validity rather than returning structured runtime errors there.

## `sources/llvm-project/llvm/lib/Object/WasmObjectFile.cpp`
- Purpose: full Wasm object/shared-module parser and `ObjectFile` implementation, including section parsing, symbol table construction, relocations, custom metadata, and object-model queries.
- Important symbols: low-level readers (`readULEB128`, `readInitExpr`, `readSection`), `WasmObjectFile` constructor, `parse*Section` family, symbol/section/relocation accessors, `WasmSectionOrderChecker`, and helpers like `isValid*Index`/`getDefinedFunction`.
- Dependencies/integration: ties into `ObjectFile`/`SymbolicFile`, Wasm binary constants, LEB decoding, and LLVM error machinery; custom sections drive object semantics (`linking`, `name`, `dylink`, `reloc.*`, `target_features`, `producers`).
- Risks: mixed error strategy: many parse issues return `Error`, but primitive readers use `report_fatal_error`; some functionality is explicitly unsupported or partial (`compact import` format, unmodeled non-function composite types, symbol alignment/common size methods); symbol meaning changes depending on `HasLinkingSection`/`HasDylinkSection`, so parsing order and section-order validation matter.

## `sources/llvm-project/llvm/lib/Object/WindowsMachineFlag.cpp`
- Purpose: map textual `/machine:` spellings to COFF machine enums and back.
- Important symbols: `getMachineType(StringRef)` and `machineToStr(COFF::MachineTypes)`.
- Dependencies/integration: used by Windows/COFF-facing tooling such as resource-object generation; depends on `COFF.h` and `StringSwitch`.
- Risks/study notes: accepted spellings are a deliberate subset/superset aligned with Microsoft `lib.exe`; reverse mapping only handles known machine types and otherwise hits `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Object/WindowsResource.cpp`
- Purpose: parse `.res` resource files, merge/deduplicate them into a tree model, and emit a synthetic COFF object with `.rsrc$01` and `.rsrc$02` sections plus relocations and symbols.
- Important symbols: `WindowsResource`, `ResourceEntryRef`, `WindowsResourceParser` and its `TreeNode`, duplicate-manifest handling (`cleanUpManifests`, `shouldIgnoreDuplicate`), and `WindowsResourceCOFFWriter` with layout/write phases.
- Dependencies/integration: uses binary stream readers, COFF structures, UTF-16 conversion, machine-type mapping, and manual file layout/alignment; writer produces relocations keyed to resource data symbols.
- Risks: heavy manual offset/alignment arithmetic makes layout bugs high-impact; duplicate handling is policy-sensitive, especially MinGW manifest exceptions; relocation type choice is machine-specific and limited to visible cases; parser treats malformed headers/trees as structured parse errors but also relies on tree mutation side effects like `shiftDataIndexDown`.
