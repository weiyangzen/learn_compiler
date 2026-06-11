## `sources/llvm-project/llvm/unittests/Support/Casting.cpp`
- Purpose: exhaustive unit coverage for `llvm/Support/Casting.h` across raw pointers, refs, `const`, `std::unique_ptr`, optional/value-like wrappers, inferred upcasts, custom `CastInfo`, and debug-assert failure paths.
- Important symbols: custom test types `foo`/`bar`/`base`/`derived`; `isa_impl<foo, bar>` and fallback `isa_impl<foo, T>`; `simplify_type<foo>`; `CastInfo<T2,T1>`, `CastInfo<T3,T1*>`, `CastInfo<T4,T3>`; `ValueIsPresent<T3>` and pointer-wrapper specializations; predicate helpers `IsaPred`, `IsaAndPresentPred`; `unique_dyn_cast`; `DynCastTo`/`CastTo`/`CastIfPresentTo`.
- Dependencies/integration: pulls in `Casting.h`, `llvm/IR/User.h` for `Use` simplification checks, `Debug.h`/`raw_ostream.h` for `dbgs()`, and `gtest`; this is effectively the contract suite for LLVM RTTI/cast customization points.
- Risks/study notes: several tests intentionally rely on contrived cross-type `classof`/`isa_impl` behavior that production code should avoid; many checks are only active under `#ifndef NDEBUG`; inferred-upcast and smart-pointer behavior are important if changing `CastInfo`, `simplify_type`, or ownership-preserving cast overloads.

## `sources/llvm-project/llvm/unittests/Support/CheckedArithmeticTest.cpp`
- Purpose: validates overflow-checked arithmetic helpers for signed/unsigned add, multiply, and fused multiply-add.
- Important symbols: `checkedAdd`, `checkedMul`, `checkedMulAdd`, plus unsigned variants; coverage spans `int64_t`, `int16_t`, and `uint64_t`, with success represented as `std::optional<T>` and overflow as `std::nullopt`.
- Dependencies/integration: small gtest-only consumer of `llvm/Support/CheckedArithmetic.h`; acts as regression coverage for numeric helpers likely reused by parsers and size computations.
- Risks/study notes: tests focus on boundary overflow cases and a few happy paths, not exhaustive combinatorics; note the `CheckedAddSmall` success expectation uses `std::optional<int64_t>(11)` while calling `checkedAdd<int16_t>`, so template return-type expectations are worth checking if the API changes.

## `sources/llvm-project/llvm/unittests/Support/Chrono.cpp`
- Purpose: covers LLVM chrono utilities for `time_t`/`TimePoint` conversion and `formatv` formatting of time points and durations.
- Important symbols: `toTimeT`, `toTimePoint`, `TimePoint<>`, stream insertion for time points, `formatv` chrono format extensions `%L`/`%f`/`%N`, and duration formatting controls like `+`, `-`, `ms`, `us`, numeric grouping, width, and scientific notation.
- Dependencies/integration: depends on `llvm/Support/Chrono.h` and `FormatVariadic.h`; this is contract coverage for textual presentation and lossless precision handling around LLVM’s chrono wrappers.
- Risks/study notes: formatting tests assume exact string layouts and locale-insensitive behavior; conversion tests mostly use second-resolution round trips, so sub-second truncation semantics are only indirectly covered.

## `sources/llvm-project/llvm/unittests/Support/CommandLineInit/CMakeLists.txt`
- Purpose: defines a special test executable that avoids LLVM’s usual unittest `main()` because the standard `TestMain.cpp` pre-parses command-line options and would invalidate the test.
- Important configuration: manually creates `CommandLineInitTests` with `add_llvm_executable`, links only `llvm_gtest`, appends `Support` to `LLVM_LINK_COMPONENTS`, and suppresses variadic-macro warnings needed by gtest.
- Dependencies/integration: explicitly replaces `add_llvm_unittest()` behavior; output directory is forced to the config-specific binary dir, and the target is attached to the `UnitTests` suite.
- Risks/study notes: this file exists purely because parser initialization timing matters; reintroducing `gtest_main`/`TestMain.cpp` would silently defeat the test’s purpose.

