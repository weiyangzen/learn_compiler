## `sources/llvm-project/clang/lib/Analysis/UnsafeBufferUsage.cpp`
Core implementation of Clang’s unsafe-buffer analysis and fix-it synthesis. It walks AST bodies/initializers, classifies unsafe pointer/buffer operations, groups related variables, and optionally emits replacement suggestions.

Important symbols:
- `FastMatcher`, `MatchDescendantVisitor`, `forEachDescendant*`: lightweight AST traversal/matching layer used instead of higher-level ASTMatchers for performance.
- Safety helpers such as `isPtrBufferSafe`, `isSafeSpanTwoParamConstruct`, `isSafeArraySubscript`, `isNullTermPointer`, and libc-format parsing helpers encode the analysis’ accepted “safe” patterns.
- `Gadget` hierarchy splits patterns into `WarningGadget` and `FixableGadget`; concrete gadgets cover pointer arithmetic, dereference, array subscripting, `std::span` construction, libc calls, annotated functions, etc.
- `DeclUseTracker`, variable grouping logic, and `FixitStrategy` plumbing determine whether all uses of a variable are understood well enough to rewrite it.
- Entry points are `clang::checkUnsafeBufferUsage(...)` and `clang::matchUnsafePointers(...)`.

Dependencies/integration:
- Deeply tied to Clang AST, source-location, lexer, format-string, and attribute infrastructure.
- Uses generated gadget lists via `UnsafeBufferUsageGadgets.def`.
- Delegates policy and diagnostics to `UnsafeBufferUsageHandler`, including opt-out regions and formatting of inserted attributes.

Risks:
- Heuristic-heavy; safe/unsafe recognition is intentionally incomplete and can yield false positives/false negatives.
- Fix-its are source-text based and fragile around macros, unusual declarators, attributes/specifiers, overloads, and unsupported declarations.
- Suggestion generation is mostly limited to locals/parameters and specific rewrite strategies (`std::span`, `std::array`).
- Large file with many special cases; regressions are likely when extending gadget coverage.

Study notes:
- The main pipeline is `populateStmtsForFindingGadgets` -> `findGadgets` -> `applyGadgets`.
- Warning discovery and fixable-use discovery are separated; fixes are only attempted when all relevant uses are “claimed”.
- Function-parameter rewrites may synthesize overload shims to preserve old raw-pointer entry points.

## `sources/llvm-project/clang/lib/Analysis/plugins/CMakeLists.txt`
Top-level build gate for sample static-analyzer plugins under `clang/lib/Analysis/plugins`.

Important configuration:
- Builds subdirectories only when `CLANG_ENABLE_STATIC_ANALYZER`, `CLANG_PLUGIN_SUPPORT`, and `LLVM_ENABLE_PLUGINS` are all enabled.
- The comment explains the constraint: these plugins rely on unresolved symbols and are only usable on platforms/toolchains supporting Clang plugins.

Integration role:
- Keeps example/test plugins out of unsupported builds.
- Drives the three plugin examples: `SampleAnalyzer`, `CheckerDependencyHandling`, `CheckerOptionHandling`.

Risk/study note:
- If plugin support is off, related tests/examples silently disappear from the build graph.

## `sources/llvm-project/clang/lib/Analysis/plugins/CheckerDependencyHandling/CMakeLists.txt`
Build recipe for the dependency-handling analyzer plugin example.

Important configuration:
- `LLVM_LINK_COMPONENTS` only includes `Support`.
- Exports symbols from `CheckerDependencyHandlingAnalyzerPlugin.exports`.
- Builds a `MODULE`/`BUILDTREE_ONLY` library from `CheckerDependencyHandling.cpp`.
- Links against `clangAnalysis`, `clangAST`, `clangStaticAnalyzerCore`, `clangStaticAnalyzerFrontend`.

Integration role:
- Produces a loadable analyzer plugin used by tests.

Risk/study note:
- Plugin ABI/export correctness depends on the `.exports` file and analyzer API compatibility.

## `sources/llvm-project/clang/lib/Analysis/plugins/CheckerDependencyHandling/CheckerDependencyHandling.cpp`
Minimal analyzer plugin used to test checker dependency registration.

