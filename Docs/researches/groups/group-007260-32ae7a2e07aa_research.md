## `sources/llvm-project/llvm/unittests/Support/Path.cpp`
- Purpose: exhaustive unit coverage for `llvm::sys::path` and `llvm::sys::fs`, spanning path parsing, normalization, environment-derived directories, temp files, symlinks, directory iteration, file mapping, permissions, locking, and Windows long-path behavior.
- Important symbols/config: `ASSERT_NO_ERROR` / `ASSERT_ERROR` macros improve gtest diagnostics; `checkSeparators()` validates native separator normalization; `WithEnv` and `getEnvWin()` isolate env-var based path tests; `FileSystemTest` creates/removes a unique temp root per test.
- Dependencies: heavily exercises `llvm/Support/Path.h`, `FileSystem.h`, `FileUtilities.h`, `MemoryBuffer.h`, `raw_ostream.h`, plus platform APIs under `_WIN32` and `LLVM_ON_UNIX`.
- Integration role: this is effectively the behavioral contract for LLVM’s portability layer. It documents expected semantics for roots, iterators, temp directory selection, `real_path`, symlink handling, `mapped_file_region`, lock APIs, permission APIs, and path rewriting across OSes.
- Risks: several tests encode current/emergent behavior rather than abstract spec, e.g. reverse iteration results, trailing slash behavior, `remove_dots` quirks, Windows hard-link limitations, environment-sensitive temp/home/config resolution. These can break when implementation or host policy changes.
- Study notes: read by clusters: pure path decomposition first (`is_absolute`, iterators, roots), then env/home/config/temp, then filesystem fixture tests, then Windows-only long-path/UTF conversions. Comments explicitly flag compatibility hacks and VFS dependencies.

## `sources/llvm-project/llvm/unittests/Support/PerThreadBumpPtrAllocatorTest.cpp`
- Purpose: validates per-thread arena allocation semantics and parallel aggregation accounting for `PerThreadBumpPtrAllocator`.
- Important symbols/config: `PerThreadBumpPtrAllocator`, `parallel::TaskGroup`, `parallelFor`, `getBytesAllocated()`, `getTotalMemory()`, `getNumberOfAllocators()`.
- Dependencies: `llvm/Support/PerThreadBumpPtrAllocator.h`, `llvm/Support/Parallel.h`, gtest.
- Integration role: confirms allocator state survives move-construction and that parallel allocations are sharded per worker thread while global byte accounting remains correct.
- Risks: `Simple` spawns a task but never explicitly waits; correctness depends on `TaskGroup` destructor semantics. `ParallelAllocation` assumes allocator count matches `parallel::getThreadCount()`, so scheduler-policy changes could affect test expectations.
- Study notes: the tests focus on allocator metadata, not object lifetime/destruction; this allocator is intended for bump-only ownership patterns.

## `sources/llvm-project/llvm/unittests/Support/ProcessTest.cpp`
- Purpose: sanity tests for `llvm::sys::Process` primitives: PID lookup, RNG, environment-variable retrieval, and page-size querying.
- Important symbols/config: `Process::getProcessId()`, `Process::GetRandomNumber()`, `Process::GetEnv()`, `Process::getPageSize()`, `PageSizeTest` with `Triple`-based gating.
- Dependencies: `llvm/Support/Process.h`, `llvm/Support/Error.h`, `llvm/TargetParser/{Host,Triple}.h`, platform `getpid` or `GetCurrentProcessId`.
- Integration role: documents cross-platform process-service wrappers and constrains Linux/x86_64+aarch64 page-size reporting.
- Risks: environment tests are conditional on `HAVE_SETENV` / `_MSC_VER`; page-size expectations are intentionally narrow and skip unsupported targets rather than asserting generic behavior.
- Study notes: the `Triple` gate shows the test is validating known platform contracts, not a universal ABI assumption.

