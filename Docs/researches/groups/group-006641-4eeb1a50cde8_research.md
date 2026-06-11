## `sources/llvm-project/llvm/lib/TextAPI/TextStub.cpp`
- Purpose: core YAML reader/writer for Mach-O TextAPI `.tbd` formats v1-v4, plus dispatch to JSON v5 helpers. It normalizes between on-disk schemas and `InterfaceFile`.
- Important symbols: `ExportSection`, `UndefinedSection`, `SymbolSection`, `MetadataSection`, `UmbrellaSection`, `UUIDv4`; `MappingTraits<>` specializations; `NormalizedTBD` for v1-v3 and `NormalizedTBD_V4` for v4; `TextAPIReader::canRead/get`; `TextAPIWriter::writeToStream`.
- Dependencies: `TextAPIContext` carries parse mode, path, and `SkipUnknownTriples`; YAML traits from `llvm/Support/YAMLTraits.h`; Mach-O/TextAPI model types such as `InterfaceFile`, `Target`, `ArchitectureSet`, `PackedVersion`, `SymbolFlags`.
- Integration role: this is the format boundary for TextAPI. It groups symbols by arch/target, converts old Objective-C encodings for v1-v2 into v3/v4 model forms, preserves multi-document files, and routes v5 JSON to `getInterfaceFileFromJSON` / `serializeInterfaceFileToJSON`.
- Risks: `canRead()` uses simple prefix/suffix heuristics; `TextAPIReader::get()` assumes `Files.front()` exists after YAML parse; v4 parsing deliberately drops invalid targets when `SkipUnknownTriples` is enabled, which can silently shrink metadata/symbol coverage; older TBD formats default all symbols to `SymbolFlags::Data` because segment provenance is unavailable.
- Study notes: follow `MappingTraits<const InterfaceFile *>` first, then `NormalizedTBD{,_V4}::denormalize()`, then the reader/writer entrypoints. The biggest design theme is version-specific schema adaptation without changing the in-memory `InterfaceFile` model.

## `sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.cpp`
- Purpose: shared YAML scalar/enum/bitset conversions used by Text Stub parsing and serialization.
- Important symbols: `ScalarTraits<FlowStringRef>`, `ScalarEnumerationTraits<ObjCConstraintType>`, `ScalarTraits<PlatformSet>`, `ScalarBitSetTraits<ArchitectureSet>`, `ScalarTraits<Architecture>`, `ScalarTraits<PackedVersion>`, `ScalarTraits<SwiftVersion>`, `ScalarTraits<UUID>`.
- Dependencies: `TextAPIContext` for file-version-sensitive parsing, `StringSwitch` for platform decoding, Mach-O enums and helper parsers such as `getArchitectureFromName()`.
- Integration role: centralizes YAML spelling differences and version quirks, especially `zippered` platform handling for TBD v3 and legacy Swift ABI spellings.
- Risks: `ScalarTraits<Architecture>::input()` always returns success even if `getArchitectureFromName()` yields an invalid/unknown architecture; `UUID` parsing/output is effectively a stub and intentionally non-semantic; platform parsing rejects `maccatalyst` except in v3, so schema/version mismatches fail here.
- Study notes: this file is mostly policy. If a YAML token is accepted or printed differently across formats, the rule usually lives here rather than in `TextStub.cpp`.

## `sources/llvm-project/llvm/lib/TextAPI/TextStubCommon.h`
- Purpose: declarations and type aliases shared by YAML and JSON text stub implementations.
- Important symbols: `using UUID = std::pair<llvm::MachO::Target, std::string>;`, `enum TBDFlags`, strong typedefs `FlowStringRef` and `SwiftVersion`, forward declarations for JSON v5 helpers.
- Dependencies: LLVM YAML trait macros, TextAPI model headers (`Architecture.h`, `InterfaceFile.h`, `Platform.h`, `Target.h`).
- Integration role: common ABI surface between `TextStub.cpp` and `TextStubV5.cpp`; defines the flag vocabulary reused in both YAML and JSON serializers.
- Risks: `TBDFlags` includes values like `InstallAPI` and `SimulatorSupport`, but not every format path serializes/consumes every flag consistently; `UUID` is kept for backwards parsing compatibility but is documented as ignored.
- Study notes: treat this as the schema support header. It tells you which primitive types the serializers specialize and which flags are supposed to round-trip.

