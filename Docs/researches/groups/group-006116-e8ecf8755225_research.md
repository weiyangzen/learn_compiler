## `sources/llvm-project/clang/unittests/CodeGen/CodeGenExternalTest.cpp`
- Purpose: exercises Clang codegen as an embeddable library, specifically `CodeGenerator::GetAddrOfGlobal`, `CodeGen::convertTypeForMemory`, and `CodeGen::getLLVMFieldNumber` while the module is still open.
- Important symbols: `MyASTConsumer` wraps a real `CodeGenerator`, forwards all `ASTConsumer` hooks, records `toplevel_decls`, and calls `test_codegen_fns()` from `HandleTranslationUnit` before `Builder->HandleTranslationUnit()` can finalize the module. `TestProgram` defines one struct and one function as the fixture input.
- Dependencies/integration: depends on `TestCompiler.h` for a minimal `CompilerInstance` + `CodeGenerator` harness; uses Clang AST/CodeGen APIs and LLVM IR types directly.
- Risks/study notes: assertions rely on the fixture containing exactly the expected top-level decls and on primitive size lower bounds rather than exact layout, so it validates broad ABI properties but not target-specific packing details. The global `test_codegen_fns_ran` is test-local state.

## `sources/llvm-project/clang/unittests/CodeGen/DemangleTrapReasonInDebugInfo.cpp`
- Purpose: unit-tests parsing of trap reason metadata encoded into function names via `DemangleTrapReasonInDebugInfo`.
- Important symbols: `CheckValidCommon` and `CheckInvalidCommon` centralize validation of the returned optional `(Category, Message)` pair; tests cover normal, empty-category, empty-message, all-empty, prefix-only, and invalid-name cases.
- Dependencies/integration: depends on `clang/CodeGen/ModuleBuilder.h` for `DemangleTrapReasonInDebugInfo` and `ClangTrapPrefix`; pure string-level validation with gtest.
- Risks/study notes: one test documents current acceptance of `__builtin_verbose_trap` with empty category and message, explicitly flagging that Sema may later reject it. Good file for tracing the expected encoding format.

## `sources/llvm-project/clang/unittests/CodeGen/IRMatchers.h`
- Purpose: provides a small IR/metadata pattern-matching DSL used by CodeGen unit tests to search LLVM IR, especially TBAA metadata trees.
- Important symbols: `MatcherContext` maintains a stack of pending entities (`Value`, `Metadata`, `Type`) plus operand indices; matcher hierarchy includes `Matcher`, `EntityMatcher<T>`, `AnyMatcher`, `CondMatcher`, `SavingMatcher`, `SameAsMatcher`, `ConstantIntMatcher`, `InstructionMatcher`, `ValueTypeMatcher`, `NameMetaMatcher`, and `MTupleMatcher`. Builder helpers like `MInstruction`, `MConstInt`, `MMTuple`, `MSameAs`, and `match/matchNext` form the public test DSL.
- Dependencies/integration: tightly coupled to LLVM IR classes (`Instruction`, `MDTuple`, `ValueAsMetadata`, `Type`, `BasicBlock`); used heavily by `TBAAMetadataTest.cpp`.
- Risks/study notes: several paths use `llvm_unreachable` for unknown container kinds, so matcher misuse will hard-fail. Ownership is via `std::shared_ptr`, acceptable for tests but not optimized. `SameAsMatcher` depends on precise stack shape, so understanding `MatcherContext::getQuery()` is key.

