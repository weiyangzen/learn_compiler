## `sources/llvm-project/clang/lib/Interpreter/InterpreterValuePrinter.cpp`
- Purpose: implements clang-repl value capture and pretty-printing. `Interpreter::ValueDataToString`, `ValueTypeToString`, and `convertExprToValue` are the main entry points; helpers format qualified types, enums, function values, arrays, pointers, and builtin scalars.
- Important symbols/configuration: `QualTypeToString` temporarily overrides `ASTContext` printing policy; `InterfaceKindVisitor` classifies expression storage strategy into `NoAlloc`, `WithAlloc`, `CopyArray`, `NewTag`; the exported C shims `__clang_Interpreter_SetValueNoAlloc` / `WithAlloc` bridge generated code back into `Value`.
- Dependencies/integration: tightly coupled to `clang::Value`, `Sema`, AST types, and interpreter codegen/runtime symbol lookup. `convertExprToValue` synthesizes AST calls to special runtime hooks so user-entered REPL expressions can populate `Interpreter::LastValue`.
- Risks/study notes: heavy use of `assert` means malformed/unexpected AST shapes fail hard; varargs decoding in `__clang_Interpreter_SetValueNoAlloc` depends on exact C default promotions; `FunctionToString` assumes a `TopLevelStmtDecl` path exists; string printing trusts valid null-terminated memory and array layout.

## `sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.cpp`
- Purpose: ORC-based incremental executor implementation for Clang interpreter modules. It owns an `llvm::orc::LLJIT`, adds/removes IR modules, runs ctors/dtors, resolves symbols, and loads extra DSOs.
- Important symbols/configuration: `ResourceTrackers` map each `PartialTranslationUnit` to an ORC resource tracker; `getSymbolAddress` searches `MainJITDylib`, platform JIT dylib, then process symbols; `linkComponents()` forces debugger-support runtime symbols to link in.
- Dependencies/integration: consumes `PartialTranslationUnit::TheModule`, `LLJITBuilder`, and ORC execution/session APIs. `cleanUp()` delegates to `deinitialize`, so module teardown is expected to run through ORC global destructor support.
- Risks/study notes: `removeModule` uses `ResourceTrackers[&PTU]`, which default-inserts a null tracker on misses; dynamic libraries are added to the process-symbols JITDylib globally rather than isolated per library.

## `sources/llvm-project/clang/lib/Interpreter/OrcIncrementalExecutor.h`
- Purpose: declares the ORC-backed `IncrementalExecutor` subclass used by the interpreter.
- Important symbols/configuration: owns `std::unique_ptr<llvm::orc::LLJIT> Jit`, a referenced `ThreadSafeContext`, and per-PTU `ResourceTrackerSP`s; overrides `addModule`, `removeModule`, `runCtors`, `cleanUp`, `getSymbolAddress`, and `LoadDynamicLibrary`.
- Dependencies/integration: bridges Clang’s abstract incremental-execution interface to LLVM ORC APIs (`Core.h`, `ExecutionUtils.h`, `ExecutorAddress.h`, `SimpleRemoteEPC.h`).
- Risks/study notes: the protected constructor suggests alternate construction paths inside the subsystem; lifetime of `TSCtx` is external and must outlive the executor.

## `sources/llvm-project/clang/lib/Interpreter/Value.cpp`
- Purpose: implements `clang::Value`, the interpreter-side boxed value object for scalars, pointers, records, arrays, and temporaries.
- Important symbols/configuration: internal `ValueStorage` allocates payload plus metadata/refcount/destructor pointer and uses an 8-byte canary to detect untouched storage; `ConvertQualTypeToKind` maps AST types to `Value::Kind`; manual allocation is enabled for records, constant arrays, and member pointers that may need destructor handling.
- Dependencies/integration: depends on `Interpreter::CompileDtorCall` to lazily obtain destructor entry points for C++ records; printing delegates back to interpreter methods `ValueTypeToString` and `ValueDataToString`.
- Risks/study notes: visible move-constructor logic calls `Release()` on moved storage, which looks inconsistent with normal move ownership transfer and is worth close review; array destructor support multiplies nested constant-array extents into `ElementsSize`; `IsAlive()` treats “payload differs from canary” as constructed/live.

