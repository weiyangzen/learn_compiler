## `sources/llvm-project/clang/lib/Index/IndexSymbol.cpp`
- Purpose: maps Clang AST declarations and macros to `index::SymbolInfo`, symbol roles, printable names, and string forms used by the indexing subsystem.
- Important symbols/configuration: `isFunctionLocalSymbol`, `getSymbolInfo`, `getSymbolInfoForMacro`, `applyForEachSymbolRoleInterruptible`, `printSymbolRoles`, `printSymbolName`, and the `get*String` helpers for `SymbolKind`, `SymbolSubKind`, and `SymbolLanguage`. Special cases include Objective-C unit tests (`XCTestCase` / `test*`), Interface Builder attributes, GameKit inspectable annotations, template specialization flags, and Swift via `ExternalSourceSymbolAttr`.
- Dependencies: heavy use of Clang AST node classes (`Decl`, `TagDecl`, `FunctionDecl`, ObjC/C++ decl kinds, template decls), `MacroInfo`, and the public indexing enums from `clang/Index/IndexSymbol.h`.
- Integration role: this is the central classification layer that turns raw AST/macros into stable indexing metadata consumed by higher-level index traversal and downstream index clients.
- Risks/study notes: classification is a large hand-maintained switch over `Decl::Kind`, so new AST kinds or changed semantics can silently fall back to `Unknown` or hit `llvm_unreachable`. Some heuristics are intentionally policy-laden rather than semantic truth, such as XCTest detection by superclass/name pattern and forcing generic symbols to `CXX`.

## `sources/llvm-project/clang/lib/Index/IndexTypeSourceInfo.cpp`
- Purpose: walks `TypeLoc` / `TypeSourceInfo` syntax and emits symbol references and relations for types appearing in declarations, base lists, qualifiers, template arguments, Objective-C protocols, and dependent names.
- Important symbols/configuration: `TypeIndexer` is a `RecursiveASTVisitor` with custom visitors for `TypedefTypeLoc`, `TagTypeLoc`, `TemplateSpecializationTypeLoc`, `DeducedTemplateSpecializationTypeLoc`, `DependentNameTypeLoc`, `ObjC*TypeLoc`, and nested-name specifiers. `Relations` is mutated to attach `RelationBaseOf` or `RelationIBTypeOf`, and cleared for template arguments so parent relations do not leak into argument references.
- Dependencies: `IndexingContext`, `RecursiveASTVisitor`, `HeuristicResolver`, Clang `TypeLoc` hierarchy, and LLVM `scope_exit`.
- Integration role: this is the type-side companion to declaration indexing; `IndexingContext` calls it when indexing bases, fields, parameters, and other type-bearing syntax.
- Risks/study notes: dependent-name resolution is heuristic and only emits when exactly one symbol resolves, so templates may under-index by design. `TraverseStmt` delegates bodies to `IndexCtx.indexBody`, and default-argument visitation is specially suppressed to avoid double visits, which is noted as incomplete for some free-function definitions.

## `sources/llvm-project/clang/lib/Index/IndexingAction.cpp`
- Purpose: wires Clang frontend parsing/preprocessing into the indexing pipeline by creating AST consumers, PP callbacks, and convenience entry points for AST units, top-level decl lists, macros, and serialized modules.
- Important symbols/configuration: `IndexPPCallbacks` reports macro define/undef/reference events; `IndexASTConsumer` owns `IndexingContext`, respects `IndexingOptions::DeferIndexingToEndOfTranslationUnit`, and allows skipping function bodies via a callback. Public factories include `createIndexingASTConsumer`, `createIndexingAction`, `indexASTUnit`, `indexTopLevelDecls`, `indexMacrosCallback`, and `indexModuleFile`.
- Dependencies: Clang frontend (`ASTFrontendAction`, `ASTConsumer`, `CompilerInstance`, `Preprocessor`, `ASTUnit`, `ASTReader`), `IndexDataConsumer`, and `IndexingContext`.
- Integration role: this file is the operational bridge from compiler execution to index events, both in normal frontend runs and standalone indexing APIs.
- Risks/study notes: macro indexing is duplicated across live preprocessor callbacks and explicit `PP.macros()` scans depending on entry point. Deferred indexing changes ordering and lifetime assumptions, and module macro indexing only reports definitions from the owning module file.