## `sources/llvm-project/llvm/unittests/Support/ProgramStackTest.cpp`
- Purpose: tests `runOnNewStack()` and `getStackPointer()` by verifying execution occurs on a materially different stack.
- Important symbols/config: guarded by `LLVM_ENABLE_THREADS`; helper `func` returns a stack pointer from the spawned execution context; `Process::getPageSizeEstimate()` is used as a minimum distance threshold.
- Dependencies: `llvm/Support/ProgramStack.h`, `llvm/Support/Process.h`, gtest.
- Integration role: protects LLVM code that needs alternate stacks or stack-probing behavior from regressions in the stack-switching abstraction.
- Risks: relies on thread-backed implementation when threading is enabled and only checks distance heuristically, not exact stack topology.
- Study notes: the void-return and value-return overloads are both covered, which is useful when tracing template/`function_ref` dispatch.

## `sources/llvm-project/llvm/unittests/Support/ProgramTest.cpp`
- Purpose: end-to-end tests for process launching APIs: `ExecuteAndWait`, `ExecuteNoWait`, `Wait`, detaching, redirection, environment passing, encoding-aware file writes, process statistics, file locking, and stacktrace-handler interaction.
- Important symbols/config: `ProgramEnvTest` snapshots current environment except `GTEST_*`; `TestMainArgv0` resolves the current executable; `ProgramTestStringArg1/2` are `cl::opt` flags used to validate argument round-tripping; platform `sleep_for()` abstraction supports timeout tests.
- Dependencies: `llvm/Support/Program.h`, `CommandLine.h`, `ConvertUTF.h`, `ExponentialBackoff.h`, `FileSystem.h`, `Path.h`, `Signals.h`, OS environment/console APIs.
- Integration role: this is the behavioral spec for LLVM subprocess management, including tricky Windows long-path launching, detached execution semantics, empty environments, timeout codes, and shared/exclusive file-lock behavior across parent/child processes.
- Risks: many tests are self-recursive subprocess tests keyed off environment variables, so failures can be noisy and host-policy dependent. Timing-sensitive loops (`sleep`, polling, backoff) may be flaky on slow CI. Some behavior is waived on MinGW due to DLL lookup via `PATH`.
- Study notes: the file is best read as scenarios: argv/env transport, wait semantics, detach semantics, timeout behavior, negative launch errors, file encoding, stats, then inter-process locks.

## `sources/llvm-project/llvm/unittests/Support/RISCVAttributeParserTest.cpp`
- Purpose: verifies parsing of a minimal RISC-V ELF attribute section and tag-name lookup.
- Important symbols/config: `RISCVAttributeSection::write()` manually emits a tiny attribute blob; `testAttribute()` parses with `RISCVAttributeParser`; `testTagString()` validates `ELFAttrs::attrTypeAsString` against `RISCVAttrs::getRISCVAttributeTags()`.
- Dependencies: `llvm/Support/RISCVAttributeParser.h`, `ARMBuildAttributes.h`, `ELFAttributes.h`, `raw_ostream`, gtest.
- Integration role: constrains ELF attribute decoding for RISC-V metadata such as `STACK_ALIGN` and `UNALIGNED_ACCESS`, which can matter for object-file interpretation and toolchain interoperability.
- Risks: the synthetic section is hard-coded to one short format (`length = 17`, little-endian); broader parser behavior is not exercised here.
- Study notes: useful as a minimal example of the on-disk attribute encoding LLVM expects.

## `sources/llvm-project/llvm/unittests/Support/RecyclerTest.cpp`
- Purpose: tests free-list reuse and move semantics for `llvm::Recycler`.
- Important symbols/config: `DecoratedMallocAllocator` counts deallocations; `Recycler<Object1, 8, 8>` demonstrates minimum slot-size requirements; `clear()` is expected to release cached nodes through the allocator.
- Dependencies: `llvm/Support/Recycler.h`, `AllocatorBase.h`, gtest.
- Integration role: validates that recycled allocations are reused rather than reallocated and that moved-from recyclers do not retain ownership.
- Risks: tests are allocator-centric and do not cover destructor behavior for non-trivial payload types; comments imply a size floor that clients must respect.
- Study notes: `Object1` vs `Object8` shows why explicit recycler size/alignment template arguments may be needed for tiny objects.