## `sources/llvm-project/clang/lib/Interpreter/Wasm.cpp`
- Purpose: implements a WebAssembly-oriented incremental executor that lowers each PTU to an object file, links it with `wasm-ld`, and loads the resulting `.wasm`.
- Important symbols/configuration: `addModule` creates a target machine from the module triple, emits an object via legacy pass manager, links with args `-shared --import-memory --stack-first --allow-undefined`, then `dlopen`s the `.wasm`; `getSymbolAddress` uses `dlsym(RTLD_DEFAULT, ...)`.
- Dependencies/integration: depends on LLVM codegen/target registry, `lld::lldMain`, and POSIX `dlopen`/`dlsym`; constructor creates a unique temp directory for emitted artifacts.
- Risks/study notes: `removeModule` is explicitly unimplemented; `cleanUp()` is a no-op because there is no ORC JIT to deinitialize; `TargetMachine` is heap-allocated and not visibly released here; behavior depends on host support for loading the produced wasm binary as a shared object.

## `sources/llvm-project/clang/lib/Interpreter/Wasm.h`
- Purpose: declares `WasmIncrementalExecutor`, the WebAssembly-specific `IncrementalExecutor`.
- Important symbols/configuration: guarded by `#ifndef __EMSCRIPTEN__ #error`, so this path is only intended for Emscripten builds; stores a `llvm::SmallString<256> TempDir`.
- Dependencies/integration: presents the same executor surface as ORC (`addModule`, `removeModule`, `runCtors`, `cleanUp`, `getSymbolAddress`, `LoadDynamicLibrary`) so higher interpreter code can swap executors behind the common interface.
- Risks/study notes: platform gate is compile-time only; runtime semantics still rely on `dlopen`/`dlsym`, so study portability assumptions alongside the `.cpp`.

## `sources/llvm-project/clang/lib/Lex/CMakeLists.txt`
- Purpose: build manifest for `clangLex`.
- Important symbols/configuration: declares `LLVM_LINK_COMPONENTS` as `Support` and `TargetParser`; builds `clangLex` from lexer, preprocessor, header search, module map, and dependency-scanning sources; links `clangBasic`.
- Dependencies/integration: this library aggregates the core lexing/preprocessing implementation used across the frontend.
- Risks/study notes: no file-local logic, but it is the source-of-truth for which lex/preprocessor units participate in the library and which LLVM components are required.

## `sources/llvm-project/clang/lib/Lex/DependencyDirectivesScanner.cpp`
- Purpose: fast dependency scanner that lexes only directive-relevant tokens (`#define`, includes/imports, module directives, conditional structure around them) rather than running the full preprocessor.
- Important symbols/configuration: `Scanner` wraps a raw `Lexer` configured by `getLangOptsForDepScanning`; directive state is tracked via `CurDirToks` and `DirsWithToks`; exported helpers are `scanSourceForDependencyDirectives`, `printDependencyDirectivesAsSource`, `scanInputForCXX20ModulesUsage`, and `isPreprocessedModuleFile`.
- Dependencies/integration: uses low-level lexer/token APIs, diagnostics, pragma helpers, and a custom token stream in `clang::dependency_directives_scan` so later replay can rebuild only the directive subset needed for include dependency evaluation.
- Risks/study notes: correctness depends on a large amount of manual character skipping for comments, escaped newlines, raw strings, and module syntax; code explicitly notes language-mode mismatches and missing C11/C++11 literal coverage; the scanner preserves enough token spelling for replay, including cleaned identifiers/string literals.