## `sources/llvm-project/clang/lib/Index/IndexingContext.cpp`
- Purpose: implements the core indexing policy engine: filtering declarations/macros, canonicalizing occurrences, attaching roles/relations, and forwarding events to `IndexDataConsumer`.
- Important symbols/configuration: `setASTContext` initializes `HeuristicResolver`; `handleDecl`, `handleReference`, `importedModule`, `handleDeclOccurrence`, and macro handlers are the main event paths. Key policies include skipping generated declarations, system-symbol filtering, template implicit-instantiation collapsing, parent adjustment for anonymous/linkage/block contexts, nameless-decl suppression, and canonical relation merging.
- Dependencies: `ASTContext`, `SourceManager`, numerous AST decl classes, `IndexDataConsumer`, `HeuristicResolver`, and `IndexSymbol` helpers like `isFunctionLocalSymbol`.
- Integration role: every AST/type traversal path funnels into this class before anything reaches consumers, so it is the semantic normalization layer for Clang indexing.
- Risks/study notes: behavior is sensitive to source-location classification (`SrcMgr::C_User` vs system), so remapped/generated files can materially change output. Template-instantiation adjustment is complex and partly name-lookup based for fields/enums/typedefs, which is correct enough for indexing but fragile if AST ownership or lookup behavior changes.

## `sources/llvm-project/clang/lib/Index/IndexingContext.h`
- Purpose: declares `IndexingContext`, the shared mutable state and public API for Clang’s indexing walks.
- Important symbols/configuration: exposes option queries (`shouldIndexFunctionLocalSymbols`, `shouldIndexImplicitInstantiation`, `shouldIndexTemplateParameters`), event emission (`handleDecl`, `handleReference`, macro handlers, `importedModule`), and traversal helpers (`indexTagDecl`, `indexTypeSourceInfo`, `indexTypeLoc`, `indexNestedNameSpecifierLoc`, `indexDeclContext`, `indexBody`, `indexTopLevelDecl`, `indexDeclGroupRef`).
- Dependencies: public indexing APIs (`IndexSymbol.h`, `IndexingAction.h`), macro/identifier types, forward declarations for AST and semantic classes, and `HeuristicResolver` ownership via `unique_ptr`.
- Integration role: this header defines the contract shared by the indexing implementation files in `clang/lib/Index`.
- Risks/study notes: destructor is intentionally out-of-line to hide `HeuristicResolver` completeness requirements. The interface mixes low-level occurrence emission and high-level traversal entry points, so call ordering matters for correct parent/context propagation.

## `sources/llvm-project/clang/lib/IndexSerialization/CMakeLists.txt`
- Purpose: defines the `clangIndexSerialization` library target.
- Important symbols/configuration: links LLVM `Support`, compiles `SerializablePathCollection.cpp`, and links against `clangBasic`.
- Dependencies: CMake’s `add_clang_library` infrastructure plus LLVM/Clang component targets.
- Integration role: this is the build-system entry for the small path-serialization support library used by index serialization code.
- Risks/study notes: the target is intentionally narrow; any future implementation growth will require explicit source and link dependency updates here.

## `sources/llvm-project/clang/lib/IndexSerialization/SerializablePathCollection.cpp`
- Purpose: provides compact path/string pooling for serializable index path collections.
- Important symbols/configuration: `StringPool::add` appends raw bytes and returns offset/size pairs; `PathPool` stores directory and file path components separately; `SerializablePathCollection` normalizes paths relative to current working directory and sysroot and deduplicates them via `UniqueFiles` / `UniqueDirs`.
- Dependencies: `clang/IndexSerialization/SerializablePathCollection.h`, LLVM path utilities, and `FileEntryRef`.
- Integration role: this is a storage/encoding helper for turning file system paths into stable serialized tables rather than repeated full strings.
- Risks/study notes: sysroot/workdir stripping depends on prefix and separator checks, so path normalization is platform-sensitive. `SysRoot` is treated specially only when its parent is non-empty, and stored offsets assume append-only buffer lifetime.