## `sources/llvm-project/clang/unittests/CodeGen/TBAAMetadataTest.cpp`
- Purpose: verifies Clang’s StructPath TBAA metadata generation across scalar stores, structs, typedef’d anonymous structs, C vs C++, arrays, inheritance, virtual bases, and template specializations.
- Important symbols/configuration: `TBAATestCompiler` enables `CodeGenOptions::StructPathTBAA` and `OptimizationLevel = 1`; reusable matcher fragments (`OmnipotentCharC`, `AnyPtr`, `OmnipotentCharCXX`) encode expected metadata subtrees. Each test compiles a one-function program and matches store/load instructions plus attached TBAA tuples.
- Dependencies/integration: depends on `IRMatchers.h` DSL and `TestCompiler.h` harness; validates emitted LLVM metadata structure rather than just AST or semantic properties.
- Risks/study notes: many expectations bake in exact offsets and metadata names, so these tests are intentionally sensitive to ABI/layout and naming policy changes. The `FIXME` comments document known weaknesses: anonymous typedef’d structs can collapse to the same descriptor, and array field structure information is lost.

## `sources/llvm-project/clang/unittests/CodeGen/TestCompiler.h`
- Purpose: lightweight test harness that constructs a `CompilerInstance`, target, preprocessor, AST context, and LLVM code generator from an in-memory source buffer.
- Important symbols: `TestCompiler` owns `LLVMContext`, `CompilerInstance`, `CodeGenerator`, emitted `Module *M`, and computed `PtrSize`. `init()` installs an `ASTConsumer` and source buffer; `compile()` parses the TU, extracts the generated module, then asserts there is exactly one defined function containing exactly one basic block.
- Dependencies/integration: uses real Clang frontend pieces (`createDiagnostics`, `createPreprocessor`, `createASTContext`, `CreateLLVMCodeGen`, `ParseAST`) and normalizes the target triple to Linux/unknown vendor/environment.
- Risks/study notes: `compile()` encodes strict structural assumptions, so it only fits tiny fixtures. Pointer-size-dependent tests depend on `PtrSize` derived from the chosen target, not the host process ABI.

## `sources/llvm-project/clang/unittests/CrossTU/CMakeLists.txt`
- Purpose: defines the `CrossTUTests` unittest target.
- Important configuration: compiles `CrossTranslationUnitTest.cpp`; links against `clangAST`, `clangBasic`, `clangCrossTU`, `clangFrontend`, `clangSerialization`, `clangTooling`, plus LLVM `Support`.
- Integration role: this is the build wiring that exposes CrossTU behavior to the unit test suite.
- Study notes/risk: the dependency list shows the test spans AST import, serialization, and tooling-based AST construction; changes in those link requirements likely indicate CrossTU API surface movement.

## `sources/llvm-project/clang/unittests/CrossTU/CrossTranslationUnitTest.cpp`
- Purpose: tests cross-translation-unit function definition loading plus index and invocation-list parsing behavior.
- Important symbols: `CTUASTConsumer` builds temporary source/index/AST files during `HandleTranslationUnit`, calls `CrossTranslationUnitContext::getCrossTUDefinition`, and checks both body import success and parent-map stability. `CTUAction` overrides analyzer CTU thresholds through `AnalyzerOpts`.
- Dependencies/integration: uses `tooling::runToolOnCode`, `tooling::buildASTFromCode`, serialized `ASTUnit::Save`, and CrossTU parsing helpers `createCrossTUIndexString`, `parseCrossTUIndex`, `parseInvocationList`.
- Risks/study notes: test logic is file-system heavy and uses hard-coded USR/index record syntax (`9:c:@F@f#I#`), so it is sensitive to index format changes. Parsing tests emphasize line-numbered errors and ambiguous source-file entries, which are key behaviors for tooling consumers.

## `sources/llvm-project/clang/unittests/DependencyScanning/CMakeLists.txt`
- Purpose: defines the `ClangDependencyScanningTests` unittest target.
- Important configuration: includes `DependencyScanningFilesystemTest.cpp` and `InProcessModuleCacheTest.cpp`; links `clangDependencyScanning` and `clangFrontend`; LLVM side pulls `${LLVM_TARGETS_TO_BUILD}`, `Option`, and `Support`.
- Integration role: build-level entry point for dependency scanning filesystem and module-cache unit coverage.
- Study notes/risk: `clangFrontend` is only needed for `TextDiagnosticPrinter`, so future removal/addition of diagnostic plumbing will likely show up here first.

