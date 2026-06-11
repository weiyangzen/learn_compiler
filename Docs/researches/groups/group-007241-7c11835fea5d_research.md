## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/PDBApiTest.cpp`
- **Purpose:** Verifies `PDBSymbol::create` returns the correct concrete `PDBSymbol*` subclass for each `PDB_SymType`, and falls back to `PDBSymbolUnknown` for unsupported/invalid tags.
- **Important symbols/configuration:** `MockSession` minimally satisfies `IPDBSession`; `MockRawSymbol` minimally satisfies `IPDBRawSymbol`; `MOCK_SYMBOL_ACCESSOR` auto-generates default-returning overrides for the large accessor surface; `PDBApiTest::SetUp` populates `SymbolMap`; `VerifyDyncast` and `VerifyUnknownDyncasts` are the core assertions.
- **Dependencies:** Depends on the PDB public API interfaces (`IPDBSession`, `IPDBRawSymbol`, enum types), concrete symbol wrapper classes, LLVM RTTI helpers like `llvm::isa`, and GoogleTest.
- **Integration role:** This is effectively a dispatch-table test for the PDB symbol factory. If symbol-tag mappings change, this test is meant to catch broken class selection without requiring a real PDB.
- **Risks:** The test hardcodes the expected one-to-one mapping for many enum values, so API evolution requires manual updates. The mocks return trivial defaults everywhere, so this only covers type construction/dyn-casting, not behavioral correctness.
- **Study notes:** Good entry point for understanding LLVM’s PDB symbol layering: raw symbol interface -> factory -> typed wrapper classes.

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/PDBVariantTest.cpp`
- **Purpose:** Exercises integer-to-`APSInt` conversion for `pdb::Variant` across signed, unsigned, and `bool` cases.
- **Important symbols/configuration:** `PDBVariantIntegerTest<T>` generates representative values including extrema; `TestTypes` spans `bool`, 8/16/32/64-bit integer types; `ToAPSInt` checks `isSigned`, `isNegative`, and string rendering.
- **Dependencies:** Uses `llvm::pdb::Variant`, `APSInt`, `SmallString`, type traits, numeric limits, and GoogleTest typed tests.
- **Integration role:** Validates that PDB variant numeric values preserve sign semantics when converted into LLVM arbitrary-precision integer form, which matters for uniform downstream formatting/analysis.
- **Risks:** Only integer variants are covered; non-integer `Variant` forms are out of scope here. String comparison relies on `std::to_string` conventions matching `APSInt::toString`.
- **Study notes:** Useful when tracing how PDB values get normalized into LLVM core scalar types.

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/PublicsStreamTest.cpp`
- **Purpose:** Tests `PublicsStream::findByAddress` and related address-map behavior using a synthetic publics stream built in memory.
- **Important symbols/configuration:** `PublicSym` intentionally stores non-null-terminated names to catch accidental C-string misuse; `MockPublics` builds MSF/GSI/public and symbol streams; `GSymbols` encodes duplicate-address cases; `nthSymbolAddress` introspects the underlying record order.
- **Dependencies:** Uses PDB native stream builders (`GSIStreamBuilder`, `PDBFileBuilder`-adjacent pieces), MSF layout/stream classes, CodeView symbol deserialization, and `PublicsStream`/`SymbolStream`.
- **Integration role:** Covers a real integration slice from symbol emission into GSI/publics layout, then lookup by `(segment, offset)` and decoding back into `PublicSym32`.
- **Risks:** Assumes ordering semantics for duplicate addresses; changes in builder sort/order rules could legitimately alter expectations. The corruption test mutates backing bytes directly, so it is tightly coupled to record layout details.
- **Study notes:** Strong reference for how public symbol tables, address maps, and record streams fit together in LLVM’s native PDB reader/writer stack.

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/StringTableBuilderTest.cpp`
- **Purpose:** Verifies `PDBStringTableBuilder` serialization/deserialization and hash-trait behavior for the `/names` table.
- **Important symbols/configuration:** `Simple` inserts several strings crafted to exercise slot-0 placement and hash-table wraparound; reinsertions must return stable IDs; `Builder.commit` writes to a `BinaryStreamWriter`; `PDBStringTable::reload` reads it back; `StringTableHashTraitsTest` checks 16-bit hash lookup key compression for large string tables.
- **Dependencies:** `PDBStringTable`, `PDBStringTableBuilder`, binary stream reader/writer classes, LLVM error matchers, and GoogleTest.
- **Integration role:** Confirms builder output matches reader expectations and that reverse lookups by ID/string round-trip correctly.
- **Risks:** Hash-related expectations are intentionally structural; hash algorithm/version changes would require updates. This does not validate malformed input handling.
- **Study notes:** Helpful for understanding the PDB `/names` table ABI: serialized size calculation, commit, reload, and hash indirection.

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/TpiStreamTest.cpp`
- **Purpose:** Tests TPI stream type lookup APIs against a real `SimpleTest.pdb`.
- **Important symbols/configuration:** `getPdbPath` resolves test input; `openSimplePdb` loads file bytes into `PDBFile`, then parses headers and stream data; tests cover `getType`, `getTypeOrEmpty`, `tryGetType`, and `getTypeOrError` around known indices `0x1000`/`0x1001`.
- **Dependencies:** `PDBFile`, `TpiStream`, CodeView `TypeIndex`/`CVType`, filesystem/path support, test input discovery, and LLVM `Expected/Error`.
- **Integration role:** Validates actual on-disk PDB parsing rather than mocks, especially index bounds/error reporting for TPI type records.
- **Risks:** Relies on external fixture `SimpleTest.pdb`; if that fixture changes, type-index expectations and exact error strings may break. Error-message assertions are intentionally exact and brittle.
- **Study notes:** Good map of the TPI API surface and its three failure-reporting styles: sentinel invalid type, `optional`, and `Expected`.