## `sources/llvm-project/clang/lib/InstallAPI/CMakeLists.txt`
- Purpose: defines the `clangInstallAPI` library target and its link surface.
- Important symbols/configuration: builds `DiagnosticBuilderWrappers.cpp`, `DirectoryScanner.cpp`, `DylibVerifier.cpp`, `FileList.cpp`, `Frontend.cpp`, `HeaderFile.cpp`, `Library.cpp`, and `Visitor.cpp`; links LLVM `Support`, `TextAPI`, `TextAPIBinaryReader`, `Demangle`, `Core`; links Clang `AST`, `Basic`, `Lex`.
- Dependencies: CMake target graph for Clang/LLVM InstallAPI support.
- Integration role: this assembles the implementation units that scan headers/frameworks, build frontend symbol records, and verify them against TextAPI/dylib data.
- Risks/study notes: ABI/tooling relevance is high because the library depends on LLVM TextAPI reader/writer components and binary metadata handling.

## `sources/llvm-project/clang/lib/InstallAPI/DiagnosticBuilderWrappers.cpp`
- Purpose: adds `operator<<` overloads so Clang diagnostics can print LLVM Mach-O/TextAPI types directly.
- Important symbols/configuration: overloads for `Architecture`, `ArchitectureSet`, `PlatformType`, `PlatformVersionSet`, `FileType`, `PackedVersion`, and `clang::installapi::LibAttrs::Entry`. `PlatformVersionSet` is formatted manually with `interleaveComma`; `FileType` maps each enum case to a human-readable string.
- Dependencies: `DiagnosticBuilder`, LLVM TextAPI platform/architecture/file-type APIs, and `DylibVerifier`’s `LibAttrs`.
- Integration role: used by verifier/diagnostic code to produce readable error messages without ad hoc formatting at each call site.
- Risks/study notes: `FileType::Invalid` and `FileType::All` are treated as unreachable, so callers must validate earlier. The formatting logic is presentation-only but affects user-facing diagnostics significantly.

## `sources/llvm-project/clang/lib/InstallAPI/DiagnosticBuilderWrappers.h`
- Purpose: declares the diagnostic streaming overloads implemented in the `.cpp`.
- Important symbols/configuration: forward operator declarations in `llvm::MachO` for platform, architecture, file type, packed version, and `LibAttrs::Entry`.
- Dependencies: Clang diagnostics, `clang/InstallAPI/DylibVerifier.h`, and LLVM TextAPI headers.
- Integration role: shared include for any InstallAPI code that emits diagnostics involving Mach-O/TextAPI types.
- Risks/study notes: the header directly depends on verifier types, so it couples generic diagnostic formatting to InstallAPI-specific attribute storage.

## `sources/llvm-project/clang/lib/InstallAPI/DirectoryScanner.cpp`
- Purpose: scans filesystem layouts for frameworks or unwrapped libraries and collects header files into `Library` structures.
- Important symbols/configuration: top-level `scan`, `scanForFrameworks`, `scanForUnwrappedLibraries`, recursive `scanHeaders`, and helpers for multiple frameworks, subframeworks, and versioned frameworks. It recognizes frameworks by `.framework` suffix, distinguishes public/private headers by directory name, and marks `Kernel.framework` / `IOKit.framework` as `IsUnwrappedDylib`.
- Dependencies: `DirectoryScanner.h`, `FileManager`, LLVM VFS/filesystem/path helpers, and InstallAPI `Library` / `HeaderFile` helpers like `isHeaderFile` and `createIncludeHeaderName`.
- Integration role: this is the filesystem discovery layer feeding header inventories into InstallAPI parsing and symbol extraction.
- Risks/study notes: symlinks are skipped aggressively, VFS symlink detection is called out as limited, and versioned frameworks are currently treated as separate independent frameworks. Directory-name matching uses `contains`, which is permissive and could match unexpected paths.

## `sources/llvm-project/clang/lib/InstallAPI/DylibVerifier.cpp`
- Purpose: compares frontend-discovered API records against symbols and metadata from a dylib/TextAPI file, tracking verification state and emitting diagnostics.
- Important symbols/configuration: `LibAttrs`, `SymbolContext`, `DWARFContext`, `verifyImpl`, `compareVisibility`, `compareAvailability`, `compareSymbolFlags`, `compareObjCInterfaceSymbols`, `verifyRemainingSymbols`, `verifyBinaryAttrs`, and `takeExports`. It handles reexports, zippered availability, weak/thread-local flags, ObjC class/metaclass/EH symbols, demangling, aliases, and optional dSYM source-location recovery.
- Dependencies: InstallAPI frontend record types, diagnostics, LLVM Mach-O/TextAPI reader APIs, demangler, record slices, and source managers.
- Integration role: this is the policy-heavy verification engine that turns parsed headers plus binary metadata into pass/fail/warning outcomes and a filtered export set.
- Risks/study notes: the logic is stateful across targets and verification modes, so ordering matters. Several rules intentionally accept mismatches or downgrade them depending on mode, obsolete/zippered status, or linker symbol special-casing; understanding those policy gates is key before changing behavior.