## `sources/llvm-project/clang/unittests/DependencyScanning/DependencyScanningFilesystemTest.cpp`
- Purpose: validates caching behavior of `DependencyScanningWorkerFilesystem` and stale-entry diagnosis in the shared cache.
- Important symbols: tests cover repeated `openFileForRead`/`getBuffer`, caching of `status`, `getRealPath`, `exists`, failure caching, invariant safety between `status` and `getRealPath`, and `DependencyScanningFilesystemSharedCache::getOutOfDateEntries`.
- Dependencies/integration: uses `InMemoryFileSystem` and `TracingFileSystem` to observe underlying filesystem calls; two worker filesystems sharing one cache verify cross-worker reuse.
- Risks/study notes: stale-cache tests intentionally show that negative results can persist after the underlying FS changes; diagnosis APIs are expected to catch this later. Directory size changes are explicitly ignored, which is an important cache-validation policy detail.

## `sources/llvm-project/clang/unittests/DependencyScanning/InProcessModuleCacheTest.cpp`
- Purpose: checks that in-process module cache reads and writes do not invalidate previously returned memory buffers.
- Important symbols: `makeInProcessModuleCache`, `ModuleCacheEntries`, and `ModuleCache::read/write`; `ReadWriteInvalidation` verifies a later write does not mutate an already-read buffer, while `ReadReadInvalidation` verifies repeated reads share stable backing storage.
- Dependencies/integration: uses real temporary files plus `llvm::MemoryBuffer` and LLVM test error helpers.
- Risks/study notes: this file is narrowly about buffer lifetime and aliasing guarantees, not eviction policy or persistence semantics. Pointer equality checks are part of the expected API contract here.

## `sources/llvm-project/clang/unittests/DirectoryWatcher/CMakeLists.txt`
- Purpose: conditionally builds `DirectoryWatcherTests` only on Apple, Linux, or Windows.
- Important configuration: links `clangDirectoryWatcher`, `LLVMTestingSupport`, and LLVM `Support`; source file is `DirectoryWatcherTest.cpp`.
- Integration role: exposes platform-specific directory watching tests only where implementations are expected.
- Study notes/risk: the platform gate is significant; unsupported platforms simply do not compile these tests, so missing coverage there is by design.

## `sources/llvm-project/clang/unittests/DirectoryWatcher/DirectoryWatcherTest.cpp`
- Purpose: end-to-end tests for directory watcher behavior: initial scan, add/modify/delete events, watched-directory removal, and watcher invalidation.
- Important symbols: `DirectoryWatcherTestFixture` creates and cleans a temporary watched directory; `VerifyingConsumer` tracks expected/optional/unexpected events across initial and non-initial phases with mutex/condition-variable synchronization; `checkEventualResultWithTimeout` bounds flakiness with a 60-second timeout.
- Dependencies/integration: exercises `DirectoryWatcher::create` callbacks with both sync and async initial scans; uses actual filesystem operations rather than a mock watcher.
- Risks/study notes: this suite is deliberately tolerant of races between initial scan and kernel notifications via `OptionalNonInitial`. It documents real-world flakiness concerns and tests ordering around invalidation, especially in async startup/destruction paths.

## `sources/llvm-project/clang/unittests/Driver/CMakeLists.txt`
- Purpose: defines the `ClangDriverTests` unittest target.
- Important configuration: includes distro, DXC, GCC version, toolchain, module cache, multilib, and sanitizer test sources; links `clangDriver`, `clangBasic`, `clangFrontend`, `clangSerialization`, plus LLVM `MC`, `Option`, `Support`, `TargetParser`, and `${LLVM_TARGETS_TO_BUILD}`.
- Integration role: central driver-unit-test aggregation target.
- Study notes/risk: breadth of linked components reflects that driver tests hit argument parsing, toolchain detection, debug info, and serialization-adjacent code paths.

