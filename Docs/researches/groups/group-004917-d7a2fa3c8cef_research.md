## `sources/llvm-project/clang/lib/Frontend/DiagnosticRenderer.cpp`
- Purpose: shared diagnostic rendering engine for source-backed diagnostics, handling message emission, include/import/module-build stacks, caret/range rendering, fix-it display, and macro backtraces.
- Important symbols: `mergeFixits` normalizes `FixItHint`s through `edit::Commit`/`EditedSource`; `emitDiagnostic` is the main orchestration entry; `mapDiagnosticRanges` plus `retrieveMacroLocation` remap ranges from macro-expanded locations back to spelling locations near the caret.
- Dependencies: `SourceManager`, `PresumedLoc`, `Lexer`, Clang edit/rewrite APIs, and `DiagnosticOptions` such as `ShowPresumedLoc`, `ShowNoteIncludeStack`, and `MacroBacktraceLimit`.
- Integration role: concrete renderers inherit these hooks (`emitDiagnosticMessage`, `emitCodeContext`, `emitIncludeLocation`, `emitImportLocation`, `emitBuildingModuleLocation`) while this file centralizes the tricky source-location logic.
- Risks and study notes: macro range recovery is deliberately lossy when begin/end land in mismatched `FileID`s or invalid expansions; include-stack suppression via `LastIncludeLoc` avoids duplicates; macro backtrace truncation emits a synthetic note when `MacroBacktraceLimit` is exceeded.

## `sources/llvm-project/clang/lib/Frontend/FrontendAction.cpp`
- Purpose: main frontend action lifecycle for one input, from setup (`BeginSourceFile`) through execution and teardown, including AST/PCH/module replay paths, module-map builds, header-unit setup, and cleanup.
- Important symbols: `CreateWrappedASTConsumer` multiplexes the main consumer with plugin consumers and the minimization-hints consumer; `ReadOriginalFileName`, `collectModuleHeaderIncludes`, `loadModuleMapForModuleBuild`, `prepareToBuildModule`, and `getInputBufferForModule` implement preprocessed-input and module-map-specific setup.
- Dependencies: `CompilerInstance`, `ASTUnit`, `Preprocessor`, `ASTReader`, `HeaderSearch`, `ModuleMap`, `MultiplexConsumer`, layout override support, HLSL external sema support, and SARIF diagnostics wiring.
- Integration role: this is the control-plane for nearly every `FrontendAction`; it decides when to create or reuse VFS/file/source managers, AST context, AST readers, PCH/module external sources, builtins, code completion, module files, and plugin AST consumers.
- Risks and study notes: `BeginSourceFile` is heavily stateful with many early returns and distinct ownership paths, especially for AST replay and `DisableFree`; module-map compilation can replace the main file with a synthesized include buffer; after-main plugins force `ClearASTBeforeBackend = false`, which matters for codegen memory behavior.

## `sources/llvm-project/clang/lib/Frontend/FrontendActions.cpp`
- Purpose: concrete frontend action implementations for AST dumping/printing, PCH/PCM generation, module-interface builds, preprocessing/token dumping, PCH verification, module-info dumping, dependency-directive minimization, templight tracing, and HLSL-specific wrapping.
- Important symbols: `GeneratePCHAction`/`GenerateModuleAction` build `MultiplexConsumer`s around `PCHGenerator` and container writers; `TemplightDumpAction` installs `DefaultTemplateInstCallback`; `DumpModuleInfoAction` uses `DumpModuleInfoListener` to re-read AST control-block metadata.
- Dependencies: `ASTConsumer` factories, `ASTReader`/`ASTWriter`, module cache naming, YAML traits for `TemplightEntry`, dependency-directives scanner, HLSL root-signature parser, and standard Clang preprocessor/AST plumbing.
- Integration role: these are the user-visible action variants selected by frontend options; they mostly rely on `FrontendAction.cpp` for lifecycle and only specialize consumer creation or `ExecuteAction`.
- Risks and study notes: many outputs are ad hoc textual/JSON/YAML diagnostics rather than stable schemas; `DumpModuleInfoAction` assumes AST/module inputs and also inspects C++20 module structure via loaded submodules; HLSL wrapping depends on Sema existing early enough to register root-signature callbacks.