## `sources/llvm-project/clang/lib/InstallAPI/FileList.cpp`
- Purpose: parses InstallAPI JSON header-list input files into `HeaderFile` entries.
- Important symbols/configuration: private `Implementation` parses required `version`, optional `headers`, per-entry `path`, `type`, and optional `language`. Supported versions are `1..3`; `project` headers require version `>= 2`; language strings map to `clang::Language`.
- Dependencies: LLVM JSON, `llvm::Error`, `TextAPIError`, `FileManager`, and InstallAPI header helpers.
- Integration role: this is the structured-input path for supplying header inventories without directory scanning.
- Risks/study notes: schema validation is strict for required fields but permissive for missing `headers` arrays. Unknown languages become `clang::Language::Unknown` instead of hard erroring, which downstream code must tolerate.

## `sources/llvm-project/clang/lib/InstallAPI/Frontend.cpp`
- Purpose: stores frontend-derived symbol records with source/availability/header metadata and provides helper functions for synthesized include buffers and library lookup.
- Important symbols/configuration: `FrontendRecordsSlice::addGlobal/addObjCInterface/addObjCCategory/addObjCIVar` pair Mach-O records with `FrontendAttrs`. `InstallAPIContext::findAndRecordFile` and `addKnownHeader` map physical files or include names to `HeaderType`. `createInputBuffer` synthesizes a source file of `#include`/`#import` directives per header type and language mode. `findLibrary` searches `.tbd` first, then binaries, across framework/library/search paths.
- Dependencies: `Frontend.h`, `FrontendRecords.h`, preprocessor header-search info, file manager, path utilities, and Mach-O record classes.
- Integration role: this is the glue between parsed AST declarations, their originating headers, and subsequent verification/export assembly.
- Risks/study notes: header classification falls back from file identity to include-name matching, which is useful for relocated headers but can misassociate duplicates. `findLibrary` intentionally mirrors linker-ish search behavior, including special handling for embedded framework dylibs.

## `sources/llvm-project/clang/lib/InstallAPI/HeaderFile.cpp`
- Purpose: supplies reusable header-path utilities, header glob matching, and recursive enumeration.
- Important symbols/configuration: `createIncludeHeaderName` derives install-style include names from `/include/` paths or framework `Headers` layouts; `isHeaderFile` recognizes common header extensions; `enumerateFiles` recursively collects header paths; `HeaderGlob` wraps a regex built from a glob string and tracks whether any file matched.
- Dependencies: `HeaderFile.h`, LLVM regex/VFS/path helpers, and `llvm::MachO::createRegexFromGlob`.
- Integration role: used by scanners and file-list consumers to normalize header identities and apply include-name or glob-based selection.
- Risks/study notes: framework include extraction relies on a regex with positional capture groups and assumes stable match ordering. Nonstandard header extensions are excluded by design.

## `sources/llvm-project/clang/lib/InstallAPI/Library.cpp`
- Purpose: implements small helpers for deriving framework/library names from stored paths and install names.
- Important symbols/configuration: `getFrameworkNameFromInstallName` uses a regex against `*.framework` install names; `Library::getName` walks parent paths to find the framework directory or falls back to the base directory filename.
- Dependencies: `Library.h`, LLVM regex and path helpers.
- Integration role: provides naming normalization for InstallAPI `Library` records discovered by scanners.
- Risks/study notes: both helpers assume framework naming conventions; failed regex matches return empty string rather than erroring.

