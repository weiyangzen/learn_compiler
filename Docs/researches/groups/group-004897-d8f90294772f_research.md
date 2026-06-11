## `sources/llvm-project/clang/lib/CodeGen/Targets/Sparc.cpp`
- Purpose: implements Clang CodeGen ABI lowering for SPARC v8 and v9, plus target hooks for return-address encoding and DWARF EH register size tables.
- Important symbols: `SparcV8ABIInfo` special-cases `_Complex` and `long double`; `SparcV9ABIInfo::classifyType()` drives register vs indirect passing; `CoerceBuilder` synthesizes coercion structs for small aggregates so LLVM can preserve SPARC register class rules; `SparcV9TargetCodeGenInfo::initDwarfEHRegSizeTable()` hardcodes EH register byte widths.
- Dependencies: `ABIInfoImpl.h`, `TargetInfo.h`, `CodeGenFunction`, LLVM `DataLayout`, `StructLayout`, `Type`; relies on generic helpers like `getNaturalAlignIndirect`, `isAggregateTypeForABI`, `emitVoidPtrVAArg`, `AssignToArrayRange`.
- Integration role: selected by `createSparcV8TargetCodeGenInfo()` / `createSparcV9TargetCodeGenInfo()` and used when Clang lowers SPARC calls, returns, varargs, EH metadata, and builtin return-address semantics.
- Risks: ABI logic is highly layout-sensitive. `CoerceBuilder` only exposes aligned float/pointer members and otherwise falls back silently; wrong `RegOffset` accounting or padding decisions would miscompile interop with other compilers. Return-address offsets differ between aggregate and non-aggregate returns on v8, which is easy to regress.
- Study notes: for v9, follow `classifyType()` in order: size cutoff, enum/bitint promotion, scalar direct passing, C++ non-trivial object indirection, then aggregate coercion. The comments around the “parameter array” and mixed int/float struct example explain the unusual `inreg` behavior.

## `sources/llvm-project/clang/lib/CodeGen/Targets/SystemZ.cpp`
- Purpose: implements SystemZ ABI classification, varargs lowering, vector-ABI visibility tracking, and constrained-FP builtin lowering via the `s390_tdc` intrinsic.
- Important symbols: `SystemZABIInfo` decides promotion, vector eligibility, float-like/single-element struct coercion, and indirect passing; `EmitVAArg()` models the SystemZ `va_list` register-save/overflow-area layout; `SystemZTargetCodeGenInfo::isVectorTypeBased()` recursively detects whether a visible declaration exposes the vector ABI.
- Dependencies: Clang AST queries (`RecordDecl`, `CXXRecordDecl`, `NoUniqueAddressAttr`), `clang/Basic/Builtins.h`, LLVM `IntrinsicsS390.h`, module flags, and `SwiftABIInfo`.
- Integration role: `setTargetAttributes()` adds the `"s390x-visible-vector-ABI"` module flag once any externally visible object/function requires it; `computeInfo()` also marks variadic vector arguments as ABI-visible because forwarded `va_list`s can expose layout.
- Risks: recursive type scanning uses mutable cached state (`SeenTypes`, `HasVisibleVecABIFlag`) inside a logically const target info object; correctness depends on that cache being monotonic and safe for this use. The ABI distinction between vector support, soft-float mode, and “vector-like” single-element structs is subtle and easy to mismatch with GCC.
- Study notes: `GetSingleElementType()` is broader than `isSingleElementStruct()` in some ways and narrower in others; that distinction matters for float/vector coercion. `EmitVAArg()` is the best place to learn actual register save area offsets and padding conventions.

## `sources/llvm-project/clang/lib/CodeGen/Targets/TCE.cpp`
- Purpose: mostly default ABI lowering for TCE, with custom OpenCL kernel attribute handling.
- Important symbols: `TCETargetCodeGenInfo::setTargetAttributes()` recognizes `DeviceKernelAttr` and `ReqdWorkGroupSizeAttr`, adds `NoInline`, and emits `opencl.kernel_wg_size_info` named metadata.
- Dependencies: `DefaultABIInfo`, Clang OpenCL attrs, LLVM metadata APIs.
- Integration role: extends target codegen only at function-attribute emission time; ABI classification remains default.
- Risks: metadata emission assumes constant-evaluable work-group dimensions; unsupported future OpenCL attrs are not handled here. The boolean metadata operand is hardcoded `true` for “required”, with a comment noting `work_group_size_hint` is not yet implemented.
- Study notes: this file is small but important if investigating how frontend attrs become LLVM module metadata.