## `sources/llvm-project/llvm/unittests/Support/CommandLineInit/CommandLineInitTest.cpp`
- Purpose: verifies preset `llvm::cl` options are registered before explicit parsing and before `getRegisteredOptions()` is queried.
- Important symbols: custom `main()` mirrors LLVM’s test main but omits `cl::ParseCommandLineOptions`; test checks presence of `"help"`, `"help-hidden"`, `"help-list"`, `"help-list-hidden"`, and `"version"` in `cl::getRegisteredOptions(cl::SubCommand::getTopLevel())`.
- Dependencies/integration: uses `llvm/Support/CommandLine.h`, gtest, and Windows-specific error-mode setup copied from LLVM test harness code.
- Risks/study notes: this test is initialization-order sensitive; any future change to lazy registration or preset-option naming will break it by design.

## `sources/llvm-project/llvm/unittests/Support/CommandLineTest.cpp`
- Purpose: broad integration suite for LLVM’s command-line library, covering option registration/mutation, categories, tokenization, aliases, subcommands, response/config files, formatting/help text, callbacks, grouping/prefix semantics, error reporting, reset/default behavior, and platform-specific limits.
- Important symbols/configuration: helper RAII types `TempEnvVar`, `StackOption`, `StackSubCommand`; tokenizer harness `testCommandLineTokenizer`; `ExpansionContext` for response/config expansion; `interceptStdout`/`OutputRedirector` for help-print validation; extensive use of `cl::ResetCommandLineParser()` and `cl::ResetAllOptionOccurrences()` to isolate global parser state.
- Dependencies/integration: pulls many Support facilities (`VFS`, temp files/dirs, `InitLLVM`, `Program`, `Path`, `MemoryBuffer`, `Triple`, `Host`) plus gmock/gtest; this file is the primary behavioral spec for `llvm::cl`.
- Risks/study notes: parser state is global and mutable, so tests show the required reset discipline; many branches are OS-specific (`_WIN32`, `HAVE_UNISTD_H`), and output-string assertions make help/error formatting changes high-risk.

## `sources/llvm-project/llvm/unittests/Support/CompressionTest.cpp`
- Purpose: validates zlib and zstd compression/decompression helpers, including dispatch through the generic debug-compression API.
- Important symbols: `zlib::compress`/`decompress`, `zstd::compress`/`decompress`, `compression::decompress(DebugCompressionType::Zlib|Zstd, ...)`; tests cover empty input, text, binary payloads, multiple compression levels, and wrong expected-output-size errors.
- Dependencies/integration: gated by `LLVM_ENABLE_ZLIB` and `LLVM_ENABLE_ZSTD`; uses `arrayRefFromStringRef`, `toStringRef`, and LLVM `Error` stringification.
- Risks/study notes: compiled coverage depends on build flags; error-message expectations are backend-specific strings, so library upgrade or wrapper changes may need test updates.

## `sources/llvm-project/llvm/unittests/Support/ConvertEBCDICTest.cpp`
- Purpose: checks bidirectional conversion between UTF-8/ASCII-like source strings and EBCDIC code page 1047.
- Important symbols: `ConverterEBCDIC::convertToEBCDIC` and `convertToUTF8`; test vectors include basic ASCII, full alphabet, selected accented Latin characters, and an unrepresentable Cyrillic example that must return `std::errc::illegal_byte_sequence`.
- Dependencies/integration: uses `SmallString` and gtest; functions under test likely back z/OS or mainframe-target text handling in Support.
- Risks/study notes: coverage is table-driven but narrow; failure behavior is only asserted for a single unsupported character class, so mapping-table changes need careful compatibility review.

## `sources/llvm-project/llvm/unittests/Support/ConvertUTFTest.cpp`
- Purpose: large conformance/regression suite for Unicode conversion helpers, including BOM-aware UTF-16/32 to UTF-8 wrappers, UTF-8 to UTF-16/wide conversions, and low-level lenient UTF-8 decoding semantics.
- Important symbols: `convertUTF16ToUTF8String`, `convertUTF32ToUTF8String`, `convertUTF8ToUTF16String`, `ConvertUTF8toWide`, `convertWideToUTF8`, `hasUTF16ByteOrderMark`; helper paths call `ConvertUTF8toUTF32` and `ConvertUTF8toUTF32Partial` with `lenientConversion`, then compare scalar sequences and `ConversionResult`.
- Dependencies/integration: depends on `llvm/Support/ConvertUTF.h`, `ArrayRef`, and gtest; this functions as executable documentation for malformed-sequence recovery and replacement-character behavior.
- Risks/study notes: the lenient UTF-8 section is huge and intentionally exacting about maximal subpart handling, overlong encodings, surrogates, noncharacters, and partial-input exhaustion; changes here can affect diagnostics, source decoding, and parser robustness across LLVM.