## `sources/llvm-project/clang/lib/InstallAPI/Visitor.cpp`
- Purpose: traverses Clang ASTs for InstallAPI and emits exported-symbol records for ObjC, C, and C++ declarations, including ABI-relevant synthesized symbols like vtables, RTTI, thunks, ctors, and dtors.
- Important symbols/configuration: `isExported`, `isInlined`, `getMangledName`, `getAccessForDecl`, `recordObjCInstanceVariables`, `VisitObjCInterfaceDecl`, `VisitVarDecl`, `VisitFunctionDecl`, `VisitCXXRecordDecl`, and `emitVTableSymbols`. C++ logic explicitly reasons about template specialization kinds, key functions, vtable linkage, weak-def RTTI suppression, and Itanium mangling helpers.
- Dependencies: Clang AST, parent-map/vtable APIs, LLVM mangler/data layout, InstallAPI verifier/context/frontend-record types.
- Integration role: this is the frontend symbol extractor that converts AST declarations into the Mach-O/TextAPI record model verified by `DylibVerifier`.
- Risks/study notes: export rules are intentionally ABI- and platform-policy aware, not just AST visibility checks. The C++ symbol emission path is subtle: inline handling, explicit instantiation handling, and recursive base-class vtable/RTTI emission can materially change exported symbol sets.

## `sources/llvm-project/clang/lib/Interpreter/CMakeLists.txt`
- Purpose: defines the `clangInterpreter` library target and optional wasm support.
- Important symbols/configuration: links many LLVM execution/JIT/target components, conditionally adds `Wasm.cpp` plus `lldWasm`/`lldCommon` when building with Emscripten and lld, marks the target as `PARTIAL_SOURCES_INTENDED`, depends on `intrinsics_gen` and `ClangDriverOptions`, and adds `--export-all-symbols` for shared MinGW/Cygwin builds.
- Dependencies: broad Clang frontend/codegen/driver stack plus ORC JIT and target support.
- Integration role: this is the build entry for the incremental parser/executor/repl subsystem.
- Risks/study notes: the target intentionally spans frontend, codegen, JIT, and optional offload pieces, so link dependencies are part of functionality. `InterpreterValuePrinter.cpp` is listed twice in the provided file, which may be harmless in Clang’s build system but is worth noticing.

## `sources/llvm-project/clang/lib/Interpreter/CodeCompletion.cpp`
- Purpose: implements clang-repl code completion by running a syntax-only parse with access to prior interpreter state.
- Important symbols/configuration: `ReplCompletionConsumer`, `CompletionContextHandler`, `DotMemberAccessHandler`, `IncrementalSyntaxOnlyAction`, and `ExternalSource`. Completion filters by prefix, preferred type, and context kind; dot-member completion imports parent TU declarations/definitions so prior REPL variables and record methods are visible.
- Dependencies: AST importing, `ASTUnit`, `CompilerInstance`, `SyntaxOnlyAction`, preprocessor code-completion filter, `Sema`, and interpreter interfaces.
- Integration role: this augments the interpreter with interactive completion by creating a temporary parse over remapped input while projecting the live REPL AST as external visible storage.
- Risks/study notes: external decl importing is intentionally lossy on failure and drops unusable decls silently. Completion quality depends on `ExternalSource::completeVisibleDeclsMap` importing redecl chains and record definitions correctly; stale or failed imports mainly reduce suggestions rather than erroring.

## `sources/llvm-project/clang/lib/Interpreter/DeviceOffload.cpp`
- Purpose: supports CUDA device-side incremental compilation by turning the latest PTU into PTX and then packaging it into an in-memory fatbinary.
- Important symbols/configuration: `IncrementalCUDADeviceParser` validates `sm_XX` architecture from device target options, `GeneratePTX` creates a target machine and emits assembly via legacy pass manager, and `GenerateFatbinary` serializes hard-coded outer/inner fatbin headers plus PTX into an in-memory VFS file and updates `CodeGenOpts.CudaGpuBinaryFileName`.
- Dependencies: device/host `CompilerInstance`, `IncrementalParser`, LLVM target registry/target machine/IR pass manager, in-memory VFS, and `PartialTranslationUnit`.
- Integration role: this is the CUDA offload path used by the interpreter to compile device code before host compilation consumes the generated fatbinary.
- Risks/study notes: fatbinary layout is hand-coded with packed C++ structs and hardwired flags (`HostLinux`, 64-bit addressing), so portability is limited and binary-format drift would be dangerous. PTX output assumes the backend can emit assembly directly for the target triple.