## `sources/llvm-project/llvm/lib/TextAPI/TextStubV5.cpp`
- Purpose: JSON parser/serializer for TextAPI TBD v5 documents.
- Important symbols: `JSONSymbol`, `InOrderAttrToTargets`, `TBDKey`/`Keys`, `JSONStubError`, helpers like `getRequiredValue`, `collectFromArray`, and the `StubParser` namespace; public entrypoints `MachO::getInterfaceFileFromJSON()` and `serializeInterfaceFileToJSON()`.
- Dependencies: `llvm::json`, TextAPI `InterfaceFile`, `Target`, `PackedVersion`, `SymbolFlags`, plus target formatting helpers such as `getTargetTripleName()` / `getOSAndEnvironmentName()`.
- Integration role: converts the richer v5 JSON schema into `InterfaceFile`, including multi-library `"libraries"` documents, segmented symbol sections (`text` vs `data`), per-target metadata, rpaths, and v5-only flags like simulator support.
- Risks: several sections intentionally “take first for now” (`install_names`, version arrays, swift ABI arrays), so multi-entry arrays are not fully modeled; `getTargets()`/other parsers silently fall back to enclosing target lists when a section target parse fails; `getUmbrellaSection()` stores `Targets` rather than `MappedTargets`, which looks like a likely target-association bug; undefined symbols are only serialized when the file is not two-level namespace.
- Study notes: read parse and serialize halves together. The code is schema-driven and mostly symmetric, but there are deliberate asymmetries around defaults, insertion order (`rpaths`), and fallback handling.

## `sources/llvm-project/llvm/lib/TextAPI/Utils.cpp`
- Purpose: Darwin/TextAPI utility helpers for path handling, visibility classification, glob parsing, alias parsing, and platform filtering.
- Important symbols: `replace_extension`, `shouldSkipSymLink`, `make_relative`, `isPrivateLibrary`, `createRegexFromGlob`, `parseAliasList`, `getPathsForPlatform`.
- Dependencies: LLVM path/filesystem utilities, `Regex`, `TextAPIError`, and `parseSymbol()`/alias-related types from TextAPI headers not shown here.
- Integration role: support code for tooling around stub generation and library classification rather than serialization itself.
- Risks: `make_relative()` computes absolutes into `Src`/`Dst` but then resets `Src` from the original `From`, which may be surprising; `isPrivateLibrary()` encodes Apple path policy with many hard-coded prefixes and could drift if platform conventions change; glob-to-regex treats `**` specially only at path-boundary positions.
- Study notes: `isPrivateLibrary()` is the most policy-heavy function. `parseAliasList()` is straightforward but important if alias files are user-supplied, because malformed lines become `InvalidInputFormat`.