## `sources/llvm-project/llvm/unittests/Support/CrashRecoveryTest.cpp`
- Purpose: verifies `CrashRecoveryContext` behavior for traps, null dereferences, cleanup execution, signal-handler integration, stack dumping, and subprocess exit-code handling.
- Important symbols: `CrashRecoveryContext::Enable/Disable`, `RunSafely`, `CrashRecoveryContextCleanup`, `DumpStackAndCleanupOnFailure`, `RetCode`, `PrintStackTrace`, `RemoveFileOnSignal`, `AddSignalHandler`; platform-specific tests cover Windows exceptions/abort and Unix signal rethrow semantics.
- Dependencies/integration: uses command-line plumbing to find the test executable for subprocess reentry, plus filesystem/program/signal support and target triple helpers.
- Risks/study notes: several tests are inherently platform- and environment-sensitive; Unix return-code testing mutates environment variables and depends on subprocess signal propagation, while Windows paths depend on SEH/CRT behavior.

## `sources/llvm-project/llvm/unittests/Support/DJBTest.cpp`
- Purpose: validates `djbHash` and `caseFoldingDjbHash`, especially Unicode-aware case folding.
- Important symbols: fixed expected hashes for lower-case ASCII inputs, pairwise equality tests for case-fold-equivalent strings across ASCII, Latin extended, Cyrillic, Kelvin sign, Glagolitic, fullwidth Latin, and Old Hungarian.
- Dependencies/integration: depends on `llvm/Support/DJB.h` and `Twine`/`StringLiteral` support; likely guards symbol-table or identifier hashing behavior.
- Risks/study notes: tests lock in exact hash outputs, so any change to the hashing or Unicode folding table is an ABI/behavior break for persisted or cross-process hash users.

## `sources/llvm-project/llvm/unittests/Support/DataExtractorTest.cpp`
- Purpose: comprehensive validation of `DataExtractor` for endian-aware integer reads, signed/unsigned extraction, strings, LEB128, cursor-based error propagation, fixed-length strings, byte slices, skipping, EOF, and size reporting.
- Important symbols: `getU8/U16/U24/U32/U64`, `getUnsigned`, `getSigned`, `getCStr`, `getCStrRef`, `getFixedLengthString`, `getBytes`, `getULEB128`, `getSLEB128`, `skip`, `eof`, and `DataExtractor::Cursor` with `tell`, `seek`, `takeError`; death tests assert ABI-breaking debug checks on unchecked cursors.
- Dependencies/integration: uses `llvm/Support/DataExtractor.h` and LLVM testing error matchers; this is a core binary-parsing contract suite.
- Risks/study notes: cursor semantics are deliberately strict: failed reads must not advance offsets, and errors persist until consumed; malformed-LEB128 error text and cursor-destruction assertions are high-signal behaviors for downstream binary parsers.

## `sources/llvm-project/llvm/unittests/Support/DebugCounterTest.cpp`
- Purpose: tests debug-counter parsing and execution gating in non-`NDEBUG` builds.
- Important symbols: `DEBUG_COUNTER`, `DebugCounter::instance()`, `push_back("test-counter=...")`, `shouldExecute`, `print`, `resetAllCounters`, and `getCounterState`.
- Dependencies/integration: depends on `llvm/Support/DebugCounter.h`; this is developer-instrumentation coverage, not runtime production behavior.
- Risks/study notes: completely compiled out in release builds; string grammar for counter ranges is part of the public debugging UX and is effectively specified here.

## `sources/llvm-project/llvm/unittests/Support/DebugLogTest.cpp`
- Purpose: validates `DebugLog` streaming/macros, debug-type filtering, levels, prefixing, and `NDEBUG` compilation behavior.
- Important symbols: `LDGB_STREAM_LEVEL_AND_TYPE`, `LDBG_STREAM_LEVEL_TYPE_FILE_AND_LINE`, `llvm::impl::raw_ldbg_ostream`, and macro families `LDBG` / `LDBG_OS`; tests also exercise `setCurrentDebugTypes`, `setCurrentDebugType`, and `llvm::DebugFlag`.
- Dependencies/integration: relies on `DebugLog.h`, `raw_ostream`, `Sequence`, gmock/gtest; this complements `Debug.h` with richer formatted logging.
- Risks/study notes: output format includes type/file/line/level prefixes and is asserted exactly; macro expansion tests also protect against dangling-`else` and eager side effects when logging is disabled.