Important symbols:
- `Dependency` and `DependendentChecker`, both `Checker<check::BeginFunction>` with no behavior.
- `clang_registerCheckers(CheckerRegistry&)` registers both and adds a dependency from `example.DependendentChecker` to `example.Dependency`.
- `clang_analyzerAPIVersionString` exports the analyzer plugin ABI version string.

Dependencies/integration:
- Uses static analyzer checker/registry APIs.
- Intended for plugin-loading tests, not real diagnostics.

Risks/study notes:
- The checker bodies are intentionally empty; all value is in registry behavior.
- The checker name typo (`Dependendent`) is part of the visible API in tests, so renaming would break expectations.

## `sources/llvm-project/clang/lib/Analysis/plugins/CheckerOptionHandling/CMakeLists.txt`
Build recipe for the checker-option-handling plugin example.

Important configuration:
- Same structure as the other example plugins: exported symbol file, `MODULE BUILDTREE_ONLY`, analyzer/frontend/core/AST/analysis link dependencies.

Integration role:
- Produces a test plugin for option registration/lookup behavior.

Risk/study note:
- Like the other plugin CMake files, this is mostly ABI/build plumbing.

## `sources/llvm-project/clang/lib/Analysis/plugins/CheckerOptionHandling/CheckerOptionHandling.cpp`
Example analyzer plugin showing checker option registration and runtime lookup.

Important symbols:
- `MyChecker` is a no-op `Checker<check::BeginFunction>`.
- `registerMyChecker(CheckerManager&)` registers the checker and prints the boolean checker option `ExampleOption` via `llvm::outs()`.
- `shouldRegisterMyChecker(...)` always returns `true`.
- `clang_registerCheckers(...)` registers the checker factory and declares the checker option metadata.
- `clang_analyzerAPIVersionString` exports ABI compatibility.

Dependencies/integration:
- Exercises `CheckerRegistry::addCheckerOption` and `AnalyzerOptions::getCheckerBooleanOption`.
- Used by tests to verify plugin-provided option wiring.

Risks/study notes:
- Output side effect on registration is test-oriented.
- Option type/default/description strings are user-facing registry metadata.

## `sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/CMakeLists.txt`
Build recipe for the sample analyzer plugin.

Important configuration:
- Defines `SampleAnalyzerPlugin` as a loadable module from `MainCallChecker.cpp`.
- Uses an exported-symbol file and links the same analyzer/frontend/core/AST/analysis libraries as the other examples.

Integration role:
- Produces the plugin artifact used by sample plugin tests.

Risk/study note:
- Standard plugin boilerplate; main sensitivity is symbol export and analyzer ABI.

## `sources/llvm-project/clang/lib/Analysis/plugins/SampleAnalyzer/MainCallChecker.cpp`
Simple example plugin checker that reports calls to `main`.

Important symbols:
- `MainCallChecker : Checker<check::PreStmt<CallExpr>>`.
- `BugType BT{this, "call to main", "example analyzer plugin"}` defines the diagnostic category/text.
- `checkPreStmt(...)` resolves the callee to `FunctionDecl`, checks identifier `"main"`, generates an error node, and emits a `PathSensitiveBugReport`.
- `clang_registerCheckers(...)` registers `example.MainCallChecker`.
- `clang_analyzerAPIVersionString` exports ABI versioning.

Dependencies/integration:
- Uses path-sensitive analyzer reporting APIs and checker registry.
- Serves as a concrete plugin example for test coverage.

Risks/study notes:
- Only catches direct callee resolution via analyzer `SVal`; indirect/unresolved calls are ignored.
- It is intentionally trivial and diagnostic-focused.

## `sources/llvm-project/clang/lib/Basic/ASTSourceDescriptor.cpp`
Small utility implementation for `ASTSourceDescriptor`, abstracting either a Clang module or PCH source.

Important symbols:
- `ASTSourceDescriptor::ASTSourceDescriptor(Module&)` captures module signature, directory path, and AST file path if present.
- `getModuleName()` returns either `ClangModule->Name` or the stored `PCHModuleName`.

Dependencies/integration:
- Depends on `clang::Module` metadata from the basic/module layer.
- Likely used anywhere Clang needs a compact identifier for serialized AST origins.

Risks/study notes:
- The implementation is intentionally thin; semantics depend heavily on `Module` fields being populated.
- `getModuleName()` falls back to a different storage path for non-module descriptors.