## `sources/llvm-project/clang/lib/Lex/HeaderMap.cpp`
- Purpose: reads and queries Apple-style headermap files, which act like case-insensitive include remapping tables.
- Important symbols/configuration: `HashHMapKey` implements the on-disk lookup hash; `HeaderMap::Create` validates size and header before constructing; `checkHeader`, `getBucket`, `getString`, `lookupFilename`, and `reverseLookupFilename` are the core parsing/query routines.
- Dependencies/integration: depends on `FileManager` for file buffers, `HeaderMapTypes.h` for binary layout, and LLVM byte-swap utilities for mixed-endian support; used by header search as an alternative include source.
- Risks/study notes: binary-format trust is bounded by header and string-table checks only; lookup uses linear probing until an empty bucket; reverse lookup lazily builds a cache from destination path to original key and does not surface ambiguity beyond last stored match.

## `sources/llvm-project/clang/lib/Lex/HeaderSearch.cpp`
- Purpose: central include-resolution engine for Clang. It manages search paths, headermaps, frameworks, module-map discovery/loading, include-once behavior, diagnostics, and include-path suggestion logic.
- Important symbols/configuration: `HeaderSearch` and `DirectoryLookup` dominate; key flows are `LookupFile`, `DoFrameworkLookup`, `LookupSubframeworkHeader`, `ShouldEnterIncludeFile`, module-map parse/load helpers, and module-cache filename generation. Statistics like `NumIncluded` and `NumFrameworkLookups` instrument behavior.
- Dependencies/integration: integrates `FileManager`, `SourceManager`, `Preprocessor`, `ModuleMap`, VFS, headermaps, and diagnostics. It is the bridge from a textual `#include`/`@import` spelling to concrete files plus optional module suggestions and module-map side effects.
- Risks/study notes: behavior is highly stateful and cache-heavy (`LookupFileCache`, framework cache, directory module-map state, per-file `HeaderFileInfo`); path normalization and symlink handling affect module association; lazy module-map loading materially changes lookup paths and diagnostics; framework/private-header and MSVC-compat branches are important for platform-specific behavior.

## `sources/llvm-project/clang/lib/Lex/InitHeaderSearch.cpp`
- Purpose: converts `HeaderSearchOptions` plus language/target defaults into the ordered `DirectoryLookup` set consumed by `HeaderSearch`.
- Important symbols/configuration: `InitHeaderSearch` accumulates `DirectoryLookupInfo` entries, supports sysroot remapping via `AddPath`, performs duplicate elimination in `RemoveDuplicates`, and finalizes ordering in `Realize`; public entry point is `ApplyHeaderSearchOptions`.
- Dependencies/integration: depends on `FileManager`, `HeaderSearch`, `HeaderMap`, target triple logic, and build-time `C_INCLUDE_DIRS`. It is the policy layer deciding user, angled, system, framework, and builtin include search order.
- Risks/study notes: default include logic is explicitly transitional and partly expected to move into the driver; duplicate removal intentionally prefers system directories over equivalent user directories to match GCC semantics; sysroot handling warns on poisoned `/usr/include`-style paths when cross-compiling.

## `sources/llvm-project/clang/lib/Lex/LexHLSLRootSignature.cpp`
- Purpose: lexer for the HLSL root-signature mini-language.
- Important symbols/configuration: `RootSignatureLexer::lexToken`, `consumeToken`, and `peekNextToken` provide tokenization; punctuators and keywords/enums come from `HLSLRootSignatureTokenKinds.def`; numeric tokens are classified as `int_literal` or `float_literal`, and register tokens recognize `[btsu][0-9...]`.
- Dependencies/integration: relies on `StringRef` slicing, `llvm::StringSwitch`, and generated token-kind definitions. It feeds the HLSL root-signature parser layer, not the general C-family lexer.
- Risks/study notes: numeric scanning is intentionally simple and accepts exponent/sign characters through `isNumberChar`; there is no comment/string handling here; single-character non-punctuator identifiers fall into `invalid` because the code requires `Buffer.size() > 1` before the keyword/register path.