## `sources/llvm-project/llvm/unittests/DebugInfo/Symbolizer/CMakeLists.txt`
- **Purpose:** Declares the Symbolizer unit test target.
- **Important symbols/configuration:** `set(LLVM_LINK_COMPONENTS Symbolize)` limits required LLVM component linkage; `add_llvm_unittest(DebugInfoSymbolizerTests MarkupTest.cpp)` builds the test binary; `target_link_libraries(... LLVMTestingSupport)` adds test helpers.
- **Dependencies:** CMake-side dependency on the `Symbolize` component and `LLVMTestingSupport`.
- **Integration role:** Minimal build glue that isolates symbolizer markup tests into their own unittest target.
- **Risks:** Very little; if `MarkupTest.cpp` grows dependencies beyond `Symbolize`, this file must be updated.
- **Study notes:** Shows the standard LLVM unittest pattern: declare link components first, then the unittest target, then private test-support linkage.

## `sources/llvm-project/llvm/unittests/DebugInfo/Symbolizer/MarkupTest.cpp`
- **Purpose:** Tests parsing behavior of `llvm::symbolize::MarkupParser` for plain text, inline markup, ANSI escapes, and multiline tags.
- **Important symbols/configuration:** `isNode` matcher inspects `MarkupNode::{Text,Tag,Fields}`; tests cover no input, malformed markup treated as plain text, proper tag/field extraction, escape-sequence tokenization, and multiline accumulation with `flush()`.
- **Dependencies:** `Markup.h`, `Twine`/`formatv` support includes, GoogleMock field/sequence matchers, and GoogleTest.
- **Integration role:** Defines the observable grammar/streaming behavior for markup parsing used by symbolizer output post-processing.
- **Risks:** Parser behavior is asserted very concretely, including exact text preservation for malformed inputs and newline handling. Any grammar relaxation/tightening will need synchronized test updates.
- **Study notes:** The multiline tests are especially useful for understanding parser statefulness across `parseLine` calls.

## `sources/llvm-project/llvm/unittests/Debuginfod/CMakeLists.txt`
- **Purpose:** Declares the Debuginfod unit test target.
- **Important symbols/configuration:** Builds `DebuginfodTests` from `DebuginfodTests.cpp`; links `LLVMDebuginfod`, `LLVMHTTP`, and `LLVMTestingSupport`.
- **Dependencies:** Debuginfod client library plus HTTP support.
- **Integration role:** Encapsulates debuginfod client tests in a separate target with explicit HTTP linkage.
- **Risks:** Build-time only; if client implementation shifts dependencies, linkage here must track it.
- **Study notes:** Indicates debuginfod tests exercise real client-facing code rather than pure utility helpers.