## `sources/llvm-project/clang/lib/Interpreter/DeviceOffload.h`
- Purpose: declares the CUDA device incremental parser/offload helper class.
- Important symbols/configuration: `IncrementalCUDADeviceParser` extends `IncrementalParser` with `GeneratePTX`, `GenerateFatbinary`, `SMVersion`, `PTXCode`, `FatbinContent`, in-memory `VFS`, host `CodeGenOptions`, and device `TargetOptions`.
- Dependencies: incremental parser infrastructure plus LLVM VFS/filesystem support.
- Integration role: shared declaration for the device-offload implementation and the interpreter’s CUDA creation path.
- Risks/study notes: `CodeGenOpts` is held by reference intentionally, so lifetime must follow the host compiler instance.

## `sources/llvm-project/clang/lib/Interpreter/IncrementalAction.cpp`
- Purpose: wraps normal frontend actions so Clang objects survive across multiple incremental inputs and exposes module extraction for JIT execution.
- Important symbols/configuration: constructor selects or substitutes frontend actions depending on `ProgramAction`; `CreateASTConsumer` optionally multiplexes an extra consumer and otherwise wraps with `InProcessPrintingASTConsumer`; `ExecuteAction` resets `Sema::CurContext`; `FinalizeAction`/`EndSourceFile` defer real teardown; `GenModule` releases the current CodeGen module and immediately starts a fresh one.
- Dependencies: frontend actions, codegen action/module builder, compiler instance, interpreter, multiplex consumer, and LLVM modules/errors.
- Integration role: this is the lifecycle adapter that makes standard Clang frontend/codegen machinery usable in an incremental REPL/JIT setting.
- Risks/study notes: the cached empty module invariant is critical and enforced with assertions because many CodeGen internals retain references to the first module. The top-level statement printing hook mutates AST statements into value-printing expressions when semicolons are omitted.

## `sources/llvm-project/clang/lib/Interpreter/IncrementalAction.h`
- Purpose: declares `IncrementalAction` and the AST consumer used for in-process value printing.
- Important symbols/configuration: exposes `FinalizeAction`, `CacheCodeGenModule`, `getCachedCodeGenModule`, `getCodeGen`, and `GenModule`; overrides `getTranslationUnitKind`, `CreateASTConsumer`, `ExecuteAction`, and `EndSourceFile`.
- Dependencies: Clang frontend wrapper action and multiplex consumer, plus forward declarations for `Interpreter`, `CodeGenerator`, and `llvm::Module`.
- Integration role: this header defines the public incremental-action API used by parser and interpreter code.
- Risks/study notes: semantics are intentionally nonstandard for a `FrontendAction`; callers must explicitly finalize rather than rely on normal source-file teardown.

## `sources/llvm-project/clang/lib/Interpreter/IncrementalExecutor.cpp`
- Purpose: builds and configures the incremental execution engine, including in-process ORC JIT and out-of-process execution transport/setup.
- Important symbols/configuration: `createJITTargetMachineBuilder`, `createDefaultJITBuilder`, `createSharedMemoryManager`, `launchExecutor`, `connectTCPSocket`, `createLLJITBuilder`, `outOfProcessJITBuilder`, `IncrementalExecutorBuilder::create`, and `UpdateOrcRuntimePath`. It supports local fork/exec EPC, TCP EPC on Unix+threads, shared-memory JITLink mapping, debugger support, and Orc runtime path discovery.
- Dependencies: ORC/LLJIT/EPC/JITLink runtime APIs, Clang driver/toolchain, target info, Unix sockets/process APIs, and optional Emscripten `WasmIncrementalExecutor`.
- Integration role: this is the backend execution-factory layer used by `Interpreter` to instantiate the right executor for the target and execution mode.
- Risks/study notes: platform behavior is highly conditional; Windows and no-thread builds lose out-of-process support. Orc runtime discovery contains fallback path heuristics and can fail in relocated or unusual toolchain layouts.

## `sources/llvm-project/clang/lib/Interpreter/IncrementalParser.cpp`
- Purpose: performs incremental parsing by feeding each user input as a virtual source file into a persistent parser/sema state and registering resulting PTUs.
- Important symbols/configuration: constructor creates a `Parser` over the existing preprocessor/sema; `Parse` remaps input into a virtual file, enters it via `Preprocessor::EnterSourceFile`, and then delegates to `ParseOrWrapTopLevelDecl`; `ParseOrWrapTopLevelDecl` creates a fresh TU partition, handles REPL EOF sentinels, drives top-level parsing, performs eager instantiations, and calls `HandleTranslationUnit`; `CleanUpPTU` removes declarations from lookup maps and the identifier resolver on failure/undo; `RegisterPTU` binds the TU to a new LLVM module from `IncrementalAction`.
- Dependencies: parser/sema/preprocessor/source manager internals, `PartialTranslationUnit`, `IncrementalAction`, LLVM crash recovery and modules.
- Integration role: this is the incremental frontend core that lets the interpreter extend a live AST and module sequence one input chunk at a time.
- Risks/study notes: cleanup is partial and explicitly notes that TU deallocation is not performed. The code relies on internal lookup-map surgery to undo state, which is powerful but sensitive to AST storage/layout changes.