## `sources/llvm-project/llvm/unittests/Support/RegexTest.cpp`
- Purpose: broad functional coverage for LLVM’s regex wrapper: matching, capture groups, backreferences, substitution, literal detection, escaping, validation, move semantics, and edge cases involving NUL bytes and invalid patterns.
- Important symbols/config: `Regex::match`, `sub`, `isLiteralERE`, `escape`, `isValid`; tests store captures in `SmallVector<StringRef, N>`.
- Dependencies: `llvm/Support/Regex.h`, `SmallVector`, gtest.
- Integration role: defines user-visible regex semantics for LLVM utilities, including notable divergences from other engines such as “empty pattern matches nothing”.
- Risks: behavior depends on LLVM’s regex engine specifics, especially backreference syntax and replacement parsing; callers expecting PCRE-like behavior could be surprised.
- Study notes: substitution tests double as documentation for replacement escaping and error strings. The oss-fuzz regression test highlights parser hardening against malformed/NUL-containing inputs.

## `sources/llvm-project/llvm/unittests/Support/ReplaceFileTest.cpp`
- Purpose: tests replacement/rename behavior when destination files are already open or mapped, with emphasis on Windows rename fallback logic.
- Important symbols/config: local `CreateFileWithContent`, `ScopedFD`, `FDHasContent`, `FileHasContent`; tests call `fs::rename` and inspect old/new file visibility.
- Dependencies: `Errc.h`, `FileSystem.h`, `MemoryBuffer.h`, `Path.h`, `Process.h`, gtest.
- Integration role: documents LLVM’s expectation that replacing a file preserves old readable contents through existing descriptors while new opens see the replacement, and that Windows `.tmpN` rename staging must not clobber preexisting temp siblings.
- Risks: `ASSERT_NO_ERROR` here logs but does not immediately abort, unlike the stronger version in other files. Tests depend on host rename semantics and Windows mmap rename failure paths.
- Study notes: the `ExistingTemp` case is specifically about Windows implementation details, not generic POSIX rename behavior.

## `sources/llvm-project/llvm/unittests/Support/ReverseIterationTest.cpp`
- Purpose: validates the `ReverseIteration` helper’s interaction with `DenseMap`, especially the “reverse if key type is pointer-like” policy.
- Important symbols/config: `detail::IsPointerLike`, `shouldReverseIterate<T>()`, custom `DenseMapInfo<PtrLikeInt*>`.
- Dependencies: `llvm/Support/ReverseIteration.h`, `DenseMap`, `DenseMapInfo`, `STLExtras::zip`, gtest.
- Integration role: protects deterministic iteration order logic used when LLVM wants pointer-keyed maps to traverse in reverse insertion/storage order for stability/testing.
- Risks: tests depend on the currently observed `DenseMap` bucket iteration order (`IterKeys` arrays). Any internal hashing/layout change will require updating expectations even if public semantics are acceptable.
- Study notes: this is more about iteration-policy wiring than `DenseMap` correctness itself.

## `sources/llvm-project/llvm/unittests/Support/SHA256.cpp`
- Purpose: validates LLVM’s SHA-256 implementation against standard known-answer vectors, including the million-`'a'` style long-input case.
- Important symbols/config: local `toHex`, `TestSHA256Sum`, `SHA256::update`, `SHA256::final`.
- Dependencies: `llvm/Support/SHA256.h`, `ArrayRef`, gtest.
- Integration role: cryptographic regression coverage for hashing used in content-addressing, caches, or tooling integrity checks.
- Risks: only final digest results are tested; no chunk-boundary or incremental interleaving edge cases beyond repeated `update`.
- Study notes: the repeated-1000x update on a 1000-byte buffer is a compact stand-in for the standard 1,000,000-byte vector.