## `sources/llvm-project/clang/lib/CodeGen/Targets/VE.cpp`
- Purpose: customizes VE ABI for complex types, integer extension, and variadic/prototype-less call behavior.
- Important symbols: `VEABIInfo` returns/passes all complex types directly and sign/zero-extends sub-64-bit integers; `VETargetCodeGenInfo::isNoProtoCallVariadic()` always returns `true`.
- Dependencies: `DefaultABIInfo`, `CGFunctionInfo`, `TargetCodeGenInfo`.
- Integration role: selected by `createVETargetCodeGenInfo()` to affect call lowering and old-style/variadic argument duplication semantics required by the VE ABI.
- Risks: the unconditional `isNoProtoCallVariadic()` override means prototype-less and variadic calls are treated specially for every call site; any mismatch with backend expectations would affect all such calls.
- Study notes: this is intentionally minimal; compare against `DefaultABIInfo` to see what VE chooses not to override.

## `sources/llvm-project/clang/lib/CodeGen/Targets/WebAssembly.cpp`
- Purpose: implements WebAssembly-specific ABI tweaks on top of `DefaultABIInfo`, especially empty/single-element aggregate handling, experimental multivalue expansion, varargs, and wasm import/export attributes.
- Important symbols: `WebAssemblyABIInfo::classifyArgumentType()` / `classifyReturnType()` ignore empty aggregates, scalarize single-element structs, and `getExpand()` aggregates for `ExperimentalMV`; `EmitVAArg()` uses 4-byte slots; `WebAssemblyTargetCodeGenInfo::setTargetAttributes()` maps frontend attrs to `"wasm-import-module"`, `"wasm-import-name"`, `"wasm-export-name"`, and `"no-prototype"`.
- Dependencies: `WebAssemblyABIKind`, Clang wasm attrs, `SwiftABIInfo`, default ABI helper routines.
- Integration role: chosen by `createWebAssemblyTargetCodeGenInfo()` to shape both LLVM IR signatures and wasm-specific function attributes consumed later by the backend/toolchain.
- Risks: multivalue aggregate expansion explicitly skips records with bitfields, so behavior differs sharply by field form. The `"no-prototype"` attribute is attached only for declarations without a body and without a prototype, which is a narrow frontend/backend contract.
- Study notes: the file is a good example of Clang layering a mostly-default ABI with a few IR-signature rewrites rather than reimplementing full calling-convention logic.

## `sources/llvm-project/clang/lib/CodeGen/Targets/X86.cpp`
- Purpose: large target ABI implementation for x86-32, SysV x86-64, Win64, vectorcall/regcall variants, inline-asm type adjustment, EH register tables, AVX ABI diagnostics, and target attributes.
- Important symbols: `X86_32ABIInfo` manages register budgets (`CCState`), struct-return policy, stack alignment, inalloca rewriting, vectorcall first-pass assignment, and varargs; `X86_64ABIInfo` implements AMD64 eightbyte classification (`Integer`, `SSE`, `SSEUp`, `X87`, etc.), return/argument coercion, AVX-width-sensitive decisions, and SysV varargs; `WinX86_64ABIInfo` implements MS x64 plus vectorcall/regcall/HVA rules; helpers like `rewriteInputConstraintReferences`, `GetSSETypeAtOffset`, `GetINTEGERTypeAtOffset`, `GetX86_64ByValArgumentPair`, and `BitsContainNoUserData` are central.
- Dependencies: broad use of Clang AST/C++ ABI hooks, `DiagnosticFrontend`, LLVM `DataLayout`, vector/integer types, calling-convention enums, module attributes, and EH helpers.
- Integration role: this is the core ABI lowering logic for the most common targets. Factory functions at the end select the proper `TargetCodeGenInfo` variant. It also performs codegen-time ABI diagnostics for AVX/AVX512 mismatches between caller and callee feature sets.
- Risks: this file encodes many platform-compatibility exceptions keyed off OS, target triple, `LangOptions::ClangABICompat`, AVX level, calling convention, and ABI family. Small changes can silently break bitcode compatibility, interop with GCC/MSVC, or varargs/register save behavior. The `getBuildArguments`-style comments do not exist here; most guarantees are implicit in helper naming and comments.
- Study notes: read in layers. First, `X86_32ABIInfo::computeInfo()` and `X86_64ABIInfo::computeInfo()` to see top-level flow. Then study the classifier helpers. For x86-64, the eightbyte classifier and post-merge rules are the conceptual center. For x86-32, focus on free-register accounting, `inalloca`, and platform-specific struct passing.