## `sources/llvm-project/clang/lib/Basic/Attributes.cpp`
Implementation of attribute-name normalization, attribute existence queries, parsed-kind lookup, spelling selection, and typo correction support.

Important symbols:
- `canonicalizeScopeName` and `canonicalizeAttrName` normalize GNU/Clang scope spellings and `__foo__` forms.
- `clang::hasAttribute(...)` consults generated tables plus plugin-provided attribute handlers, with a hardcoded OpenMP special case for `omp::directive` and `omp::sequence`.
- `AttributeCommonInfo` methods compute normalized names/ranges, parsed kinds, spelling-list indices, and C++11 attribute argument constraints.
- `tryGetCorrectedScopeName` / `tryGetCorrectedAttrName` use `SimpleTypoCorrection` against generated spelling tables.

Dependencies/integration:
- Relies on generated `.inc` files for attribute metadata and parsing behavior.
- Integrates plugin attributes through `getAttributePluginInstances()`.

Risks/study notes:
- Normalization is syntax-sensitive; GNU/C++11/C23/HLSL paths differ.
- Several behaviors are table-driven, so visible control flow is only part of the full attribute system.

## `sources/llvm-project/clang/lib/Basic/BuiltinTargetFeatures.h`
Header-only parser/evaluator for builtin required-feature expressions.

Important symbols:
- `clang::Builtin::TargetFeatures` evaluates feature expressions over a `StringMap<bool>` of caller features.
- Supports conjunction `,`, disjunction `|`, and parentheses, with `,` binding tighter than `|`.
- `getAndFeatures` parses one OR-segment at a time; `hasRequiredFeatures` iterates until a satisfied segment is found.

Dependencies/integration:
- Used by builtin feature gating in `Builtins.cpp`.
- Pure string-based evaluator; feature names are looked up directly in `CallerFeatureMap`.

Risks/study notes:
- Assumes no spaces and balanced parentheses; malformed input hits assertions.
- Parsing is simple but hand-rolled, so edge-case maintenance matters.

## `sources/llvm-project/clang/lib/Basic/Builtins.cpp`
Core implementation of Clang builtin metadata access, registration, filtering, and feature checks.

Important symbols:
- `BuiltinInfos`, `BuiltinStrings`, shard machinery, and `Builtin::Context::getShardAndInfo` provide storage/lookup for builtin metadata.
- `initializeBuiltins(...)` registers supported builtins into `IdentifierTable`, then honors `-fno-builtin-*` removals.
- `builtinIsSupported(...)` filters by language/extension mode flags.
- Query helpers parse attribute strings for vector width, printf/scanf-like behavior, nonnull indices, callback encodings, redeclarability, and required target features.
- `shouldGenerateFPMathIntrinsic(...)` encapsulates math builtin lowering policy around errno, optimization, fast-math-like conditions, and target-specific constness.

Dependencies/integration:
- Uses generated `Builtins.inc`/`BuiltinHeaders.def` tables and target-provided builtin shards.
- Interacts with `TargetInfo`, `LangOptions`, `IdentifierTable`, and LLVM triples.

Risks/study notes:
- Much behavior is encoded in compact attribute strings and tablegen-generated data, so bugs can hide in metadata rather than code.
- Aux-target registration is less filtered than normal target registration.
- `shouldGenerateFPMathIntrinsic` is policy-dense and worth reading carefully if math lowering changes.

## `sources/llvm-project/clang/lib/Basic/CLWarnings.cpp`
Tiny mapping layer from selected MSVC `/W` numeric warning IDs to Clang diagnostic groups.

Important symbols:
- `clang::diagGroupFromCLWarningID(unsigned)` returns `std::optional<diag::Group>`.
- Hardcoded mappings include IDs like `4005`, `4018`, `4100`, `4910`, `4996`.

Integration role:
- Bridges cl.exe-style warning controls into Clang’s diagnostic-group system.

Risks/study notes:
- Coverage is intentionally partial; unmapped IDs return empty.
- Changes here directly affect compatibility with MSVC-style warning flags.

## `sources/llvm-project/clang/lib/Basic/CMakeLists.txt`
Build script for the `clangBasic` library and generated version metadata.