## `sources/llvm-project/clang/lib/Interpreter/IncrementalParser.h`
- Purpose: declares the incremental parser abstraction used by the interpreter and CUDA device parser.
- Important symbols/configuration: stores persistent `Sema`, `Parser`, `ASTConsumer`, input counter, owning `IncrementalAction`, and PTU list; exposes `Parse`, `CleanUpPTU`, and `RegisterPTU`.
- Dependencies: LLVM `StringRef`, `Module`, `Error`, plus forward declarations for parser/frontend types and `PartialTranslationUnit`.
- Integration role: common API surface for parsing code fragments into PTUs in both host and device interpreter paths.
- Risks/study notes: `ParseOrWrapTopLevelDecl` is private and centralizes parser state transitions, so subclasses extend behavior around `Parse` rather than the parse loop itself.

## `sources/llvm-project/clang/lib/Interpreter/Interpreter.cpp`
- Purpose: owns the end-to-end incremental compilation and execution pipeline: compiler setup, action/parser creation, optional CUDA dual-parser setup, runtime prelude injection, PTU execution, symbol lookup, undo, and dynamic library loading.
- Important symbols/configuration: helper `GetCC1Arguments`, `CreateCI`, `IncrementalCompilerBuilder::{create,CreateCpp,createCuda,CreateCudaDevice,CreateCudaHost}`, `Interpreter::{create,createWithCUDA,Parse,Execute,ParseAndExecute,Undo,getSymbolAddress*}`. The `Runtimes` string injects builtin helper declarations/macros used for value materialization in REPL mode. Constructor caches initial codegen module state and eagerly executes PTUs introduced by `-include` / implicit PCH.
- Dependencies: nearly the full interpreter stack plus Clang driver/frontend/codegen/serialization, ORC JIT executor, virtual file systems, and CUDA device parser support.
- Integration role: this is the top-level orchestrator and primary API surface for embedding or running clang’s incremental interpreter.
- Risks/study notes: host/device CUDA flow shares PTU storage and depends on generating fatbinaries before host parse. Undo removes JIT modules and AST lookup state but not all allocated AST memory. The runtime prelude is hard-coded source text because resource-dir based headers are not used here.

## `sources/llvm-project/clang/lib/Interpreter/InterpreterUtils.cpp`
- Purpose: provides small AST/Sema utility helpers used across the interpreter implementation.
- Important symbols/configuration: `IntegerLiteralExpr`, `CStyleCastPtrExpr` overloads, `CreateDGPtrFrom`, `LookupNamespace`, `LookupNamed`, and `GetFullTypeName`. These helpers create AST nodes, perform qualified/unqualified lookup with suppressed diagnostics, and print fully qualified type names with explicit anonymous-tag formatting.
- Dependencies: `InterpreterUtils.h`, `QualTypeNames`, AST context, and `Sema` lookup APIs.
- Integration role: this is a convenience layer reducing repetitive AST-manipulation boilerplate in interpreter code.
- Risks/study notes: lookup helpers intentionally return `nullptr` on ambiguity or missing definitions, so callers must handle absence rather than expect diagnostics.

## `sources/llvm-project/clang/lib/Interpreter/InterpreterUtils.h`
- Purpose: declares the interpreter utility helpers implemented in `InterpreterUtils.cpp`.
- Important symbols/configuration: function declarations for literal/cast AST construction, decl-group creation, namespace/name lookup, and full type-name printing.
- Dependencies: broad frontend/codegen/driver headers plus `Sema::Lookup`, LLVM modules, and host-target helpers.
- Integration role: shared utility include for interpreter implementation files.
- Risks/study notes: the header pulls in a fairly large dependency surface for simple helpers, so compile-time coupling is higher than the implementation complexity would suggest.
