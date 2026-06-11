## `sources/llvm-project/llvm/lib/IRPrinter/CMakeLists.txt`
- Purpose: declares `LLVMIRPrinter` as an LLVM component library built from `IRPrintingPasses.cpp`.
- Key config: exports headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/IRPrinter`; depends on generated intrinsics via `intrinsics_gen`.
- Dependencies: links `Analysis`, `Core`, and `Support`, which matches pass execution plus IR/output utilities used by the implementation.
- Integration/study notes: this is a small leaf library that packages IR-printing passes for the pass pipeline.

## `sources/llvm-project/llvm/lib/IRPrinter/IRPrintingPasses.cpp`
- Purpose: implements new-pass-manager printing passes for modules and functions.
- Key symbols: `PrintModulePass`, `PrintFunctionPass`, `run(Module&, ModuleAnalysisManager&)`, `run(Function&, FunctionAnalysisManager&)`; options include `Banner`, `ShouldPreserveUseListOrder`, and `EmitSummaryIndex`.
- Dependencies/integration: uses `llvm::isFunctionInPrintList` and `forcePrintModuleIR()` from print-pass support, `dbgs()` as the default sink, and `ModuleSummaryIndexAnalysis` when summary emission is requested. Both passes return `PreservedAnalyses::all()` because they are observational.
- Risks/study notes: module printing has two modes: full module when `"*"` matches, otherwise selected functions only. `PrintFunctionPass` may print the whole parent module instead of a single function when `forcePrintModuleIR()` is enabled, so consumers need to understand that output volume depends on global print settings.

## `sources/llvm-project/llvm/lib/IRReader/CMakeLists.txt`
- Purpose: declares `LLVMIRReader`, built from `IRReader.cpp`.
- Key config: installs headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/IRReader`; depends on `intrinsics_gen`.
- Dependencies: links `AsmParser`, `BitReader`, `Core`, and `Support`, reflecting the text-IR/bitcode split in the implementation.
- Integration/study notes: this is the front door for loading LLVM IR from files/buffers in both C++ and C APIs.

## `sources/llvm-project/llvm/lib/IRReader/IRReader.cpp`
- Purpose: provides file/buffer entry points for loading LLVM IR, dispatching between assembly parsing and bitcode parsing, plus a C API wrapper.
- Key symbols: `getLazyIRModule`, `getLazyIRFileModule`, `parseIR`, `parseIRFile`, `LLVMParseIRInContext`, `LLVMParseIRInContext2`; timing constants `TimeIRParsing*` drive `NamedRegionTimer`.
- Dependencies/integration: uses `isBitcode`, `getOwningLazyBitcodeModule`, `parseBitcodeFile`, `parseAssembly`, `MemoryBuffer`, `SMDiagnostic`, and `AsmParserContext`. `ParserCallbacks.DataLayout` is threaded into assembly parsing for caller customization.
- Risks/study notes: errors from bitcode readers are normalized into `SMDiagnostic` text. The C API allocates `OutMessage` with `strdup`, so callers must free it. `parseIRFile` opens input as text but still probes for bitcode first, so the actual format decision stays in `parseIR`.

## `sources/llvm-project/llvm/lib/InterfaceStub/CMakeLists.txt`
- Purpose: declares `LLVMInterfaceStub`, built from ELF/object and YAML/text stub handlers.
- Key config: sources are `ELFObjHandler.cpp`, `IFSHandler.cpp`, and `IFSStub.cpp`.
- Dependencies: links `BinaryFormat`, `MC`, `Object`, `Support`, and `TargetParser`, matching ELF layout work, YAML/IFS conversion logic, and object-file parsing.
- Integration/study notes: this library sits between binary object metadata and LLVM’s textual interface-stub format.

