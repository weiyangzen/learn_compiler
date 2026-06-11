## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTestBase.h`
- Purpose: shared test scaffold for MCJIT unit tests. `TrivialModuleBuilder` builds tiny IR modules/functions/globals; `MCJITTestBase` adds host-target setup, supported-platform filtering state, and JIT construction.
- Important symbols: `createEmptyModule`, `startFunction`, `insertAddFunction`, `insertAccumulateFunction`, and the multi-module helpers (`createCrossModuleRecursiveCase`, `createThreeModuleChainedCallsCase`, etc.) encode the common test graphs. `createJIT` constructs an `ExecutionEngine` with `EngineKind::JIT` and a `SectionMemoryManager`.
- Dependencies: LLVM IR building APIs (`LLVMContext`, `IRBuilder`, `Module`, `Function`, `Type`), execution engine APIs (`ExecutionEngine`, `EngineBuilder`, `SectionMemoryManager`), and `MCJITTestAPICommon` for host triple / shared test state.
- Integration role: this header standardizes tiny in-memory modules used to exercise symbol resolution, recursion, cross-module calls, globals, and host-JIT instantiation across MCJIT tests.
- Risks / study notes: `createJIT` ignores the `OptLevel` member and hardcodes `CodeGenOptLevel::None`; `CodeModel` and `MAttrs` are stored but unused here. Helper builders return raw `Module*`/`Function*`, so ownership is manual until wrapped in `unique_ptr`. Architecture support comments say it must stay synced with `lit.local.cfg`, so drift is a maintenance risk.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITTests.def`
- Purpose: module-definition file content for MCJIT tests on platforms/toolchains that consume `.def` files.
- Important configuration: it contains only `EXPORTS`, with no explicit symbol list.
- Integration role: likely acts as a linker-side placeholder so the test target can be built with export support enabled without enumerating exports here.
- Risks / study notes: empty export lists mean any required exported symbol behavior must come from build-system defaults or other platform logic; this file alone does not declare test-callable exports.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CMakeLists.txt`
- Purpose: declares the `OrcJITTests` unit-test target and its LLVM component/library dependencies.
- Important configuration: `LLVM_LINK_COMPONENTS` pulls in core ORC/JIT infrastructure (`ExecutionEngine`, `OrcJIT`, `OrcShared`, `OrcTargetProcess`, `JITLink`, `RuntimeDyld`, `native`, etc.). `add_llvm_unittest` enumerates all test translation units and enables `EXPORT_SYMBOLS`.
- Dependencies: target links privately against `LLVMTestingSupport` and `${ORC_JIT_TEST_LIBS}` in addition to the LLVM link components.
- Integration role: this is the build manifest tying together API tests, object-format tests, memory-manager tests, and helper sources under one gtest binary.
- Risks / study notes: test coverage availability depends on this list staying aligned with added/removed source files and with required LLVM components; `EXPORT_SYMBOLS` implies some tests depend on runtime-visible symbols.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CallSPSViaEPCTest.cpp`
- Purpose: validates `CallSPSViaEPC.h` wrappers for invoking SPS-serialized wrapper functions through an `ExecutorProcessControl`.
- Important symbols: `voidWrapper` and `mainWrapper` are local C wrapper-function entrypoints; tests cover `SPSEPCCaller` and `SPSEPCCall` in async and sync forms, with `int32_t(SPSSequence<SPSString>)` as the nontrivial signature.
- Dependencies: `SelfExecutorProcessControl`, `WrapperFunction`, `ExecutorSymbolDef::fromPtr`, LLVM `Expected`/`Error`, and `std::promise`-based MSVC workaround types.
- Integration role: confirms that ORC’s EPC call path correctly serializes argument lists, dispatches local wrapper functions, and deserializes results for both bound and ad hoc calls.
- Risks / study notes: all calls use self-EPC, so transport behavior is only exercised in-process. The observable contract here is argument-count preservation for string vectors and clean success/error propagation.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CallableTraitsHelperTest.cpp`
- Purpose: compile-time validation for `CallableTraitsHelper.h`.
- Important symbols: `CallableArgInfo<...>` is checked against free functions and lambdas, including ref-qualified parameters. Runtime test bodies are intentionally no-ops; the real assertions are `static_assert`s.
- Dependencies: ORC callable-traits header, `<tuple>`/type traits via C++ standard library, and gtest just to host compile units.
- Integration role: protects template introspection used elsewhere in ORC wrapper/callback machinery from silently decaying types or misreading callable signatures.
- Risks / study notes: this file only proves compile-time type extraction, not invocation behavior. The reference-preservation tests are important because SPS/wrapper layers can be sensitive to accidental type normalization.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CoreAPIsTest.cpp`
- Purpose: large behavioral test suite for core ORC concepts: `ExecutionSession`, `JITDylib`, lookup/materialization state machines, generators, aliases/reexports, dependency tracking, bootstrap symbols, and teardown/error paths.
- Important symbols/configuration: fixture `CoreAPIsStandardTest` comes from `OrcTestCommon.h`; tests repeatedly use `SimpleMaterializationUnit`, `MaterializationResponsibility`, `absoluteSymbols`, `symbolAliases`, `reexports`, `DefinitionGenerator`, `LookupState`, `ResourceTracker`, and `JITDylib::getDFSLinkOrder`.
- Dependencies: core ORC APIs, shared ORC errors, `llvm-config.h` for threading guards, `ScopeExit`, `thread`, `deque`, and LLVM test error matchers.
- Integration role: this is the main executable specification for ORC symbol lifecycle rules: when lookups complete, how weak/hidden/reexported symbols behave, what happens on failure, how generators suspend/resume lookups, and how bootstrap JITDylib symbols surface through the session.
- Risks / study notes: this file encodes many subtle invariants. High-value areas to study are `notifyResolved` vs `notifyEmitted`, persistence of failed side-effect-only symbols, removal semantics for unmaterialized/materializing/materialized symbols, auto-suspension of generators, and behavior when trackers/JITDylibs become defunct. Tests use both synchronous and threaded dispatch paths, but mostly through minimal fake materializers, so they specify protocol more than backend codegen behavior.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/EPCGenericJITLinkMemoryManagerTest.cpp`
- Purpose: tests the generic EPC-backed JITLink memory manager and symbol-based construction helpers.
- Important symbols: `SimpleAllocator` models reserve/initialize/release over mapped memory; `testReserve`, `testInitialize`, and `testRelease` expose those methods as wrapper-callable entrypoints. Tests cover allocation/finalization/free and `EPCGenericJITLinkMemoryManager::Create` from `JITDylib` and `ExecutionSession`.
- Dependencies: `EPCGenericJITLinkMemoryManager`, `SelfExecutorProcessControl`, ORC RT bridge SPS signatures, `jitlink::SimpleSegmentAlloc`, `sys::Memory`, and `absoluteSymbols`.
- Integration role: verifies that ORC can drive remote-like memory management through EPC symbol addresses, including lookup of allocator entrypoints from a symbol table or bootstrap symbols.
- Risks / study notes: `SimpleAllocator::initialize` directly copies content, zero-fills tails, changes page protections, and invalidates instruction cache only when the segment is not executable; that logic is the critical ABI-facing behavior under test. Missing-symbol cases confirm creation fails early rather than deferring to runtime.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/EPCGenericMemoryAccessTest.cpp`
- Purpose: exercises the typed remote-memory access facade `EPCGenericMemoryAccess`.
- Important symbols: local wrapper functions implement write/read operations for integers, pointers, raw buffers, and strings; fixture `EPCGenericMemoryAccessTest` wires those function addresses into `EPCGenericMemoryAccess::FuncAddrs`.
- Dependencies: `EPCGenericMemoryAccess`, `SelfExecutorProcessControl`, SPS wrapper serialization types (`SPSMemoryAccessUInt*Write`, `SPSExecutorAddrRange`, etc.), and LLVM `ExecutorAddr`.
- Integration role: ensures the memory-access abstraction performs correct type-specific marshalling and unmarshalling across the EPC call layer.
- Risks / study notes: coverage is in-process and trust-based; wrappers dereference raw addresses directly, so these tests validate API shape and serialization more than isolation/safety. The pointer and buffer tests are useful for checking address/value distinction and exact byte preservation.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ExecutionSessionWrapperFunctionCallsTest.cpp`
- Purpose: validates `ExecutionSession` helper APIs for synchronous and asynchronous SPS wrapper invocation and registered JIT dispatch handlers.
- Important symbols: `addWrapper`, `addAsyncWrapper`, and `voidWrapper`; tests use `callSPSWrapper`, `callSPSWrapperAsync`, `wrapAsyncWithSPS`, `registerJITDispatchHandlers`, and `runJITDispatchHandler`.
- Dependencies: `ExecutionSession`, `SelfExecutorProcessControl`, `AbsoluteSymbols`, `ExecutorProcessControl`, MSVC promise workaround types, and explicit SPS input/output buffer serialization.
- Integration role: confirms the session can call wrapper-function entrypoints directly and can register symbol-tagged async dispatch handlers inside a `JITDylib`.
- Risks / study notes: the async non-void callback sets the promise in both error and success branches without `else`; with the current happy-path tests this is fine, but it is a pattern worth noticing. Manual SPS buffer assembly in the dispatch-handler test shows the low-level contract expected by the handler registry.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ExecutorAddressTest.cpp`
- Purpose: unit tests for `ExecutorAddr`, `ExecutorAddrRange`, and `ExecutorSymbolDef`.
- Important symbols: default/null semantics, ordering operators, `fromPtr`/`toPtr`, tag/untag transformations, range containment/overlap, and symbol-pointer conversions with implicit `Callable`/`Exported` flags.
- Dependencies: shared ORC address/symbol definition headers and minimal `OrcTestCommon.h`.
- Integration role: these types are foundational for ORC EPC, memory access, and symbol tables; the tests pin down their value semantics and pointer adaptation rules.
- Risks / study notes: the tagging test is ABI-relevant because it models pointer metadata stripping/reconstitution. Function-pointer conversions also assert that `ExecutorSymbolDef::fromPtr` marks callables correctly, which downstream wrapper dispatch depends on.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/IndirectionUtilsTest.cpp`
- Purpose: tests stub generation in `IndirectionUtils.h`.
- Important symbols: `createImplPointer` and `makeStub` are applied to a function with `sret` and `byval` attributes; the resulting IR is inspected for a load followed by a tail call carrying the expected attributes.
- Dependencies: ORC indirection utilities, LLVM IR types/attributes, and helper builders from `OrcTestCommon.h`.
- Integration role: validates that ORC-generated call-through stubs preserve ABI-relevant calling-convention metadata instead of just shape-compatible function types.
- Risks / study notes: this is a narrow but high-value ABI test; losing `sret`/`byval` propagation would break real calls even if symbol lookup succeeded. The test checks IR structure, not machine code.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_linux.yaml`
- Purpose: YAML description of an ELF shared object for input-driven object-format/linking tests.
- Important contents: x86_64 `ET_DYN` image exporting `sayA`; `.rodata` contains `"Hello from A\0"`. Dynamic linkage shows one `puts` PLT entry, GNU hash/version tables, RELA relocations, init/fini arrays, GOT/PLT layout, and exported dynamic symbol `sayA`.
- Dependencies: libc (`puts`, `__cxa_finalize`, weak TM clone hooks), ELF program headers, relocation records, and symbol tables encoded for LLVM YAML object tooling.
- Integration role: serves as stable binary-tooling test data for ELF parsing/loading/linking paths in ORC/JITLink-related tests.
- Risks / study notes: the file captures concrete ABI details such as relocation kinds (`R_X86_64_RELATIVE`, `GLOB_DAT`, `JUMP_SLOT`) and loadable segment protections. Any test depending on addresses, section names, or symbol visibility is tied to this exact fixture layout.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/A/A_macho.yaml`
- Purpose: YAML description of a fat Mach-O dylib fixture exporting `sayA`.
- Important contents: three slices are present: x86_64, arm64, and arm64e. Each slice has `@rpath/libA.dylib` as `LC_ID_DYLIB`, exports `_sayA`, imports `_printf`, includes stub/GOT or auth-stub/auth-got sections, chained fixups, function starts, and unwind info.
- Dependencies: Mach-O load commands (`LC_SEGMENT_64`, `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_LOAD_DYLIB`, `LC_CODE_SIGNATURE` on arm64 variants) and platform-specific slice metadata.
- Integration role: cross-architecture Mach-O fixture for tests that need deterministic dylib metadata, exported symbol trie contents, and fixup encodings.
- Risks / study notes: arm64e slice includes authenticated pointer sections (`__auth_stubs`, `__auth_got`), so tests using this fixture may implicitly depend on pointer-auth-aware handling. The fixture is fat, so consumers must pick the correct slice rather than treating it as a single-image file.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_linux.yaml`
- Purpose: ELF shared-object fixture parallel to A, but exporting `sayB`.
- Important contents: same overall x86_64 `ET_DYN` structure as A; `.rodata` contains `"Hello from B\0"`, dynamic symbol table exports `sayB`, and PLT/GOT/RELA records again reference libc `puts` and weak runtime hooks.
- Dependencies: standard ELF shared-library metadata plus the same relocation and loader structures as A.
- Integration role: companion fixture for multi-dylib/linking tests that need distinct exported symbol names and payload strings while keeping layout nearly identical.
- Risks / study notes: because A and B are structurally similar, tests can isolate symbol-name and dependency-graph behavior without incidental binary-shape differences. That also means accidental fixture drift between A and B would be easy to miss but could affect deterministic comparisons.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/B/B_macho.yaml`
- Purpose: fat Mach-O dylib fixture parallel to A, exporting `sayB`.
- Important contents: x86_64, arm64, and arm64e slices; `LC_ID_DYLIB` is `@rpath/libB.dylib`; export trie publishes `_sayB`; imports `_printf`; string contents change to `"Hello from B\n\0"` in Mach-O slices.
- Dependencies: same Mach-O command families as A, including chained fixups and authenticated sections for arm64e.
- Integration role: second Mach-O fixture for multi-library tests needing separate dylib identities and exports with otherwise controlled structure.
- Risks / study notes: like A, slice-specific ABI details matter. The near-isomorphism with A suggests tests are meant to compare loader/linker behavior across multiple dylibs, not across differing binary complexity.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_linux.yaml`
- Purpose: ELF shared-object fixture representing a consumer library that depends on multiple sibling dylibs and exports `sayC`.
- Important contents: `DT_NEEDED` entries reference `libA.so`, `libB.so`, and `libZ.so`; `DT_RUNPATH` is `$ORIGIN/../A:$ORIGIN/../B:$ORIGIN/../Z`. PLT relocations target `sayA`, `sayB`, and `sayZ`, while local export `sayC` lives in `.text`.
- Dependencies: three external function imports, ELF dynamic loader metadata, multiple `JUMP_SLOT` relocations, and standard init/fini/GOT/PLT state.
- Integration role: fixture for testing multi-dylib dependency resolution, runpath handling, and symbol binding across dependent shared objects.
- Risks / study notes: this is the most dependency-rich ELF input here. The unresolved reference to `sayZ` with a declared `libZ.so` dependency is deliberate test material; consumers must not assume all referenced binaries are present in the manifest subset.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/Inputs/C/C_macho.yaml`
- Purpose: fat Mach-O dylib fixture analogous to `C_linux.yaml`, exporting `sayC` and importing from three sibling dylibs.
- Important contents: slices for x86_64, arm64, and arm64e; `LC_LOAD_DYLIB` entries for `@rpath/libA.dylib`, `@rpath/libB.dylib`, and `@rpath/libZ.dylib`; three `LC_RPATH` entries point to `@loader_path/../A`, `../B`, and `../Z`. Export trie exposes `_sayC`; symbol/string tables list `_sayA`, `_sayB`, `_sayZ` as undefined imports.
- Dependencies: multi-dylib Mach-O loader metadata, per-slice stub/auth-stub layouts with three imported functions, chained fixups, and code signatures on arm64-family slices.
- Integration role: deterministic multi-dependency Mach-O fixture for loader/linker tests involving rpaths, imported-symbol stubs, and slice-aware dylib handling.
- Risks / study notes: this fixture encodes platform-specific import mechanics very explicitly: indirect symbol tables map three imports, and arm64e uses authenticated GOT/stub forms. As with `C_linux.yaml`, the declared `libZ` dependency is visible but not provided in this subset, so analysis must stop at the manifest boundary.