Important configuration:
- Generates `VCSVersion.inc` via `GenerateVersionFromVCS.cmake`, using LLVM/Clang repository/revision variables when available.
- Applies `CLANG_VENDOR` compile definition to `Version.cpp` when set.
- Builds `clangBasic` from a wide set of platform, diagnostic, target, and utility sources, plus the generated version include.
- Declares dependencies on generated artifacts like `omp_gen`, `ClangDriverOptions`, and `target_parser_gen`.
- Links `LLVM_ATOMIC_LIB` privately.

Integration role:
- Central library-definition unit for Clang’s “basic” layer.

Risks/study notes:
- Build output varies with VCS metadata and vendor branding inputs.
- Generated headers are transitively required by many consumers, so dependency ordering matters.

## `sources/llvm-project/clang/lib/Basic/CharInfo.cpp`
Static ASCII classification table backing `clang::charinfo` routines.

Important symbols:
- `const uint16_t clang::charinfo::InfoTable[256]` maps each byte to bitmask flags like `CHAR_DIGIT`, `CHAR_UPPER`, `CHAR_PUNCT`, whitespace classes, etc.

Dependencies/integration:
- Supports fast lexer/parser character classification in the basic layer.

Risks/study notes:
- Table is ASCII-specific and manually laid out; correctness is entirely data-driven.
- Comments document byte positions, making it easier to audit changes.

## `sources/llvm-project/clang/lib/Basic/CodeGenOptions.cpp`
Constructor/reset logic for `CodeGenOptions`.

Important symbols:
- `CodeGenOptions::CodeGenOptions()` initializes all options from `CodeGenOptions.def` and sets default `RelocationModel` to `llvm::Reloc::PIC_`.
- `resetNonModularOptions(StringRef ModuleFormat)` resets options based on compatibility categories from generated option-definition files, with special handling for debug options in raw PCM/module contexts.

Dependencies/integration:
- Driven by generated `CodeGenOptions.def` and `DebugOptions.def`.
- Used to scrub non-modular state when reusing codegen settings for modules.

Risks/study notes:
- Behavior depends on `CompatibilityKind` metadata in generated defs.
- The `raw` module-format branch is a narrow but important semantic exception.

## `sources/llvm-project/clang/lib/Basic/Cuda.cpp`
CUDA-version and GPU-architecture mapping utilities for Clang’s CUDA/offload support.

Important symbols:
- `CudaNameVersionMap` maps string versions, enum values, and `VersionTuple`s.
- Conversion helpers: `CudaVersionToString`, `CudaStringToVersion`, `ToCudaVersion`.
- Architecture/version policy: `MinVersionForOffloadArch`, `MaxVersionForOffloadArch`, `CudaArchToID`.
- Feature gating: `CudaFeatureEnabled(...)`.
- Classification helpers: `IsNVIDIAAcceleratedOffloadArch`, `IsNVIDIAFamilySpecificOffloadArch`.

Dependencies/integration:
- Works with `OffloadArch`, LLVM `VersionTuple`, and target-selection logic.

Risks/study notes:
- Hardcoded architecture/version tables require ongoing maintenance as CUDA and GPU generations evolve.
- AMD offload arches are intentionally treated as outside CUDA-version constraints.

## `sources/llvm-project/clang/lib/Basic/DarwinSDKInfo.cpp`
Parser and compatibility logic for Darwin `SDKSettings.json` metadata.

Important symbols:
- `RelatedTargetVersionMapping::map` and `parseJSON` implement version remapping between related Apple platforms.
- Helpers parse Xcode platform names, derive LLVM OS/environment pairs, synthesize legacy platform info when modern `SupportedTargets` is absent, and extract version fields.
- `DarwinSDKInfo::parseDarwinSDKSettingsJSON(...)` builds a `DarwinSDKInfo` from JSON, including supported target triples and cross-platform version maps.
- `clang::parseDarwinSDKInfo(...)` reads `SDKSettings.json` from a VFS-backed SDK root and returns either parsed info, `nullopt` if absent, or an error if invalid.

Dependencies/integration:
- Uses LLVM JSON, VFS, `MemoryBuffer`, path utilities, triples, and `VersionTuple`.
- Supplies SDK metadata needed by Darwin target/toolchain logic.

Risks/study notes:
- Mixed support for modern and legacy SDK formats increases complexity.
- Version-map parsing is selective and currently specialized for known Apple platform relationships.
- Missing/invalid fields usually degrade to `nullopt` or hard errors depending on stage.