## `sources/llvm-project/llvm/lib/ToolDrivers/CMakeLists.txt`
- Purpose: top-level build wiring for LLVM tool-driver libraries in this subtree.
- Important configuration: `add_subdirectory(llvm-dlltool)` and `add_subdirectory(llvm-lib)`.
- Dependencies: delegates all real build logic to child directories.
- Integration role: ensures both Windows archive/import-library driver components are part of the build graph.
- Risks: none in code terms; build inclusion is all-or-nothing from this directory.
- Study notes: useful only as an entry point for locating the two driver implementations.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-dlltool/CMakeLists.txt`
- Purpose: build recipe for the `LLVMDlltoolDriver` component.
- Important configuration: TableGen from `Options.td` into `Options.inc`; public target `DllOptionsTableGen`; component library `LLVMDlltoolDriver` built from `DlltoolDriver.cpp`.
- Dependencies: links `BinaryFormat`, `Object`, `Option`, `Support`, `TargetParser`; depends on generated option parser defs.
- Integration role: defines the driver as a reusable LLVM component, not just a standalone executable.
- Risks: generated `Options.inc` is a hard dependency for compile success and option ID stability.
- Study notes: the library boundary is thin; almost all behavior is in `DlltoolDriver.cpp`.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-dlltool/DlltoolDriver.cpp`
- Purpose: `dlltool.exe`-compatible driver for generating/import-library metadata and identifying DLL names from import libraries.
- Important symbols: `DllOptTable`, `getEmulation`, `getMachine`, `getPrefix`, `parseModuleDefinition`, `forEachCoff`, `identifyImportName`, `doIdentify`, `llvm::dlltoolDriverMain`.
- Dependencies: COFF/archive/object parsers, COFF import-library writer support, `parseCOFFModuleDefinition`, target triple parsing, generated `Options.inc`.
- Integration role: command-line façade over COFF import-library creation and import-library introspection; supports MinGW-style `.def` parsing and ARM64EC native export merging.
- Risks: many errors print directly to `errs()` and return integer status rather than structured diagnostics; `doIdentify()` accepts multiple names unless `--identify-strict` is set; target inference from program prefix is heuristic; the `-k` kill-at rewrite mutates export naming semantics for i386 only.
- Study notes: there are two main flows: `--identify` scans archive members for `.idata$6/.idata$7`, while normal mode parses `.def` files and calls `writeImportLibrary()`. The compatibility behavior comments are worth reading closely.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-dlltool/Options.td`
- Purpose: TableGen definition of `llvm-dlltool` CLI options.
- Important configuration: functional options `-m/--machine`, `-l/--output-lib`, `-D/--dllname`, `-d/--input-def`, `-N/--input-native-def`, `-k/--kill-at`, `--no-leading-underscore`, `-I/--identify`, `--identify-strict`; compatibility no-op flags `-S`, `-f`, `-t`.
- Dependencies: `llvm/Option/OptParser.td` and the driver’s generated `Options.inc`.
- Integration role: single source of truth for option IDs, aliases, and help text consumed by `DlltoolDriver.cpp`.
- Risks: compatibility flags are accepted but ignored, which preserves UX compatibility but can hide user misconceptions.
- Study notes: compare directly against `dlltoolDriverMain()` to see which options are truly semantic.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/CMakeLists.txt`
- Purpose: build recipe for the `LLVMLibDriver` component.
- Important configuration: `LLVM_LINK_COMPONENTS` baseline, TableGen for `Options.inc`, `LibOptionsTableGen`, component library from `LibDriver.cpp`, `intrinsics_gen` dependency, link set includes `TargetParser`.
- Dependencies: LLVM option/object/bitcode/archive infrastructure.
- Integration role: packages the `lib.exe`-compatible driver for reuse by `llvm-lib` and `lld-link /lib`.
- Risks: option parser generation is required at build time; component links both `BitReader` and `Object` because it accepts bitcode and object/archive inputs.
- Study notes: unlike the dlltool build, this target explicitly depends on `intrinsics_gen`, though the source shown here does not use intrinsics directly.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/LibDriver.cpp`
- Purpose: `lib.exe`-compatible archive/import-library driver with support for COFF objects, bitcode, resources, import libraries, and nested archives.
- Important symbols: `LibOptTable`, `getDefaultOutputPath`, `getSearchPaths`, `findInputFile`, `doList`, `getCOFFFileMachine`, `getBitcodeFileMachine`, `machineMatches`, `appendFile`, `llvm::libDriverMain`.
- Dependencies: archive writer, COFF parser, bitcode triple reader, Windows machine helpers, `.def` parser, generated `Options.inc`, environment variable `LIB`.
- Integration role: handles two major modes: `/def` import-library generation via `writeImportLibrary()`, and general `.lib` creation via `writeArchive()`. Also implements MSVC-compatible behaviors such as response-file expansion, reverse listing order, archive flattening, and path-based deduplication.
- Risks: many fatal paths call `exit(1)` from helpers, so the driver is not library-friendly internally; machine inference is strict and ARM64EC has special rejection/compat rules; adding an archive recursively extracts members rather than nesting, which is compatibility-driven but non-obvious; thin archive path rewriting only adjusts relative names.
- Study notes: `appendFile()` is the core normalization step. It validates file kind, recursively expands archives, and enforces library-machine consistency before `writeArchive()` ever runs.

## `sources/llvm-project/llvm/lib/ToolDrivers/llvm-lib/Options.td`
- Purpose: TableGen definition of `llvm-lib` CLI syntax, including both `/` and `-` prefixes for MSVC compatibility.
- Important configuration: helper classes `F`, `P`, and boolean multiclass `B`; functional options like `/ignore`, `/libpath`, `/list`, `/out`, `/def`, `/defArm64Native`, `/llvmlibthin`, `/llvmlibindex[:no]`, `/llvmlibempty`, `/machine`, `/WX[:no]`, `/help`; compatibility no-ops `/ltcg`, `/nodefaultlib`, `/nologo`, `/subsystem`, `/verbose`.
- Dependencies: `llvm/Option/OptParser.td`.
- Integration role: drives generated parser tables used in `LibDriver.cpp`.
- Risks: multiple spellings and empty-name help alias (`/??`, `/?`) make parsing compatibility-sensitive; several accepted MSVC flags are intentionally ignored.
- Study notes: the custom `F`/`P` wrappers explain why the driver can parse both slash and dash forms without extra code.

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombine.cpp`
- Purpose: main implementation of the aggressive instruction-combining function pass, focused on uncommon but profitable multi-instruction pattern rewrites.
- Important symbols: `foldSelectSplitCTTZ`, `foldSelectSplitCTLZ`, `foldGuardedFunnelShift`, `foldAnyOrAllBitsSet`, `tryToRecognizePopCount{,1,2n3}`, `tryToFPToSat`, `tryToRecognizeTableBasedCttz`, `tryToRecognizeTableBasedLog2`, `foldConsecutiveLoads`, `foldConsecutiveStores`, `foldPatternedLoads`, `StrNCmpInliner`, `foldMemChr`, `foldLibCalls`, `foldMulHigh`, `foldUnusualPatterns`, `runImpl`, `AggressiveInstCombinePass::run`.
- Dependencies: broad analysis stack (`AA`, `AC`, `DT`, `TTI`, `TLI`), IR pattern matching, constant folding, profile metadata utilities, `BasicBlockUtils`, `BuildLibCalls`, and the local `TruncInstCombine`.
- Integration role: this is the pass driver and pattern catalog. It mixes IR canonicalization, target-cost gating, CFG rewrites, library-call lowering, memory-combine transforms, and arithmetic idiom recognition, then cleans up dead instructions.
- Risks: many transforms rely on one-use, dominance, legality, or target-cost heuristics; mistakes here can cause poison/undef regressions, so several folds explicitly add `freeze`, preserve branch metadata, or skip small integer widths. `foldLibCalls()` must run last in the per-instruction sequence because it can erase the current instruction.
- Study notes: the file is best read in clusters: bit-twiddling idioms, table-recognition idioms, load/store combining, libc call inlining, and multiply-high recognition. The pass is intentionally conservative on legality and profitability.

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombineInternal.h`
- Purpose: internal declaration header for the truncate-expression subpass used by aggressive instcombine.
- Important symbols: class `TruncInstCombine`, nested `Info` struct, `Worklist`, `InstInfoMap`, and methods such as `buildTruncExpressionGraph`, `getMinBitWidth`, `getBestTruncatedType`, `getReducedOperand`, `ReduceExpressionGraph`.
- Dependencies: `MapVector`, `SmallVector`, `ValueTracking`, `KnownBits`, plus forward declarations for analyses and IR classes.
- Integration role: separates the trunc-graph reduction machinery from the main pattern file while keeping it internal to this library.
- Risks: the optimization explicitly depends on dominance, known-bits reasoning, and “no extra users outside the graph” constraints; mis-modeling any of those would duplicate work or miscompile loops/PHIs.
- Study notes: read this before `TruncInstCombine.cpp`; it defines the graph-based reduction model and the meaning of `ValidBitWidth`, `MinBitWidth`, and `NewValue`.

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/CMakeLists.txt`
- Purpose: build recipe for the aggressive instcombine pass library.
- Important configuration: builds `LLVMAggressiveInstCombine` from `AggressiveInstCombine.cpp` and `TruncInstCombine.cpp`; adds transform include dirs; depends on `intrinsics_gen`; links `Analysis`, `Core`, `Support`, `TransformUtils`.
- Dependencies: LLVM pass infrastructure and generated intrinsics.
- Integration role: packages the pass implementation into LLVM’s transform library set.
- Risks: none beyond normal component linkage; `intrinsics_gen` is required because the sources emit/inspect many LLVM intrinsics.
- Study notes: this confirms the pass is a two-file implementation: the main pattern engine plus trunc-expression reducer.