## `sources/llvm-project/llvm/unittests/Support/DebugTest.cpp`
- Purpose: basic regression coverage for classic `DEBUG_WITH_TYPE` filtering and block macro behavior.
- Important symbols: `llvm::DebugFlag`, `setCurrentDebugTypes`, `setCurrentDebugType`, `DEBUG_WITH_TYPE`, `isCurrentDebugType`; one test ensures comma-containing code blocks/macros remain syntactically safe.
- Dependencies/integration: depends on `Debug.h`, `MapVector`, and `raw_ostream`; this is the lower-level counterpart to `DebugLogTest.cpp`.
- Risks/study notes: non-`NDEBUG` only; level semantics such as `"A:"` meaning “all other types enabled” are subtle and captured here.

## `sources/llvm-project/llvm/unittests/Support/DivisionByConstantTest.cpp`
- Purpose: brute-force correctness tests for LLVM’s magic-number division synthesis for signed and unsigned constant divisors.
- Important symbols: helper evaluators `MULHS`, `MULHU`, `SignedDivideUsingMagic`, `UnsignedDivideUsingMagic`, and exhaustive `EnumerateAPInts`; core APIs under test are `SignedDivisionByConstantInfo::get` and `UnsignedDivisionByConstantInfo::get`.
- Dependencies/integration: uses `APInt` for arbitrary-width arithmetic and compares synthesized quotients against native `sdiv`/`udiv`; this is directly relevant to codegen/legalization correctness.
- Risks/study notes: test space is intentionally capped (`Bits <= 12` signed, `<= 10` unsigned) for runtime; the unsigned path explicitly exercises pre/post shifts, add/NPQ fixups, leading-zero optimization, and even-divisor optimization flags.

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/CMakeLists.txt`
- Purpose: builds the dynamic-library test matrix: one static support lib, one unittest executable, and two loadable modules (`PipSqueak`, `SecondLib`).
- Important configuration: `DynamicLibraryLib` contains `ExportedFuncs.cpp`; `DynamicLibraryTests` may use `EXPORT_SYMBOLS` except on AIX; `dynlib_add_module()` builds `MODULE` targets with empty prefix and `LLVM_PLUGIN_EXT` suffix; Linux explicitly removes `-Wl,-z,nodelete` because unload behavior is under test.
- Dependencies/integration: links Support, optionally forces allocator linkage under `LLVM_INTEGRATED_CRT_ALLOC`, and arranges output directories so symbol-extraction logic sees all artifacts together.
- Risks/study notes: this setup is platform-sensitive by design; symbol export, unloadability, and allocator interposition are all build-system behaviors being tested as much as runtime APIs.

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/DynamicLibraryTest.cpp`
- Purpose: tests dynamic loading, symbol lookup ordering, process-vs-library symbol resolution, and explicit `AddSymbol` overrides.
- Important symbols: `DynamicLibrary::getPermanentLibrary`, `getAddressOfSymbol`, `SearchForAddressOfSymbol`, `DynamicLibrary::SearchOrder`, `DynamicLibrary::AddSymbol`; helpers `LibPath`, `FuncPtr`, and `PtrFunc` bridge plugin paths and `void*` symbol addresses.
- Dependencies/integration: depends on generated plugins from sibling CMake, `PipSqueak.h`, filesystem/path helpers, and gtest; skipped for HWASan builds and limited to platforms with `_WIN32` or `dlopen`.
- Risks/study notes: behavior depends on loader semantics and symbol interposition rules; tests intentionally distinguish process symbol `TestA` from plugin `TestA`, so changes to export visibility or search defaults will surface here.

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/ExportedFuncs.cpp`
- Purpose: shared definition of exported test symbol `TestA`, reused in both the main process library and plugin builds.
- Important symbols: `extern "C" PIPSQUEAK_EXPORT const char *TestA()`, with return value controlled by `PIPSQUEAK_TESTA_RETURN`.
- Dependencies/integration: includes `PipSqueak.h`; included normally into `DynamicLibraryLib` and textually included into `PipSqueak.cpp` after redefining the return macro to differentiate process vs plugin symbol bodies.
- Risks/study notes: the `#include "ExportedFuncs.cpp"` pattern is deliberate test scaffolding; editing it like a normal TU can accidentally break the dual-definition strategy.

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.cpp`
- Purpose: implements plugin-side exported behaviors used to test constructor/destructor order and symbol override semantics.
- Important symbols: `Global` and `Local` static objects mutate external `std::string`/`std::vector<std::string>` state through `SetStrings` and `TestOrder`; `PIPSQUEAK_TESTA_RETURN` is set to `"LibCall"` before reusing `ExportedFuncs.cpp`.
- Dependencies/integration: relies on `PipSqueak.h` and module loading from `DynamicLibraryTest.cpp`; static object lifetime is central to unload/shutdown behavior.
- Risks/study notes: the file intentionally uses global/static lifetime side effects, so it is sensitive to platform loader unload rules and to the Linux `nodelete` linker flag disabled in CMake.

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.h`
- Purpose: shared ABI header for the dynamic-library tests.
- Important symbols/configuration: platform-specific `PIPSQUEAK_EXPORT` macro (`__declspec(dllexport)` on Windows/Cygwin, default visibility on z/OS MVS, empty elsewhere) and `extern "C" PIPSQUEAK_EXPORT const char *TestA();`.
- Dependencies/integration: wraps `<string>` with MSVC warning suppression; consumed by both executable and module sources to keep symbol signatures/export attributes identical.
- Risks/study notes: export decoration is part of what the tests are exercising; incorrect visibility here will show up as runtime symbol lookup failures rather than compile errors.