## `sources/llvm-project/clang/lib/CodeGen/Targets/XCore.cpp`
- Purpose: provides XCore varargs lowering and emits XCore-specific linker metadata describing C-visible symbol types as “TypeStrings”.
- Important symbols: `TypeStringCache` prevents infinite recursion while encoding recursive record types and distinguishes `NonRecursive`, `Recursive`, `Incomplete`, `IncompleteUsed`; `appendType()` and its helpers encode builtins, qualifiers, pointers, arrays, functions, enums, and records; `XCoreTargetCodeGenInfo::emitTargetMetadata()` attaches `xcore.typestrings` named metadata.
- Dependencies: `DefaultABIInfo`, `CodeGenModule`, many Clang AST type nodes, LLVM YAML/string utilities, `ASTRecordLayout`, metadata APIs.
- Integration role: beyond normal ABI lowering, XCore emits ABI/tooling metadata for globals and functions with C linkage so the linker can validate type safety properties.
- Risks: type-string generation is intentionally conservative; unsupported builtins or type forms return `false`, which suppresses metadata emission. Recursive caching is subtle and stateful; incorrect cache transitions would yield malformed or prematurely expanded recursive encodings.
- Study notes: the comments above `TypeStringCache` are the design spec. `appendRecordType()` and `appendEnumType()` show the exact ordering rules: unions and enums are sorted; structs preserve declaration order.

## `sources/llvm-project/clang/lib/CodeGen/TrapReasonBuilder.cpp`
- Purpose: implements deferred construction of trap-reason payloads from Clang diagnostics without actually emitting those diagnostics.
- Important symbols: `TrapReasonBuilder` inherits `DiagnosticBuilder`; destructor extracts formatted message into `TrapReason::Message`, stores category, then calls `Clear()` so `DiagnosticBuilder::~DiagnosticBuilder()` does not emit.
- Dependencies: `TrapReasonBuilder.h`, `DiagnosticsEngine`, `Diagnostic`, category lookup from `DiagnosticIDs`.
- Integration role: lets CodeGen reuse existing diagnostic formatting machinery to annotate emitted trap instructions or related runtime-check artifacts.
- Risks: semantics depend on `Clear()` suppressing normal diagnostic emission. Lifetime is also important: `TrapReason` must outlive use of its `StringRef` message view.
- Study notes: the destructor is the key behavior; this is RAII around a diagnostic builder with intentionally altered side effects.

## `sources/llvm-project/clang/lib/CodeGen/TrapReasonBuilder.h`
- Purpose: declares `TrapReason`, a small owning container for trap message/category, and `TrapReasonBuilder`, the RAII helper that fills it.
- Important symbols: `TrapReason::isEmpty()` treats category-only reasons as non-empty; `TrapReasonBuilder` deletes copy/move operations to preserve builder lifetime semantics.
- Dependencies: `clang/Basic/Diagnostic.h`, `llvm::SmallString`, `StringRef`.
- Integration role: public CodeGen utility interface consumed where trap diagnostics need to be materialized into strings rather than emitted to diagnostic consumers.
- Risks: `TrapReason::getMessage()` returns a `StringRef` into internal storage; consumers must not outlive the object. The interface assumes callers only use trap diagnostics declared in `DiagnosticTrapKinds.td`.
- Study notes: read together with the `.cpp`; the header explains the semantic difference from normal `DiagnosticBuilder`.

## `sources/llvm-project/clang/lib/CodeGen/VarBypassDetector.cpp`
- Purpose: analyzes a function body to find local variable declarations whose scopes can be bypassed by `goto` or `switch` jumps.
- Important symbols: `Init()` resets state and builds scope data; `BuildScopeInformation()` walks declarations/statements, records origin scopes for jumps in `FromScopes`, destination scopes for labels/cases in `ToScopes`, and builds a parent-scope chain in `Scopes`; `Detect()` computes bypassed variables by walking scope ancestors from source and destination until they meet.
- Dependencies: `CodeGenModule`, AST `Stmt`/`Decl` classes, `runWithSufficientStackSpace()` to recurse safely.
- Integration role: lightweight alternative to `JumpScopeChecker`, used in CodeGen to know whether a local may be skipped by control flow and thus may need conservative treatment.
- Risks: `IndirectGotoStmt` immediately forces `AlwaysBypassed` because precise analysis is abandoned. The algorithm deliberately treats statement vs expression scope propagation differently, and mishandling that distinction would over/under-report bypasses.
- Study notes: the core idea is simple tree ancestry on synthetic scope nodes keyed only by local-storage `VarDecl`s. Labels/cases are handled iteratively to avoid deep recursion.

## `sources/llvm-project/clang/lib/CodeGen/VarBypassDetector.h`
- Purpose: declares the bypass detector and documents how it differs from semantic jump-scope checking.
- Important symbols: state containers `Scopes`, `FromScopes`, `ToScopes`, `Bypasses`, and `AlwaysBypassed`; public API is `Init()` plus `IsBypassed(const VarDecl *)`.
- Dependencies: `CodeGenModule.h`, LLVM dense containers, Clang AST forward declarations.
- Integration role: reusable analysis utility inside CodeGen for control-flow-sensitive handling of locals.
- Risks: `AlwaysBypassed` is a coarse fallback; once set, every local is treated as bypassed. Users of this API must understand that it is intentionally conservative.
- Study notes: the header comment is accurate about scope: it only detects jumps into local-variable scope, not jumps out.