## `sources/llvm-project/llvm/lib/InterfaceStub/ELFObjHandler.cpp`
- Purpose: converts between ELF binaries and `IFSStub` representations, and can synthesize a minimal ELF stub binary from an `IFSStub`.
- Key symbols: `DynamicEntries`, `ELFStubBuilder`, `DynSym`, `populateDynamic`, `populateSymbols`, `buildStub`, `readELFFile`, `writeBinaryStub`, `writeELFBinaryToFile`; helper builders for string, symbol, and dynamic tables.
- Dependencies/integration: relies on `llvm::object::ELFObjectFile`, `ELFFile`, `StringTableBuilder`, `FileOutputBuffer`, and the enum-conversion helpers from `IFSStub`. `readELFFile` dispatches across `ELF32/64` and little/big-endian object types.
- Risks/study notes: the generated stub is intentionally skeletal: it builds section tables like `.dynsym`, `.dynstr`, `.dynamic`, `.shstrtab`, but no richer loadable image. Error reporting is carefully wrapped with `appendToError` to preserve context. One visible sharp edge is that `DT_STRSZ` is populated from `DynSym.Size`, which looks inconsistent with the surrounding logic that treats it as dynamic string-table size.

## `sources/llvm-project/llvm/lib/InterfaceStub/IFSHandler.cpp`
- Purpose: defines YAML serialization/deserialization for interface stubs and implements target/symbol post-processing utilities.
- Key symbols: YAML traits for `IFSSymbolType`, `IFSEndiannessType`, `IFSBitWidthType`, `IFSTarget`, `IFSSymbol`, `IFSStub`, `IFSStubTriple`; runtime helpers `usesTriple`, `readIFSFromBuffer`, `writeIFSToOutputStream`, `overrideIFSTarget`, `validateIFSTarget`, `parseTriple`, `stripIFSTarget`, `filterIFSSyms`.
- Dependencies/integration: uses LLVM YAML I/O, ELF arch-name conversion helpers, `Triple`, `GlobPattern`, and `erase_if`. It supports two text encodings: explicit ELF target fields or a target triple.
- Risks/study notes: `usesTriple` is a line-based heuristic before YAML parsing, so formatting quirks around `Target:` could affect which structure is parsed. Validation is strict for unsupported arch/symbol types and for conflicting overrides. `filterIFSSyms` composes predicates functionally, so repeated exclusions stack cleanly.

## `sources/llvm-project/llvm/lib/InterfaceStub/IFSStub.cpp`
- Purpose: provides basic value-type operations for stub objects plus ELF/IFS enum conversion helpers.
- Key symbols: copy/move constructors for `IFSStub` and `IFSStubTriple`; `IFSTarget::empty`; converters `convertIFSBitWidthToELF`, `convertIFSEndiannessToELF`, `convertIFSSymbolTypeToELF`, `convertELFBitWidthToIFS`, `convertELFEndiannessToIFS`, `convertELFSymbolTypeToIFS`.
- Dependencies/integration: maps directly against `llvm::ELF` constants and is consumed by both the YAML handler and ELF object handler.
- Risks/study notes: ELF-to-IFS conversion tolerates unknown inputs by returning `Unknown`; the reverse direction is stricter and uses `llvm_unreachable`, so callers must validate before emitting ELF.

## `sources/llvm-project/llvm/lib/LTO/CMakeLists.txt`
- Purpose: declares the main `LLVMLTO` component library, including modern LTO, ThinLTO backends, legacy codegen support, and helper utilities.
- Key config: sources cover orchestration (`LTO.cpp`), backend execution (`LTOBackend.cpp`), legacy APIs (`LTOModule.cpp`, `LTOCodeGenerator.cpp`), ThinLTO codegen, and compiler-used updates.
- Dependencies: very broad link surface across IPO, object/bitcode, passes, codegen, target, remarks, plugins, threading, and support libraries; also links `${LLVM_PTHREAD_LIB}`.
- Integration/study notes: this is the aggregation point for both new and legacy LTO flows, so the dependency list is a good map of the subsystem’s breadth.

## `sources/llvm-project/llvm/lib/LTO/LTO.cpp`
- Purpose: orchestrates end-to-end LTO/ThinLTO linking: input ingestion, symbol resolution, summary/index manipulation, internalization/promotion, import/export planning, caching, and backend dispatch.
- Key symbols: cache-key builders `computeLTOCacheKey`/`recomputeLTOCacheKey`; symbol-resolution transforms `thinLTOResolvePrevailingInIndex` and `thinLTOInternalizeAndPromoteInIndex`; `InputFile::create`; `LTO::add`, `addModule`, `addRegularLTO`, `addThinLTO`, `run`, `runRegularLTO`, `runThinLTO`; backend classes `InProcessThinBackend`, `FirstRoundThinBackend`, `SecondRoundThinBackend`, `WriteIndexesThinBackend`, `OutOfProcessThinBackend`.
- Dependencies/integration: deeply tied to `ModuleSummaryIndex`, `FunctionImporter`, whole-program devirt, MemProf context disambiguation, cache/file-stream APIs, thread pools, JSON, remarks, and `backend()` from `LTOBackend.cpp`. It is the control plane above the actual optimization/codegen layer.
- Risks/study notes: cache correctness depends on many hashed config fields, but the file itself notes incomplete hashing (`FIXME`). The code contains several conservative fallbacks for correctness, e.g. forcing symbols external on IR-name mismatches and preserving order for linked-objects emission. Two-round ThinLTO adds extra IR/CG cache coordination and temporary-file lifecycle complexity.