## `sources/llvm-project/llvm/unittests/Debuginfod/DebuginfodTests.cpp`
- **Purpose:** Verifies debuginfod client behavior for local cache hits and guaranteed cache misses.
- **Important symbols/configuration:** `ASSERT_NO_ERROR` macro converts `std::error_code` into fatal test messages; `CacheHit` creates a temp file matching the expected `llvmcache-<key>` naming convention; `CacheMiss` sets `DEBUGINFOD_CACHE_PATH`/`DEBUGINFOD_URLS` env vars and initializes `HTTPClient`.
- **Dependencies:** `getCachedOrDownloadArtifact`, filesystem/path utilities, environment variables, HTTP client init, LLVM error test matchers.
- **Integration role:** Covers the top-level artifact resolution path, including env-var-driven defaults and the invariant that a no-URL cache miss should not create cache directories.
- **Risks:** Environment mutation is process-global; test ordering/isolation matters. The tests avoid network use by forcing empty URL lists, so remote download behavior is not covered.
- **Study notes:** The cache format assumption is visible: the cached file name encodes the lookup key.

## `sources/llvm-project/llvm/unittests/Demangle/CMakeLists.txt`
- **Purpose:** Declares the `DemangleTests` unittest target and its source list.
- **Important symbols/configuration:** Links `Demangle` and `Support`; compiles six test sources covering generic, D, Itanium, output buffer, partial demangle, and Rust paths.
- **Dependencies:** LLVM demangling library plus support utilities.
- **Integration role:** Centralizes demangler-focused tests into one target.
- **Risks:** Straightforward build glue; source list must stay aligned with test files.
- **Study notes:** Signals the demangler test surface is intentionally split by ABI/language family.

## `sources/llvm-project/llvm/unittests/Demangle/DLangDemangleTest.cpp`
- **Purpose:** Parameterized validation of `llvm::dlangDemangle`.
- **Important symbols/configuration:** `DLangDemangleTestFixture` demangles in `SetUp` and `free`s in `TearDown`; test values include valid module/special-symbol forms, invalid prefixes, missing type sequences, and back-reference edge cases.
- **Dependencies:** `llvm/Demangle/Demangle.h`, GoogleTest parameterized tests, GoogleMock string assertions, C allocation ownership.
- **Integration role:** Locks down D demangling grammar, especially error returns (`nullptr`) and back-reference handling.
- **Risks:** Large table-driven test is tightly coupled to exact output wording. Memory ownership is manual, so the fixture pattern matters.
- **Study notes:** Comments beside back-reference cases are useful for understanding D mangling decoder position semantics.

## `sources/llvm-project/llvm/unittests/Demangle/DemangleTest.cpp`
- **Purpose:** Smoke/regression tests for the generic `llvm::demangle` entry point.
- **Important symbols/configuration:** Covers Itanium, block-invoke names, MSVC, Rust v0, D, passthrough of unknown strings, and a regression for `_ExtInt` template-arg demangling.
- **Dependencies:** Public `demangle` facade and GoogleMock.
- **Integration role:** Ensures the top-level demangler dispatcher selects the right backend and preserves existing output strings for common ABI families.
- **Risks:** Only a thin cross-section; backend-specific correctness lives elsewhere. Exact string outputs make even benign formatting changes test-visible.
- **Study notes:** Good first file if the question is “what does LLVM’s public demangle API promise?”

## `sources/llvm-project/llvm/unittests/Demangle/ItaniumDemangleTest.cpp`
- **Purpose:** Tests internal Itanium demangler parser/node mechanics beyond plain string output.
- **Important symbols/configuration:** `TestAllocator` wraps `BumpPtrAllocator`; `NodeMatcher::Visitor` is a compile-time construction check for node matchers from `ItaniumNodes.def`; `OperatorOrdering` validates parser operator table sorting; `MethodOverride` proves CRTP override of `parseType`; `HalfType` checks `_Float16` parsing/base-name extraction.
- **Dependencies:** Internal `ItaniumDemangle.h`, allocator support, gtest/gmock, and generated node definitions.
- **Integration role:** Guards parser internals and extension points, not just end-user demangled strings.
- **Risks:** Because it targets internals, it is more brittle to refactors of parser tables/node APIs. Some assertions are compile-time/structural rather than functional.
- **Study notes:** Valuable for understanding the CRTP parser architecture and node visitation pattern in the Itanium demangler.