## `sources/llvm-project/clang/unittests/Driver/DXCModeTest.cpp`
- Purpose: validates DXC driver mode profile parsing, validator-version argument translation, and default HLSL entrypoint handling.
- Important symbols: overloaded `validateTargetProfile` helpers check either resulting target triple or emitted error text; `ValidatorVersionValidation` inspects translated args for `OPT_dxil_validator_version`; `DefaultEntry` uses `createInvocation` to ensure default `HLSLEntry` is `"main"` unless overridden by `-E`.
- Dependencies/integration: depends on `Driver`, `Compilation`, `ToolChain::TranslateArgs`, compiler invocation creation, an in-memory FS containing `foo.hlsl`, and `SimpleDiagnosticConsumer`.
- Risks/study notes: tests intentionally accumulate `DiagnosticsEngine::getNumErrors()` across invalid cases, so expected counts are monotonic. The `-Tlib_6_x` expectation maps to `dxilv1.9--shadermodel6.15-library`, which is a concrete normalization rule worth noting.

## `sources/llvm-project/clang/unittests/Driver/DistroTest.cpp`
- Purpose: tests Linux distro detection logic from release-file content and target triple gating.
- Important symbols: many `InMemoryFileSystem` fixtures model Ubuntu, Fedora, CentOS, openSUSE, Debian, Exherbo, Arch, and Gentoo release files; assertions check specific `Distro` enum values plus convenience predicates like `IsUbuntu()` and `IsRedhat()`.
- Dependencies/integration: drives `clang::driver::Distro` against synthetic VFS content; later tests use the real host filesystem to check Windows and Linux behavior under actual host/target combinations.
- Risks/study notes: tests intentionally include overlapping release files so precedence bugs surface. Cross-platform tests use `GTEST_SKIP()` based on host OS, so some coverage is host-dependent.

## `sources/llvm-project/clang/unittests/Driver/GCCVersionTest.cpp`
- Purpose: validates `toolchains::Generic_GCC::GCCVersion::Parse`.
- Important symbols: `VersionParseTest` table covers normal versions, patched suffixes, `x` patch wildcards, invalid strings, and Windows-like suffixes; one loop checks parsed numeric and string fields.
- Dependencies/integration: includes `../../lib/Driver/ToolChains/Gnu.h`, so it reaches into a non-installed internal API.
- Risks/study notes: the whole file is excluded when LLVM is built as a dylib/shared library because `Generic_GCC` is hidden there. That build guard is the most important integration caveat.

## `sources/llvm-project/clang/unittests/Driver/ModuleCacheTest.cpp`
- Purpose: minimal regression test for `Driver::getDefaultModuleCachePath`.
- Important symbols: a single test asserts the path contains `"clang"` and ends with `"ModuleCache"`.
- Dependencies/integration: pure driver utility coverage, no filesystem setup.
- Risks/study notes: intentionally weakly specified; it guards naming shape rather than full absolute path, reducing platform brittleness.

## `sources/llvm-project/clang/unittests/Driver/MultilibBuilderTest.cpp`
- Purpose: tests multilib builder primitives and set-construction/selection behavior.
- Important symbols: validates `MultilibBuilder::flag()` conflict detection, suffix construction, `MultilibSetBuilder::Maybe()` combinatorics, regex/object filtering, and `MultilibSet::select()` against synthesized flag sets.
- Dependencies/integration: uses `diagnostic_test_driver()` from `SimpleDiagnosticConsumer.h` because selection can emit diagnostics; also relies on LLVM helpers like `StringSwitch` and `is_contained`.
- Risks/study notes: ordering matters for selection because the chosen multilib is taken from matching candidates; these tests focus on exact suffix/flag combinations, making them good references for builder semantics.

## `sources/llvm-project/clang/unittests/Driver/MultilibTest.cpp`
- Purpose: broader coverage for `Multilib`/`MultilibSet`, including equality semantics, YAML parsing, mappings, and selection logic for float ABI and ARM M-profile targets.
- Important symbols: equality/inequality tests cover suffixes and flags; `parseYaml` wrappers exercise `MultilibSet::parseYaml`; `YAML_PREAMBLE` encodes schema version expectations; later tests validate regex mappings and multilib choice for many target/flag combinations.
- Dependencies/integration: depends on driver diagnostic plumbing and YAML parsing inside the driver library; selection uses `diagnostic_test_driver()`.
- Risks/study notes: YAML schema versioning is explicitly enforced, including rejection of newer minor versions. Order of variants affects “last wins” selection behavior, shown by `SelectFloatABIReversed`.