## `sources/llvm-project/llvm/lib/Transforms/AggressiveInstCombine/TruncInstCombine.cpp`
- Purpose: implements graph-wide bitwidth reduction for expressions post-dominated by a `trunc`, replacing a wide DAG with an equivalent narrower DAG when legal and profitable.
- Important symbols: `getRelevantOperands`, `TruncInstCombine::buildTruncExpressionGraph`, `getMinBitWidth`, `getBestTruncatedType`, `getReducedOperand`, `ReduceExpressionGraph`, `run`; statistics `NumExprsReduced` and `NumInstrsReduced`.
- Dependencies: `KnownBits`, `ConstantFolding`, `DataLayout`, `DominatorTree`, `IRBuilder`, and analysis helpers exposed through `AggressiveInstCombineInternal.h`.
- Integration role: this is an internal subpass invoked first by `runImpl()` in `AggressiveInstCombine.cpp`; it specializes in whole-expression narrowing rather than local algebraic combines.
- Risks: only a limited opcode set is supported; PHIs require careful two-phase reconstruction; vector cases are intentionally more conservative to avoid introducing illegal/suboptimal vector types; shift/udiv/urem nodes can force bailout if minimum safe width reaches the original width.
- Study notes: the key workflow is: build candidate graph, reject if users escape, compute minimum safe width from trunc demand plus known-bits/sign-bits constraints, rebuild narrowed graph, then erase the old graph in reverse order.