## `sources/llvm-project/llvm/unittests/Demangle/OutputBufferTest.cpp`
- **Purpose:** Verifies formatting and mutation behavior of the shared demangler `OutputBuffer`.
- **Important symbols/configuration:** `printToString` streams values into `OutputBuffer`; tests cover integer/char/string formatting, `insert`, `prepend`, buffer growth, and notification hooks via a derived `MyOutputBuffer`.
- **Dependencies:** `MicrosoftDemangleNodes.h`/`Utility.h` for `OutputBuffer`, C allocation ownership, and GoogleTest.
- **Integration role:** Protects a low-level output primitive reused by demangler implementations, especially position-sensitive mutations and callback notifications.
- **Risks:** Manual `std::free(OB.getBuffer())` is required; tests encode ownership expectations. Mutation-order assertions are exact.
- **Study notes:** If debugging demangler output corruption, this file shows the intended semantics of insertion/prepend and observer callbacks.

## `sources/llvm-project/llvm/unittests/Demangle/PartialDemangleTest.cpp`
- **Purpose:** Exercises `ItaniumPartialDemangler` APIs for decomposing mangled function names into context/base/return/parameter components and metadata flags.
- **Important symbols/configuration:** `NamesToTest` is a large corpus covering lambdas, constructors/destructors, templates, ABI tags, and fixed-point types; tests cover classification (`isFunction`, `isData`, `isSpecialName`, `isCtorOrDtor`), swap behavior, failure handling, and buffer reallocation semantics.
- **Dependencies:** `llvm/Demangle/Demangle.h`, manual heap buffer management, and GoogleTest.
- **Integration role:** Defines the contract for clients that need structured access to Itanium mangled names without full pretty-printing only.
- **Risks:** Exact split outputs are brittle and intentionally comprehensive. Buffer API tests depend on precise ownership/reallocation behavior.
- **Study notes:** Strong reference for the partial demangler’s non-string-returning API surface.