## `sources/llvm-project/clang/lib/CrossTU/CMakeLists.txt`
- Purpose: defines the `clangCrossTU` library target and its link surface.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `Support` and `TargetParser`; `add_clang_library(clangCrossTU ...)` currently builds only `CrossTranslationUnit.cpp` and links against `clangAST`, `clangBasic`, `clangDriver`, `clangFrontend`, and `clangUnifiedSymbolResolution`.
- Dependencies: CMake target graph for LLVM/Clang.
- Integration role: packages CrossTU functionality as a standalone Clang library with explicit frontend/driver/USR dependencies.
- Risks: link dependencies are nontrivial; this code uses AST importing, diagnostics, driver-based AST creation, YAML, and triples, so build breaks will show up quickly if the dependency list drifts.
- Study notes: useful for quickly identifying that CrossTU is not just an analysis helper; it depends on driver and frontend machinery.

## `sources/llvm-project/clang/lib/CrossTU/CrossTranslationUnit.cpp`
- Purpose: implements Cross Translation Unit import support: index parsing, invocation-list parsing, AST loading from dumps or source, target/language compatibility checks, AST importing, caching, and diagnostic emission.
- Important symbols: `IndexErrorCategory` and `IndexError` bridge old-style error codes to human-readable messages; `parseCrossTUIndex()` and `parseInvocationList()` parse the two external file formats; `CrossTranslationUnitContext::getCrossTUDefinitionImpl()` drives lookup, AST loading, triple/lang validation, and import; nested `ASTUnitStorage` caches ASTs by file and lookup name and enforces load thresholds; nested `ASTLoader` loads `.ast` dumps or reconstructs ASTs from compilation command lines.
- Dependencies: `ASTImporter`, `ASTUnit`, `CompilerInstance`, diagnostics, driver AST creation, `USRGeneration`, LLVM YAML parser, `IOSandbox`, `ManagedStatic`, `Statistic`, `TargetParser::Triple`.
- Integration role: central CTU runtime used by analyses/checkers to resolve out-of-TU function or variable definitions into the current AST context. It also emits user-facing diagnostics for missing indexes, incompatible targets/languages, ambiguous invocation lists, and threshold limits.
- Risks: many failure modes are expected and intentionally downgraded to warnings or remarks. Compatibility is narrow: only same-language and same C++ dialect CTU is accepted in visible code. Caches and importer shared state are mutable and long-lived; incorrect reuse could mask import errors. `loadFromSource()` explicitly disables the sandbox while running the driver.
- Study notes: read in this order: index parsing helpers, `getCrossTUDefinitionImpl()`, `ASTUnitStorage`, then `ASTLoader`. The many `STATISTIC`s give a good map of expected operational issues.

## `sources/llvm-project/clang/lib/DependencyScanning/CMakeLists.txt`
- Purpose: defines the `clangDependencyScanning` library and its compilation/link dependencies.
- Important symbols/configuration: links LLVM `Core`, `Option`, `Support`, `TargetParser`; builds several implementation files including `DependencyGraph.cpp`, filesystem/service/worker pieces, module cache, and collectors; depends on generated `ClangDriverOptions`; links against `clangAST`, `clangBasic`, `clangFrontend`, `clangLex`, `clangSerialization`, and pthreads.
- Dependencies: CMake target graph plus generated driver options.
- Integration role: groups dependency scanning infrastructure into a dedicated library with both frontend and serialization support.
- Risks: dependency scanning spans parallelism, serialization, and command-line handling, so missing generated option dependencies or thread libs would be destabilizing.
- Study notes: this file quickly shows the subsystem breadth even without reading all source files.

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyGraph.cpp`
- Purpose: implements small `ModuleDeps` utilities for iterating resolved file dependencies and lazily materializing build arguments.
- Important symbols: `ModuleDeps::forEachFileDep()` resolves each stored dependency path relative to `FileDepsBaseDir` using `ASTReader::ResolveImportedPath`; `getBuildArguments()` lazily converts `BuildInfo` from `CowCompilerInvocation` to a concrete `std::vector<std::string>`.
- Dependencies: `clang/DependencyScanning/DependencyGraph.h`, `clang/Serialization/ASTReader.h`, LLVM `SmallString`, `std::variant`-style access to `BuildInfo`.
- Integration role: helper layer inside dependency scanning that normalizes paths and exposes the command line needed to rebuild/import a module.
- Risks: the visible comment explicitly says `getBuildArguments()` is not thread-safe and assumes single-threaded use; that is a concrete concurrency hazard if callers evolve. Path resolution correctness depends on imported-path semantics from serialization.
- Study notes: this is a small but revealing file because it shows `ModuleDeps` storing deferred build state rather than eagerly materialized command lines.