## `sources/llvm-project/llvm/lib/LTO/LTOBackend.cpp`
- Purpose: implements the backend phase for both regular LTO and ThinLTO: pass-pipeline setup, optimization, code generation, module splitting, and ThinLTO import execution.
- Key symbols: `Config::addSaveTemps`, `RegisterPassPlugins`, `createTargetMachine`, `runNewPMPasses`, `opt`, `codegen`, `splitCodeGen`, `backend`, `thinBackend`, `findThinLTOModule`, `initImportList`; command-line controls include `lto-embed-bitcode`, `thinlto-assume-merged`, and `filter-save-modules`.
- Dependencies/integration: uses new pass manager infrastructure (`PassBuilder`, analysis managers, instrumentations), legacy codegen pass manager, `FunctionImporter`, summary index utilities, target lookup, and remark setup. `LTO.cpp` calls into this file for actual work execution.
- Risks/study notes: `reportOpenError` and several fatal paths intentionally abort for debugging-style features such as `-save-temps`. `ThinLTOAssumeMerged` bypasses rename/internalize/import setup and is only correct for already-prepared inputs. The backend disables library calls whose only possible definition would have been inside the current LTO unit.

## `sources/llvm-project/llvm/lib/LTO/LTOCodeGenerator.cpp`
- Purpose: implements the legacy libLTO code-generation API on top of newer backend utilities.
- Key symbols: `LTOCodeGenerator` methods `addModule`, `setModule`, `determineTarget`, `optimize`, `compileOptimizedToFile`, `compileOptimized`, `applyScopeRestrictions`, `restoreLinkageForExternals`, `verifyMergedModuleOnce`; diagnostic plumbing via `setDiagnosticHandler`, `DiagnosticHandler`, `emitError`, `emitWarning`.
- Dependencies/integration: reuses `lto::backend`, `lto::opt`, optimization-remark/stat setup, `Linker`, `internalizeModule`, `updateCompilerUsed`, whole-program devirt visibility helpers, and target machinery. It is the compatibility layer for old linker integrations.
- Risks/study notes: error handling is mixed: some paths report through callbacks, others call `report_fatal_error`, and `compileOptimized` asserts backend success instead of surfacing an `Error`. AIX has a special external-assembler path with temp-file/process management. Scope restriction logic preserves requested linker symbols by forcing them into `llvm.compiler.used`.

## `sources/llvm-project/llvm/lib/LTO/LTOModule.cpp`
- Purpose: implements the legacy `LTOModule` abstraction for loading bitcode, extracting symbol/linker metadata, and exposing target/platform properties.
- Key symbols: factory/load paths `createFromFile`, `createFromOpenFile`, `createFromBuffer`, `createInLocalContext`, `makeLTOModule`; parsing helpers `parseBitcodeFileImpl`, `parseSymbols`, `parseMetadata`; symbol helpers for ObjC legacy sections and asm globals; query helpers like `isThinLTO`, `createInputFile`, `getDependentLibraryCount`, `hasCtorDtor`.
- Dependencies/integration: uses `IRObjectFile`, `ModuleSymbolTable`, `BitcodeLTOInfo`, `TargetRegistry`, `MachO` CPU helpers, and COFF linker-flag emission. It feeds the legacy LTO code generator and exposes symbol tables to old clients.
- Risks/study notes: symbol extraction includes legacy Mach-O ObjC heuristics keyed off magic section names such as `__OBJC,__class,`; that logic is intentionally format-specific. Local-context creation uses lazy loading to support symbol extraction without full linking. Metadata parsing only emits extra linker flags for COFF targets.