## `sources/llvm-project/llvm/unittests/Demangle/RustDemangleTest.cpp`
- **Purpose:** Basic success/failure coverage for `llvm::rustDemangle`.
- **Important symbols/configuration:** Tests one valid Rust v0 symbol and two invalid inputs; returned strings are manually freed.
- **Dependencies:** Demangle facade plus GoogleMock/GTest.
- **Integration role:** Very small guard that the Rust demangler is wired in and rejects malformed prefixes.
- **Risks:** Minimal corpus; substantial Rust demangling behavior is not covered here.
- **Study notes:** Mostly useful as a smoke test reference for the C-style ownership contract.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/CMakeLists.txt`
- **Purpose:** Declares the top-level `ExecutionEngineTests` target and adds JITLink/Orc/MCJIT subdirectories.
- **Important symbols/configuration:** Links core execution-engine-related LLVM components; conditionally adds `MCJIT` tests only if native architecture is both built and JIT-enabled using `LLVM_TARGETS_TO_BUILD`, `LLVM_TARGETS_WITH_JIT`, and `LLVM_NATIVE_ARCH`.
- **Dependencies:** Execution engine, interpreter, ORC JIT, runtime dyld, MC, core, support.
- **Integration role:** Build orchestration layer for execution-engine-related unittest suites.
- **Risks:** Conditional MCJIT enablement can hide tests on unsupported builds; this is intentional platform gating.
- **Study notes:** Shows LLVM’s standard way to avoid building native-arch JIT tests when the target backend is unavailable.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/ExecutionEngineTest.cpp`
- **Purpose:** Tests `ExecutionEngine` global-mapping semantics and one symbol-lookup platform quirk.
- **Important symbols/configuration:** Fixture creates an interpreter-backed engine via `EngineBuilder`; `NewExtGlobal` creates external globals; tests cover forward/reverse mappings, clearing module mappings, automatic cleanup on GV destruction, and Darwin-specific underscore stripping in `RTDyldMemoryManager::getSymbolAddressInProcess`.
- **Dependencies:** `Interpreter`, `RTDyldMemoryManager`, IR building classes, `DynamicLibrary`, and GoogleTest.
- **Integration role:** Validates the bookkeeping layer around globals/symbol resolution shared by execution engines.
- **Risks:** Symbol lookup test is platform-conditional and intentionally encodes Darwin mangling behavior. Mapping tests assume current reverse-map semantics around duplicate names and address reuse.
- **Study notes:** Useful for understanding how `ExecutionEngine` tracks both `GlobalValue* -> address` and reverse address lookups.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32ErrorTests.cpp`
- **Purpose:** Focuses on AArch32 JITLink error handling and relocation range failures.
- **Important symbols/configuration:** Global graph/section helpers and fixture-local graph setup create synthetic blocks/symbols; tests cover `readAddend` on invalid generic edges, invalid ARM/Thumb opcodes, `applyFixup` failures for unsupported edge kinds/opcodes, and boundary checks for `Thumb_Call`/`Thumb_Jump24` including interworking requirements.
- **Dependencies:** `llvm/ExecutionEngine/JITLink/aarch32.h`, `LinkGraph`, `SymbolStringPool`, target parser, endian helpers, LLVM error matchers.
- **Integration role:** Defines negative-path behavior for AArch32 relocation decoding/fixup logic inside JITLink.
- **Risks:** Tight coupling to relocation ranges, opcode validation rules, and error substrings. File-scope globals make test state less isolated than purely fixture-local code.
- **Study notes:** Strong reference for branch-range semantics and ARM-vs-Thumb relocation constraints in JITLink.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32Tests.cpp`
- **Purpose:** Validates AArch32 relocation kind translation and bitfield encode/decode helpers.
- **Important symbols/configuration:** `MutableHalfWords`/`MutableWord` patch immediate/reg fields while preserving unrelated bits; tests cover ELF relocation round-tripping, dynamic fixup info availability, branch immediate encoders/decoders, and MOVT/MOVW immediate/register field handling.
- **Dependencies:** ELF constants, `aarch32.h`, endian helpers, and internal JITLink AArch32 helper declarations exposed via `LLVM_ABI`.
- **Integration role:** Serves as low-level ABI correctness coverage for relocation encoding/decoding used by AArch32 JITLink backends.
- **Risks:** Highly implementation-coupled: depends on exact masks, range definitions, and helper symbols remaining reachable. “Bare” thumb-call test appears to reuse J1J2 helpers, so study carefully if behavior changes.
- **Study notes:** Best file here for understanding immediate field packing, preserved bits, and relocation kind mapping.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch64Tests.cpp`
- **Purpose:** Smoke-tests AArch64 `LinkGraph` construction and GOT/PLT table-manager deduplication.
- **Important symbols/configuration:** `EmptyLinkGraph` checks triple/pointer size/endianness and empty symbol/block collections; `GOTAndStubs` creates an external symbol, requests PLT entries twice via fresh managers, and verifies sections/entries are reused rather than duplicated.
- **Dependencies:** `aarch64.h`, `LinkGraph`, ORC symbol pool, table managers, GoogleTest.
- **Integration role:** Protects lazy creation and caching behavior of AArch64 GOT/PLT support within a graph.
- **Risks:** Structural only; does not validate machine code contents of stubs.
- **Study notes:** Mirrors x86_64 coverage and shows table-manager lifecycle independence from persistent graph state.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/CMakeLists.txt`
- **Purpose:** Declares `JITLinkTests` and its source set.
- **Important symbols/configuration:** Links all built targets plus `JITLink`, `Object`, `OrcShared`, `Support`, and `TargetParser`; adds a wide source list spanning architecture backends, link-graph utilities, EH frame handling, memory manager errors, and stubs; links `LLVMTestingSupport`.
- **Dependencies:** Broad JITLink and target stack.
- **Integration role:** Central build manifest for the JITLink unittest suite.
- **Risks:** Because it links `${LLVM_TARGETS_TO_BUILD}`, suite availability and coverage depend on configured backends.
- **Study notes:** Good index of the JITLink test surface.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/COFFLinkGraphTests.cpp`
- **Purpose:** Tests `GetImageBaseSymbol` lookup behavior in COFF link graphs.
- **Important symbols/configuration:** Covers missing symbol, external/absolute/defined `__ImageBase`, cache persistence after symbol removal, cache reset, and custom symbol name support.
- **Dependencies:** `JITLinkTestUtils.h`, COFF JITLink helpers, generic `LinkGraph`, GoogleTest.
- **Integration role:** Validates a small but important utility used by COFF relocation/fixup logic that needs the image base symbol.
- **Risks:** Cache semantics are intentional; callers must know that results persist until `reset()`.
- **Study notes:** Demonstrates symbol lookup precedence across external, absolute, and defined symbol sets.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/EHFrameSupportTests.cpp`
- **Purpose:** Integration-tests EH-frame splitting and edge fixing on a real embedded Mach-O arm64 object.
- **Important symbols/configuration:** `TestObjectBytes` is a raw object fixture; `BasicSuccessCase` creates a graph, runs splitter/fixer passes, then uses `EHFrameCFIBlockInspector` to classify CIEs/FDEs and verify personality/CIE/PCBegin/LSDA edges; `ExternalPCBegin` ensures edge fixing tolerates symbols made external before processing.
- **Dependencies:** `EHFrameSupport.h`, Mach-O arm64 graph creation/passes, error helpers, GoogleTest, and a large baked binary fixture.
- **Integration role:** High-value end-to-end coverage for unwind metadata transformation in JITLink.
- **Risks:** Fixture is opaque and large; failures can be hard to interpret. The test is tied to Mach-O arm64 object semantics and exact pass behavior.
- **Study notes:** Best file for learning how LLVM models `.eh_frame` data as graph blocks and reloc edges.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/JITLinkTestUtils.cpp`
- **Purpose:** Supplies reusable test utilities and a smoke test for mock JITLink infrastructure.
- **Important symbols/configuration:** `BlockContentBytes` exports stable sample payload via `BlockContent`; `lookupResolveEverythingToNull` and `lookupErrorOut` are async-lookup helpers; `makeMockContext` wires `MockJITLinkMemoryManager` and `MockJITLinkContext`; `SmokeTest` proves the defaults can successfully “link” a tiny Mach-O x86_64 graph.
- **Dependencies:** Utility header, Mach-O x86_64 linker entrypoint, LLVM error helpers, GoogleTest.
- **Integration role:** Shared substrate for many JITLink tests, especially ones that want deterministic memory-manager and async-lookup behavior.
- **Risks:** Smoke test is backend-specific to Mach-O x86_64; helper defaults assume “successful enough” linking, not realistic resolution.
- **Study notes:** Read this alongside the header to understand the mock context/memory-manager design.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/JITLinkTestUtils.h`
- **Purpose:** Declares mock memory-manager/context types and helper utilities for JITLink tests.
- **Important symbols/configuration:** `MockJITLinkMemoryManager` exposes overridable `Allocate/Deallocate/Abandon/Finalize` lambdas around a simple allocation object; `MockInFlightAlloc` forwards callbacks; `MockJITLinkContext` exposes overridable lookup, resolved/finalized notifications, mark-live pass, and pass-config hooks; `JoinErrorsInto` accumulates multiple `Error`s.
- **Dependencies:** `JITLink.h`, ORC executor-address abstractions, `unique_function`, and async continuation types.
- **Integration role:** Gives tests precise control over JITLink orchestration without needing real allocators or symbol resolvers.
- **Risks:** `MockJITLinkContext` destructor deallocates stored finalized allocs and reports failures, so callback sequencing matters. Many members are mutable hooks; misuse can mask real lifecycle assumptions.
- **Study notes:** This header is the main test seam for injecting failures into JITLink’s async pipeline.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/LinkGraphTests.cpp`
- **Purpose:** Broad unit coverage for core `LinkGraph`, `Section`, `Block`, and `Symbol` APIs.
- **Important symbols/configuration:** Tests construction, address computations, symbol properties, section emptiness, cross-section iteration, edge iteration ordering, mutable/immutable content transitions, writer/reader access, lookup-by-name, symbol-kind transformations (`makeExternal`, `makeAbsolute`, `makeDefined`), symbol/block transfers, section merges, block splitting, graph-owned buffer allocation, C-string block detection, and `BasicLayout` honoring `NoAlloc`.
- **Dependencies:** `JITLinkTestUtils.h`, `JITLink.h`, ORC object-file interface, support memory utilities, error matchers.
- **Integration role:** This is the central behavioral spec for the generic link-graph data model used across JITLink backends.
- **Risks:** Very wide surface and many exact container-size/order expectations; internal refactors can ripple here. Some death tests only run in debug builds.
- **Study notes:** Most useful file in the JITLink subset for understanding the graph abstraction itself.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/MachOLinkGraphTests.cpp`
- **Purpose:** Verifies helpers that fetch/create standard Mach-O sections in a `LinkGraph`.
- **Important symbols/configuration:** `getMachODefaultRWDataSection` and `getMachODefaultTextSection` should create empty sections with the standard Mach-O names and expected memory protections.
- **Dependencies:** `MachO.h`, generic `LinkGraph`, ORC symbol pool, GoogleTest.
- **Integration role:** Locks down canonical section naming/protection conventions used by Mach-O JITLink code generation and transforms.
- **Risks:** Minimal; mostly a contract test for helper defaults.
- **Study notes:** Small but useful if tracing where canonical `__TEXT`/data sections originate in graph construction.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/MemoryManagerErrorTests.cpp`
- **Purpose:** Ensures JITLink surfaces allocation failures from the memory manager.
- **Important symbols/configuration:** Uses `makeMockContext` to override `MockJITLinkMemoryManager::Allocate` with a `StringError`; links a simple Mach-O x86_64 graph and expects overall failure.
- **Dependencies:** JITLink test utilities, Mach-O x86_64 linker entrypoint, LLVM error test helpers.
- **Integration role:** Negative-path coverage for the initial allocation phase in the JITLink pipeline.
- **Risks:** Narrow scope: only first-allocation failure is covered.
- **Study notes:** Good example of how the mock memory manager is intended to inject pipeline errors.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/StubsTests.cpp`
- **Purpose:** Tests generic pointer/stub generation helpers across multiple architectures.
- **Important symbols/configuration:** `GenerateStub` creates an absolute function symbol, pointer section/block via `getAnonymousPointerCreator`, and jump stub via `getPointerJumpStubCreator`; per-arch tests validate edge kinds, targets, pointer sizes, and exact emitted stub bytes for x86_64, AArch64, x86, LoongArch32, and LoongArch64.
- **Dependencies:** Generic JITLink plus arch-specific backends, ORC object-file interface, memory support, error helpers.
- **Integration role:** Confirms architecture-specific stub/pointer templates are wired into the generic creator interfaces correctly.
- **Risks:** Exact byte-sequence assertions are intentionally strict and architecture-ABI coupled.
- **Study notes:** Best single file for comparing stub strategy differences across architectures in JITLink.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/X86_64Tests.cpp`
- **Purpose:** Smoke-tests x86_64 `LinkGraph` construction and GOT/PLT table-manager reuse.
- **Important symbols/configuration:** Same structure as `AArch64Tests.cpp`: validates target properties on an empty graph, then verifies that requesting a PLT entry for the same external symbol does not duplicate GOT/PLT sections or entries across manager instances.
- **Dependencies:** `x86_64.h`, `LinkGraph`, ORC symbol pool, GoogleTest.
- **Integration role:** Protects x86_64-specific table manager caching behavior.
- **Risks:** Structural only; does not inspect stub instructions or relocation contents.
- **Study notes:** Pair with the AArch64 version to see the shared table-manager pattern across backends.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/CMakeLists.txt`
- **Purpose:** Declares the `MCJITTests` target and its platform-specific source/configuration.
- **Important symbols/configuration:** Links analysis/core/execution-engine/MC/MCJIT/passes/runtime dyld/scalar opts/support/target/native codegen pieces; source list includes core, C API, memory manager, multiple module, and object cache tests; appends `MCJITTests.def` on MSVC; exports all symbols under MinGW/Cygwin via linker flags.
- **Dependencies:** Full MCJIT stack plus target support.
- **Integration role:** Build manifest for native-codegen MCJIT tests.
- **Risks:** Platform-conditional source and link flags mean behavior differs by toolchain.
- **Study notes:** Shows how LLVM keeps MCJIT tests portable across Windows variants.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITCAPITest.cpp`
- **Purpose:** Exercises MCJIT through the C API, including custom memory managers, pass pipelines, stackmaps, reserve-allocation callbacks, yield callbacks, and global mappings.
- **Important symbols/configuration:** Global flags track callback execution; round-trip memory-manager callbacks forward to `SectionMemoryManager`; `TestReserveAllocationSpaceMemoryManager` records reserved vs used section sizes; fixture builds small IR modules/functions through the C API; `buildAndRunPasses` and `buildAndRunOptPasses` use `LLVMRunPasses`.
- **Dependencies:** LLVM C APIs for core/analysis/execution engine/targets/passes, `SectionMemoryManager`, host-triple gating via inherited `MCJITTestAPICommon`, and GoogleTest.
- **Integration role:** Defines how the public C API should behave for common MCJIT workflows and callback contracts.
- **Risks:** Heavy platform gating via `SKIP_UNSUPPORTED_PLATFORM` and additional architecture checks. Uses manual C API resource management extensively. Some tests encode Darwin/x86_64-specific unwind expectations.
- **Study notes:** Best file for understanding MCJIT’s C API contract surface and memory-manager callback ABI.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITMemoryManagerTest.cpp`
- **Purpose:** Stress-tests `SectionMemoryManager` allocation, alignment, reservation, reuse, and finalize behavior.
- **Important symbols/configuration:** Covers basic/large/many/varied allocations, pre-allocation via `reserveAllocationSpace`, reuse after finalize, and bulk pre-allocation sizing; verifies non-overlap by writing distinct byte patterns and checking alignment modulo requested alignment.
- **Dependencies:** `SectionMemoryManager`, `sys::Process::getPageSizeEstimate`, GoogleTest.
- **Integration role:** Provides behavioral guarantees for the memory manager used by MCJIT and related JIT components.
- **Risks:** Large loops and pointer-range heuristics can be sensitive to allocator/page behavior across platforms. Tests are performance-heavy compared to most unit tests.
- **Study notes:** Useful if debugging JIT memory fragmentation, alignment, or reservation logic.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITMultipleModuleTest.cpp`
- **Purpose:** Tests MCJIT behavior when one `ExecutionEngine` owns multiple modules with cross-module calls and globals.
- **Important symbols/configuration:** Built on `MCJITTestBase`; helper checkers execute function pointers for add/accumulate semantics; cases cover two-module and three-module call graphs, external references across modules, consecutive call chains, global variable lookup/access, and `FindFunctionNamed`.
- **Dependencies:** `MCJIT.h`, shared test base helpers from an unavailable file, GoogleTest.
- **Integration role:** Defines supported and unsupported multi-module MCJIT behaviors, including some known-failing recursive cross-module scenarios that remain enabled but marked FIXME.
- **Risks:** Several tests document unsupported behavior but still execute; failures likely reflect MCJIT limitations rather than recent regressions. Some functionality depends on unseen helpers in `MCJITTestBase`.
- **Study notes:** Read as behavioral documentation for MCJIT’s module-linking model more than as isolated algorithm tests.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITObjectCacheTest.cpp`
- **Purpose:** Tests `ObjectCache` integration with MCJIT.
- **Important symbols/configuration:** `TestObjectCache` stores compiled objects by module identifier, tracks duplicate inserts and lookups, and returns copies so the cache retains ownership; fixture builds a module whose `main` returns a known code and checks whether later JIT runs reuse cached objects or recompile.
- **Dependencies:** `MCJIT.h`, `ObjectCache`, `SectionMemoryManager`, memory buffers, string maps/sets, and unseen `MCJITTestBase`.
- **Integration role:** Validates MCJIT’s cache lookup/notify flow and object identity keyed by module identifier.
- **Risks:** Cache semantics hinge on module identifier strings, not structural module equality. Distinguishing cache hit vs recompile is done by differing return codes, which is simple but indirect.
- **Study notes:** Good file for understanding how MCJIT’s object cache API is intended to be used and owned.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTest.cpp`
- **Purpose:** Core MCJIT C++ API smoke/regression tests for globals, functions, repeated lookup, and lazy function creation.
- **Important symbols/configuration:** Uses `MCJITTestBase`; covers JITing a global, add function, main-returning function, function returning a global, deep nested call chains (`multiple_functions`), repeated `getPointerToFunction` on an external declaration, and lazy function creator handlers using both raw function pointer and capturing lambda forms.
- **Dependencies:** `DynamicLibrary` for fallback symbol resolution in lazy creator tests, shared MCJIT test base, GoogleTest.
- **Integration role:** Defines expected everyday MCJIT API behavior and records a known bug around `getPointerToGlobal()` in commented-out test form.
- **Risks:** Contains platform exclusions and an ARM-specific exclusion for multiple relocations. Some tests depend on side effects in lazy resolution and host-process symbols.
- **Study notes:** The commented `increment_global` block is useful because it documents a known MCJIT semantic limitation.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestAPICommon.h`
- **Purpose:** Shared platform-gating and native-target initialization utilities for MCJIT API tests.
- **Important symbols/configuration:** `SKIP_UNSUPPORTED_PLATFORM` macro gates tests on `ArchSupportsMCJIT`, `OSSupportsMCJIT`, and `HostCanBeTargeted`; constructor initializes native target and asm printer, registers `AssumptionCacheTracker`, normalizes host triple, and appends `-elf` on Windows; vectors record supported/unsupported arch/OS/environment sets.
- **Dependencies:** LLVM target initialization, pass registry initialization, host triple detection, triple parsing, and ADT helpers.
- **Integration role:** Centralizes the logic that keeps MCJIT tests from running on known-unsupported hosts or toolchain configurations.
- **Risks:** The support lists are hand-maintained policy. The comment around `initializeAssumptionCacheTrackerPass` signals a non-obvious dependency that could be fragile.
- **Study notes:** Important context for interpreting skipped MCJIT tests: many are intentionally host-conditional, not universally expected to run.