## `sources/llvm-project/clang/lib/Frontend/FrontendOptions.cpp`
- Purpose: maps filename extensions to `InputKind`.
- Important symbols: `FrontendOptions::getInputKindForExtension` uses `llvm::StringSwitch` to classify source, preprocessed source, AST/PCM, LLVM IR, HLSL, CIR, CUDA/HIP/OpenCL, and Objective-C/C++ variants.
- Dependencies: `InputKind`, `Language`, and `LangStandard` enums/types.
- Integration role: this is a small but central policy point for driver/frontend input classification before the larger action pipeline runs.
- Risks and study notes: unknown extensions fall back to `Language::Unknown`; `.cppm` is treated as C++ source rather than a special module format here, so module semantics are decided later by options, not extension alone.

## `sources/llvm-project/clang/lib/Frontend/HeaderIncludeGen.cpp`
- Purpose: emits header/include usage reports from preprocessor callbacks, either as textual include traces or JSON dependency summaries.
- Important symbols: `AttachHeaderIncludeGen` selects callback type from `DependencyOutputOptions`; `HeaderIncludesCallback` prints depth-aware textual includes; `HeaderIncludesJSONCallback` records system headers reachable from non-system files; `HeaderIncludesDirectPerFileCallback` records direct includes/imports per non-system source file.
- Dependencies: `PPCallbacks`, `SourceManager`, `HeaderSearch`, `DependencyOutputOptions`, and `llvm::json::OStream`.
- Integration role: this plugs into the preprocessor to support `-H`/`/showIncludes`-style output and machine-readable dependency reports without changing compilation semantics.
- Risks and study notes: the JSON modes have different filtering semantics, especially `HIFIL_Only_Direct_System` vs `HIFIL_Direct_Per_File`; direct-per-file output preserves duplicates/order from callback arrival; textual output treats predefines specially and uses append mode when writing to a file.

## `sources/llvm-project/clang/lib/Frontend/InitPreprocessor.cpp`
- Purpose: builds the predefines buffer for a compilation, including compiler/target/language macros, command-line `-D`/`-U`, implicit includes, PCH includes, and preprocessed-input tweaks.
- Important symbols: `InitializePreprocessor` is the entry point; helpers such as `DefineBuiltinMacro`, `AddImplicitIncludePCH`, `InitializeStandardPredefinedMacros`, `InitializeCPlusPlusFeatureTestMacros`, `InitializeOpenCLFeatureTestMacros`, and `InitializePredefinedMacros` generate most macro contracts.
- Dependencies: `TargetInfo`, `LangOptions`, `FrontendOptions`, `PreprocessorOptions`, `CodeGenOptions`, `MacroBuilder`, and `ASTReader` for recovering the original source behind an implicit PCH.
- Integration role: this file is where Clang’s target ABI, language mode, sanitizer/profile/exception settings, Objective-C/CUDA/HIP/OpenCL/HLSL/OpenMP/SYCL state, and many libc compatibility expectations are surfaced to user code as predefined macros.
- Risks and study notes: this is a large compatibility surface where small mistakes alter observable frontend ABI; aux-target/device setups can emit multiple predefined sets; line markers for `<built-in>` and `<command line>` are intentional for diagnostics; `-x *-cpp-output` suppresses GNU line-directive diagnostics and marks preprocessed-module handling specially.