## `sources/llvm-project/llvm/unittests/Support/ScaledNumberTest.cpp`
- Purpose: extensive mathematical validation of `ScaledNumber` helpers and operators for 32-bit and 64-bit scaled unsigned representations.
- Important symbols/config: `ScaledPair` pretty-printer improves gtest diffs; helpers under test include `getRounded*`, `getAdjusted*`, `getProduct*`, `getQuotient*`, `getLg*`, `compare`, `matchScales`, `getSum*`, `getDifference*`; `MaxScale` saturation behavior is exercised.
- Dependencies: `llvm/Support/ScaledNumber.h`, `DataTypes.h`, gtest.
- Integration role: this file effectively specifies normalization, rounding, overflow handling, saturation, and arithmetic operator semantics for a numeric type that preserves magnitude using `(digits, scale)`.
- Risks: several tests encode knowledge of implementation strategy, especially 64-bit division comments and exact canonical forms. Refactors that preserve value semantics but change normalization may break tests.
- Study notes: read helpers first, then operator overload tests. The regression-style cases near `getDifference32` indicate prior bring-up bugs and are especially valuable.

## `sources/llvm-project/llvm/unittests/Support/ScopedPrinterTest.cpp`
- Purpose: verifies both text and JSON output of `ScopedPrinter`/`JSONScopedPrinter`, including indentation, scopes, enums/flags, numbers, strings, binary dumps, lists, and type-dispatch behavior.
- Important symbols/config: `ScopedPrinterTest` fixture shares one stream and offers `verifyScopedPrinter`, `verifyJSONScopedPrinter`, `verifyAll`; `DictScope`/`ListScope` RAII delimiters are central; `BitmaskEnum` exercises `printFlags` with scoped enums.
- Dependencies: `llvm/Support/ScopedPrinter.h`, `APSInt`, `BitmaskEnum`, `Format.h`, gtest.
- Integration role: this is the rendering contract for many LLVM dump/objdump-style tools that emit either human text or machine-consumable JSON from the same printer abstraction.
- Risks: output formatting is exact-string matched, so spacing, float formatting, key naming, and empty-scope behavior are highly coupled to implementation. `JSONScopedPrinter` asserts if nothing is emitted, hence the fixture’s `TearDown` workaround.
- Study notes: the paired expected text/JSON blocks are good reference material for downstream tooling that depends on output stability.

## `sources/llvm-project/llvm/unittests/Support/SignalsTest.cpp`
- Purpose: tests stack-trace output behavior around symbolizer-markup enable/disable paths.
- Important symbols/config: regex fragments `TAG_BEGIN`, `TAG_END`, `P_REGEX`, `I_REGEX`; active test uses `LLVM_DISABLE_SYMBOLIZATION=1` and asserts markup is absent from `PrintStackTrace` output.
- Dependencies: `llvm/Support/Signals.h`, `ScopeExit`, config macros controlling backtrace support, gmock regex matchers.
- Integration role: constrains environment-variable control of signal/stacktrace presentation without requiring a crash.
- Risks: the richer positive markup test is compiled out with `#if 0` because it depends on GNU build-id notes in the test binary. Coverage is therefore intentionally limited.
- Study notes: most interesting logic is in the preprocessor guards; the file documents where stacktrace-format tests are considered too toolchain-sensitive.

## `sources/llvm-project/llvm/unittests/Support/SipHashTest.cpp`
- Purpose: validates LLVM’s SipHash implementations against reference test vectors and checks stable wrapper APIs used by LLVM/ABI consumers.
- Important symbols/config: `getSipHash_2_4_64`, `getSipHash_2_4_128`, `getStableSipHash`, `getPointerAuthStableSipHash`; large embedded `ExpectedSipHash64/128` tables are lifted from the reference implementation.
- Dependencies: `llvm/Support/SipHash.h`, `ArrayRef`, gtest.
- Integration role: anchors both generic SipHash correctness and LLVM-specific “stable” hashes, including a 16-bit pointer-auth flavored variant with ABI-significant outputs.
- Risks: wrapper tests hard-code ABI-visible values, so any seed/algorithm change is intentionally breaking. The pointer-auth tests include edge cases that explicitly differ from naive truncation.
- Study notes: the stable-hash string literals are the high-signal part if you are tracking compatibility promises rather than the full cryptographic primitive.