## `sources/llvm-project/llvm/unittests/Support/ELFAttributeParserTest.cpp`
- Purpose: negative-path tests for ELF compact attribute-section parsing.
- Important symbols: local `AttributeHeaderParser` subclass of `ELFCompactAttrParser` that marks all attribute payload tags as handled, letting tests focus on common section/header parsing; `testParseError` asserts exact `Error` strings.
- Dependencies/integration: uses `ELFAttrParserCompact.h`, `ELFAttributes.h`, and little-endian byte arrays; this is parser-front-end validation for ELF attribute metadata.
- Risks/study notes: only error paths are covered here; exact offsets in error messages are part of the expected UX and useful when modifying section-layout parsing.

## `sources/llvm-project/llvm/unittests/Support/EndianStreamTest.cpp`
- Purpose: validates `support::endian::Writer` stream serialization for integral, floating-point, array, and vector payloads in both endiannesses.
- Important symbols: `endian::Writer`, `raw_svector_ostream`, and `write()` overloads for scalars and container-like inputs.
- Dependencies/integration: depends on `EndianStream.h`, `SmallString`, and `DataTypes`; this is serialization-side coverage complementary to raw endian helpers.
- Risks/study notes: tests assert exact byte layouts for signed ints and IEEE floats/doubles, so portability assumes stable binary representation on supported targets.

## `sources/llvm-project/llvm/unittests/Support/EndianTest.cpp`
- Purpose: tests low-level endian read/write helpers, including unaligned accesses, bit-aligned extraction/insertion, pointer-advancing writes, and packed endian wrapper types.
- Important symbols: `endian::read`, `write`, `writeNext`, `readAtBitAlignment`, `writeAtBitAlignment`, and packed wrappers like `big32_t`, `little32_t`, `little_t<Test>`, `big_t<Test>`.
- Dependencies/integration: uses `Endian.h` and `DataTypes`; this is foundational binary-layout coverage for code that decodes object files and debug info.
- Risks/study notes: many cases are crafted around shift-overflow and sign-extension edge conditions; the tests intentionally exercise unaligned and bit-offset operations that are easy to break with “cleanup” refactors.

## `sources/llvm-project/llvm/unittests/Support/ErrnoTest.cpp`
- Purpose: verifies `RetryAfterSignal` retries only on `EINTR` and preserves other failure behavior.
- Important symbols: `RetryAfterSignal` with both sentinel-based integral returns and pointer returns; tests confirm argument forwarding, retry count, and `errno` preservation.
- Dependencies/integration: small gtest check against `llvm/Support/Errno.h`; relevant to wrappers around syscalls and libc calls elsewhere in Support.
- Risks/study notes: behavior hinges on ambient `errno`, so callers must still reason about side effects around lambdas/functions passed into the retry wrapper.