## `sources/llvm-project/clang/unittests/Driver/SanitizerArgsTest.cpp`
- Purpose: verifies driver argument synthesis for sanitizer ignorelists and XRay list files.
- Important symbols: `SanitizerArgsTest::emulateSingleCompilation` builds a one-command compilation using an in-memory FS; `Ignorelists` checks automatic addition of resource-dir-based ASan system ignorelists plus user ignorelists; `XRayLists` checks pass-through of existing allow/ignore/attr files.
- Dependencies/integration: uses real `Driver` job construction and inspects produced `Command` arguments with gmock matchers.
- Risks/study notes: tests are filesystem-presence-sensitive by design; the driver only forwards list arguments when files exist in the supplied VFS.

## `sources/llvm-project/clang/unittests/Driver/SimpleDiagnosticConsumer.h`
- Purpose: shared test utility that captures formatted diagnostics into vectors and provides a convenience driver factory for diagnostic-only tests.
- Important symbols: `SimpleDiagnosticConsumer` overrides `HandleDiagnostic` and `clear`; `diagnostic_test_driver()` returns a `Driver` backed by an in-memory FS and this consumer.
- Dependencies/integration: included by multiple driver tests, especially multilib and DXC tests needing deterministic error capture.
- Risks/study notes: stored messages use `SmallString<32>`, which is fine because strings grow dynamically but hints the expected diagnostics are short. The helper driver is unsuitable for tests that need realistic input-file existence unless they add files themselves.

## `sources/llvm-project/clang/unittests/Driver/ToolChainTest.cpp`
- Purpose: large regression suite for toolchain detection, driver mode parsing, config-file lookup/recursion/errors, command outputs, callback execution, UEFI target defaults, and misc invocation parsing.
- Important symbols: VFS-backed GCC installation fixtures validate `printVerboseInfo()` output; `jobHasArgs` matcher inspects emitted command lines; config-file tests use both custom `FileSystemWithError` and in-memory config hierarchies; `ParsedClangName` and `ToolChain::getTargetAndModeFromProgramName` are exercised extensively.
- Dependencies/integration: touches `Driver`, `Compilation`, `ToolChain`, `CompilerInvocation`, target initialization, VFS, and diagnostics; this is one of the more integration-heavy driver test files.
- Risks/study notes: many tests compare exact verbose strings and diagnostic text, so they are intentionally brittle to user-facing wording/path changes. There is also a second local `SimpleDiagnosticConsumer` struct in this file, separate from the shared header, which can confuse searches.

## `sources/llvm-project/clang/unittests/Format/AlignBracketsTest.cpp`
- Purpose: exhaustive formatter regression suite for bracket alignment and line-breaking behavior in function calls/declarations, control statements, braced initializers, and related constructs.
- Important symbols/configuration: all tests derive from `FormatTestBase` and mutate `FormatStyle` knobs such as `AlignAfterOpenBracket`, `BreakAfterOpenBracketFunction`, `BreakBeforeCloseBracketFunction`, `BreakAfterOpenBracketBracedList`, `PackArguments.BinPack`, `PackParameters.BinPack`, `AllowAllArgumentsOnNextLine`, `AlignOperands`, and `ContinuationIndentWidth`.
- Dependencies/integration: pure clang-format testing; `verifyFormat`/`verifyNoCrash` encode both stable output and crash resistance. Many cases target interaction effects between multiple style flags rather than a single rule.
- Risks/study notes: this file documents intended semantics more than implementation details; exact whitespace output is the contract. It is especially useful for understanding precedence between “align”, “always break”, block-indent, and bin-packing options.