## `sources/llvm-project/clang/lib/Frontend/InterfaceStubFunctionsConsumer.cpp`
- Purpose: walks the AST and emits interface-stub YAML (`ifs-v1`) for externally visible functions and objects.
- Important symbols: `InterfaceStubFunctionsConsumer`, `MangledSymbol`, `WriteNamedDecl`, and `HandleNamedDecl`; symbol names come from `ASTNameGenerator`, and emitted symbol type/binding uses ELF constants.
- Dependencies: AST traversal, mangling support, `CompilerInstance`, `Sema` late-template parsing, and `llvm/BinaryFormat/ELF.h`.
- Integration role: used by `GenerateInterfaceStubsAction` to convert semantic declarations into a compact export surface description containing target triple, symbol names, weak/global binding, and object sizes.
- Risks and study notes: filtering is strict and visibility-driven, ignoring many decl kinds and internal/static/inlined cases; delayed template parsing is diagnosed as unsupported for this mode; record matching is by AST decl kind and some unexpected decls fall into a generic frontend error path.

## `sources/llvm-project/clang/lib/Frontend/LayoutOverrideSource.cpp`
- Purpose: parses textual `-fdump-record-layouts` output and serves it back as an external layout source for record-layout overrides.
- Important symbols: constructor-side parser accumulates `Layout` entries keyed by record name; `layoutRecordType` fills size, alignment, field offsets, base offsets, and virtual base offsets for a matching `RecordDecl`; `parseName` and `parseUnsigned` are the parser primitives.
- Dependencies: AST record/field/C++ base declarations, `CharUnits`, `StringRef`, and plain `std::ifstream`.
- Integration role: when attached as an external AST source, this can force record layout decisions from a previous dump instead of recomputing them normally.
- Risks and study notes: parsing is intentionally simple and fragile, keyed only by unqualified identifier names, so namespaces and same-name types can collide; malformed or partial dumps silently degrade; field-count mismatch returns `false` after some offset work, so callers must treat failure as authoritative.

## `sources/llvm-project/clang/lib/Frontend/LogDiagnosticPrinter.cpp`
- Purpose: accumulates diagnostics during source-file processing and writes them as plist-style XML fragments at `EndSourceFile`.
- Important symbols: `DiagEntry`, `EmitDiagEntry`, `HandleDiagnostic`, and `getLevelName`.
- Dependencies: `DiagnosticConsumer`, `Diagnostic`, `SourceManager`, `PresumedLoc`, and plist helpers `EmitString` / `EmitInteger`.
- Integration role: this is a diagnostic sink alternative to text printers, intended for structured log capture of file, line, column, message, diagnostic ID, and warning option.
- Risks and study notes: emission happens only at end-of-source-file, so diagnostics produced later in compilation are explicitly missed; the output is a `<dict>` fragment rather than a standalone plist document; `DiagnosticOptions` is accepted but unused in the constructor.

## `sources/llvm-project/clang/lib/Frontend/ModuleDependencyCollector.cpp`
- Purpose: collects module-related file dependencies and mirrors them into a destination tree plus `vfs.yaml` overlay for reproducers or sandboxed rebuilds.
- Important symbols: `ModuleDependencyListener` reads AST input-file lists, `ModuleDependencyPPCallbacks` records preprocessor includes, `ModuleDependencyMMCallbacks` records module-map headers, `copyToRoot` copies files and adds VFS mappings, and `writeFileMap` materializes the overlay.
- Dependencies: `ASTReader`, `Preprocessor`, `ModuleMapCallbacks`, VFS/path utilities, `llvm::FileCollector::PathCanonicalizer`, and `llvm::Support::IOSandbox`.
- Integration role: this bridges semantic/module dependency discovery to an on-disk captured file set that later frontend runs can replay through the generated VFS overlay.
- Risks and study notes: file copying deliberately disables sandboxing for the copy step; case-sensitivity detection is heuristic and defaults toward sensitive behavior on failure; only absolute module-map-added headers are collected from that callback path, and any copy failure sets `HasErrors` for later handling.
