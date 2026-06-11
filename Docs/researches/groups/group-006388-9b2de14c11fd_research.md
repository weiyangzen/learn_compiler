## `sources/llvm-project/llvm/lib/Support/LSP/Protocol.cpp`
- Purpose: central JSON serialization/deserialization layer for LLVM’s LSP types, plus URI/path conversion and text-document patch application.
- Important symbols: `mapOptOrNull()` treats missing and `null` as equivalent; `URIForFile::{fromURI,fromFile,scheme,registerSupportedScheme}`; many `fromJSON`/`toJSON` overloads; `TextDocumentContentChangeEvent::applyTo`; `adjustKindToCapability`.
- Dependencies/integration: built on `llvm::json`, `SourceMgr`, `MemoryBuffer`, `sys::path`, and `raw_ostream`; this is the glue between wire-format JSON-RPC payloads and in-memory LSP structs used by clients/servers.
- Risks/study notes: URI parsing is byte/percent based and platform-sensitive (`file`, `test`, Windows drive/UNC handling). Several enum decoders accept raw integers with minimal validation. `applyTo()` depends on `Range::getAsSMRange()` correctness, so malformed ranges fail patching rather than partially applying.

## `sources/llvm-project/llvm/lib/Support/LSP/Transport.cpp`
- Purpose: JSON-RPC/LSP transport over streams, including framing, parsing, dispatch, and reply/error encoding.
- Important symbols: `Reply` enforces single-send on request handlers; `MessageHandler::{onNotify,onCall,onReply}`; `JSONTransport::{notify,call,reply,run,sendMessage,handleMessage}`; `JSONTransportInputOverFile::{readStandardMessage,readDelimitedMessage}`.
- Dependencies/integration: depends on `llvm::json`, `LSPError`, `Logging`, and file-backed input/output streams; it sits directly between LSP protocol objects and byte streams.
- Risks/study notes: the `Reply` comment promises an automatic error reply if nothing is sent, but no destructor-based fallback is visible here. `handleMessage()` rejects malformed envelopes by returning `false`, which causes the main loop to stop quietly. Delimited input mode is test-oriented only.

## `sources/llvm-project/llvm/lib/Support/LineIterator.cpp`
- Purpose: implements line-wise iteration over `MemoryBuffer` / `MemoryBufferRef`, with optional blank-line and comment skipping.
- Important symbols: `isAtLineEnd()`, `skipIfAtLineEnd()`, `line_iterator::advance()`.
- Dependencies/integration: relies on `MemoryBuffer` null-termination and produces `StringRef` slices without copying; used by text parsers that want cheap line scanning.
- Risks/study notes: only `\n` and `\r\n` are treated as line endings. Comment stripping is based on the current cursor character, not whitespace-trimmed indentation, so indented comments are not special unless the caller preprocessed them.

## `sources/llvm-project/llvm/lib/Support/Locale.cpp`
- Purpose: tiny locale-facing wrapper layer over Unicode helpers.
- Important symbols: `sys::locale::columnWidth`, `sys::locale::isPrint`.
- Dependencies/integration: delegates directly to `sys::unicode::{columnWidthUTF8,isPrintable}`; keeps callers off the lower-level Unicode namespace.
- Risks/study notes: no locale-specific policy exists in this file; behavior is entirely determined by the Unicode helpers.

## `sources/llvm-project/llvm/lib/Support/LockFileManager.cpp`
- Purpose: interprocess file lock acquisition via lockfiles plus unique per-process files and cleanup-on-signal behavior.
- Important symbols: `readLockFile()`, `getHostID()`, `processStillExecuting()`, RAII helper `RemoveUniqueLockFileOnSignal`, `tryLock()`, `waitForUnlockFor()`, `unsafeUnlock()`.
- Dependencies/integration: uses `sys::fs`, `Process`, `Signals`, `ExponentialBackoff`, `MemoryBuffer`, and temporarily disables the IO sandbox. It is a compiler/tooling coordination primitive.
- Risks/study notes: liveness detection is strong only on Unix-like same-host cases; elsewhere stale locks are conservatively treated as live. Locking depends on filesystem link/remove semantics, so hostile or unusual filesystems can weaken guarantees.

## `sources/llvm-project/llvm/lib/Support/MD5.cpp`
- Purpose: portable incremental MD5 implementation with result formatting helpers.
- Important symbols: `MD5::body`, `update`, `final`, `result`, static `hash`, and `MD5Result::digest`.
- Dependencies/integration: uses LLVM endian writers and hex helpers; exposes both streaming and one-shot hashing for other support utilities.
- Risks/study notes: explicitly not cryptographically secure. `result()` preserves internal state by snapshotting/restoring, while `final()` consumes the current state. The implementation is heavily macro-driven and mirrors the RFC round structure closely.

## `sources/llvm-project/llvm/lib/Support/MSP430AttributeParser.cpp`
- Purpose: decodes MSP430 ELF compact attributes into human-readable descriptions.
- Important symbols: `DisplayRoutines`, `parseISA`, `parseCodeModel`, `parseDataModel`, `parseEnumSize`, `handler`.
- Dependencies/integration: extends the generic attribute parsing base via `parseStringAttribute`; used when dumping or inspecting MSP430 object metadata.
- Risks/study notes: only listed tags are handled; unknown tags leave `Handled = false`. Value decoding is table-driven, so out-of-range numeric values depend on base-class behavior.

## `sources/llvm-project/llvm/lib/Support/MSP430Attributes.cpp`
- Purpose: defines the static mapping from MSP430 attribute tag numbers to symbolic names.
- Important symbols: `TagData`, `MSP430AttributeTags`, `getMSP430AttributeTags()`.
- Dependencies/integration: consumed by attribute parsing/printing code.
- Risks/study notes: purely declarative; correctness depends on keeping numeric tags aligned with the public enum definitions.

## `sources/llvm-project/llvm/lib/Support/ManagedStatic.cpp`
- Purpose: lazy global singleton registration/destruction infrastructure, plus `llvm_shutdown()`.
- Important symbols: global `StaticList`, `getManagedStaticMutex()`, `ManagedStaticBase::{RegisterManagedStatic,destroy}`, `llvm_shutdown()`.
- Dependencies/integration: uses threading support and a recursive mutex; many LLVM global singletons depend on this for process-lifetime management.
- Risks/study notes: shutdown is only safe after all LLVM API use is done and without concurrent threads. Destruction order is reverse construction and asserted strictly.

## `sources/llvm-project/llvm/lib/Support/MathExtras.cpp`
- Purpose: out-of-line pieces of `MathExtras`, notably portable `huge_valf` and fast decimal digit counting.
- Important symbols: `huge_valf`, `NumDigitsBase10`, inner `ConstexprData`.
- Dependencies/integration: relies on `countl_zero` from the header and precomputed constexpr tables for branch-light digit counting.
- Risks/study notes: `NumDigitsBase10()` is optimized around bit-width to decimal-boundary mapping rather than repeated division. The MSVC path avoids warning-prone `HUGE_VALF` definitions.

## `sources/llvm-project/llvm/lib/Support/MemAlloc.cpp`
- Purpose: ABI-stable wrappers for aligned buffer allocation/deallocation.
- Important symbols: `allocate_buffer`, `deallocate_buffer`.
- Dependencies/integration: wraps global `operator new/delete` with feature-gated aligned/sized forms, keeping those details out of headers.
- Risks/study notes: callers must pass the matching `Size`/`Alignment` back to `deallocate_buffer()`. Allocation failure is fatal via `report_bad_alloc_error`.

## `sources/llvm-project/llvm/lib/Support/Memory.cpp`
- Purpose: dispatch point for platform-specific memory APIs plus debug-print helpers.
- Important symbols: included `Unix/Memory.inc` / `Windows/Memory.inc`; debug-only `operator<<` for `Memory::ProtectionFlags` and `MemoryBlock`.
- Dependencies/integration: the real implementation lives in platform `.inc` files; this file adds cross-platform debug formatting.
- Risks/study notes: formatting code is compiled only in `!NDEBUG`, so diagnostics differ between debug and release builds.

## `sources/llvm-project/llvm/lib/Support/MemoryBuffer.cpp`
- Purpose: core implementation of LLVM memory buffers from strings, files, mmaps, streams, writable buffers, and stdin.
- Important symbols: `MemoryBuffer::init`, `NamedBufferAlloc`, `MemoryBufferMem`, `MemoryBufferMMapFile`, `getFileAux`, `getOpenFileImpl`, `shouldUseMmap`, `getMemoryBufferForStream`, `WritableMemoryBuffer::{getNewUninitMemBuffer,getFile}`, `WriteThroughMemoryBuffer::{getFile,getFileSlice}`.
- Dependencies/integration: heavy user of `sys::fs`, `mapped_file_region`, sandbox checks, alignment utilities, and `MemoryBufferRef`; this is a foundational I/O abstraction used across LLVM parsers and loaders.
- Risks/study notes: mmap is deliberately avoided for volatile files or when null-termination cannot be trusted. Non-regular files fall back to full stream reads. Tail-allocated name storage requires custom `free()`-based deletion paths.

## `sources/llvm-project/llvm/lib/Support/MemoryBufferRef.cpp`
- Purpose: trivial adapter from owning `MemoryBuffer` to non-owning `MemoryBufferRef`.
- Important symbols: `MemoryBufferRef::MemoryBufferRef(const MemoryBuffer&)`.
- Dependencies/integration: snapshots `getBuffer()` and `getBufferIdentifier()` for cheap pass-by-value buffer references.
- Risks/study notes: lifetime is external; `MemoryBufferRef` does not extend ownership.

## `sources/llvm-project/llvm/lib/Support/ModRef.cpp`
- Purpose: human-readable printing for memory-effect and capture metadata types.
- Important symbols: `operator<<` for `ModRefInfo`, `MemoryEffects`, `CaptureComponents`, and `CaptureInfo`.
- Dependencies/integration: uses `interleaveComma` and string helpers; mainly supports diagnostics, debugging, and textual IR/property displays.
- Risks/study notes: output ordering for `MemoryEffects` follows `MemoryEffects::locations()`, so consumers comparing strings should not assume a different order.

## `sources/llvm-project/llvm/lib/Support/Mustache.cpp`
- Purpose: full Mustache-style template engine with tokenization, AST construction, rendering, partials, lambdas, indentation, and escaping.
- Important symbols: `Token`, `ASTNode`, `Parser`, `Template`, `MustacheOutputStream`, `EscapeStringStream`, `AddIndentationStringStream`, `tokenize()`, `findContext()`, `renderSectionLambdas()`.
- Dependencies/integration: built on `llvm::json`, arena allocation inside `MustacheContext`, `raw_ostream`, and debug tracing. This is a reusable text generation subsystem.
- Risks/study notes: default escaping is HTML entity escaping. Standalone-tag whitespace cleanup is heuristic/token-based. Lambda/partial lookup uses the first accessor component, so nested accessor behavior differs from plain context lookup.

## `sources/llvm-project/llvm/lib/Support/NativeFormatting.cpp`
- Purpose: low-level integer, hex, and floating-point formatting helpers for `raw_ostream`.
- Important symbols: `write_integer` overloads, `write_hex`, `write_double`, `isPrefixedHexStyle`, `getDefaultPrecision`.
- Dependencies/integration: uses lightweight buffer formatting plus `llvm::format`; this is lower-level than iostream formatting and tuned for LLVM output paths.
- Risks/study notes: integer formatting optionally inserts commas or zero padding. Hex output width is capped. Floating-point formatting contains platform-specific fixes for Windows `%e` behavior and negative zero handling.

## `sources/llvm-project/llvm/lib/Support/OptimizedStructLayout.cpp`
- Purpose: computes a compact field order/layout for structs with a fixed-prefix and flexible suffix.
- Important symbols: `performOptimizedStructLayout`, debug helper `checkValidLayout`, local `AlignmentQueue`, greedy `tryAddBestField`.
- Dependencies/integration: uses alignment math, sorting, and in-place field mutation through `OptimizedStructLayoutField`; intended for data layout optimization utilities.
- Risks/study notes: the file explicitly documents that the algorithm is heuristic, not globally optimal. It temporarily reuses `Field::Scratch` for original-order numbering and intrusive queue links, so callers must treat input as fully mutable during layout.

## `sources/llvm-project/llvm/lib/Support/OptionStrCmp.cpp`
- Purpose: comparison helpers for command-line option names and prefixes.
- Important symbols: `StrCmpOptionName`, `StrCmpOptionPrefixes`.
- Dependencies/integration: relies on `StringRef` case-insensitive comparison and `zip`; used where option tables need a stable ordering that treats prefixes specially.
- Risks/study notes: name ordering is almost case-insensitive lexicographic, except shorter prefix names sort after longer names that extend them. Prefix-array comparison only examines zipped pairs, so differing array lengths are not distinguished here.

## `sources/llvm-project/llvm/lib/Support/Optional.cpp`
- Purpose: stream formatting for `std::nullopt_t`.
- Important symbols: `operator<<(raw_ostream&, std::nullopt_t)`.
- Dependencies/integration: lets LLVM diagnostic streams print optionals consistently as `"None"`.
- Risks/study notes: minimal file; no logic beyond formatting convention.

## `sources/llvm-project/llvm/lib/Support/PGOOptions.cpp`
- Purpose: constructor logic and invariant enforcement for profile-guided optimization option bundles.
- Important symbols: `PGOOptions` constructor, copy/assignment/defaulted destructor.
- Dependencies/integration: used by compiler/optimizer configuration layers to carry PGO, CSPGO, and MemProf state coherently.
- Risks/study notes: invariants are enforced with `assert`, so invalid combinations are only caught in assertion-enabled builds. `DebugInfoForProfiling` is auto-enabled for `SampleUse` when pseudo probes are absent.

## `sources/llvm-project/llvm/lib/Support/Parallel.cpp`
- Purpose: thread-pool-backed parallel execution primitives, nested-task handling, jobserver integration, and `parallelFor`.
- Important symbols: global `parallel::strategy`, `ThreadPoolExecutor`, `TaskGroup`, `getDefaultExecutor()`, `parallelFor`, thread-local `threadIndex`.
- Dependencies/integration: depends on threading, `Jobserver`, `ManagedStatic` on Windows, and `Latch`; this is LLVM’s generic parallel work scheduler.
- Risks/study notes: work scheduling is LIFO, favoring locality over fairness. Nested `TaskGroup` destruction actively drains the queue to avoid deadlock. When threading is disabled or `ThreadsRequested == 1`, paths fall back to synchronous execution.

## `sources/llvm-project/llvm/lib/Support/Path.cpp`
- Purpose: broad OS-path and filesystem utility implementation, plus temp-file management and some file-content helpers.
- Important symbols: path iterators and decomposition helpers (`begin`, `rbegin`, `root_*`, `append`, `native`, `remove_dots`, `make_absolute`), unique/temp entity creation, `fs::{copy_file,md5_contents,readNativeFileToEOF}`, and `fs::TempFile`.
- Dependencies/integration: central dependency of `sys::fs` and `sys::path`, tied to `Process`, `Signals`, sandbox checks, and platform-specific `Unix/Path.inc` / `Windows/Path.inc`.
- Risks/study notes: path semantics are complex, especially for Windows drive/UNC rules and separator normalization. Many externally visible FS operations enforce sandbox checks, while temp-file creation deliberately bypasses the sandbox for internal outputs.

## `sources/llvm-project/llvm/lib/Support/PluginLoader.cpp`
- Purpose: implementation of the `-load` command-line option for permanently loading plugins.
- Important symbols: process-global `Plugins` store, `PluginLoader::operator=`, `getNumPlugins`, `getPlugin`.
- Dependencies/integration: uses `DynamicLibrary`, `SmartMutex`, and `errs()`; integrates with LLVM command-line parsing.
- Risks/study notes: loads are permanent and never unloaded. Errors are reported to stderr and ignored. `getPlugin()` returns a mutable reference after releasing the lock, so concurrent mutation of the plugin list would be unsafe.

## `sources/llvm-project/llvm/lib/Support/PrettyStackTrace.cpp`
- Purpose: thread-local pretty stack trace registration and crash/signal reporting.
- Important symbols: `PrettyStackTraceHead`, `ReverseStackTrace`, `PrintCurStackTrace`, `CrashHandler`, `EnablePrettyStackTrace`, `EnablePrettyStackTraceOnSigInfoForThisThread`, `SavePrettyStackState`, `RestorePrettyStackState`.
- Dependencies/integration: tied to signal handling, watchdogs, Apple crash-report integration, and `raw_ostream`; used widely to annotate crashes with logical stack context.
- Risks/study notes: functionality is compiled out when `ENABLE_BACKTRACES` is off. Entry destruction must be LIFO. Signal paths try hard to avoid allocation, but Apple crash-log accumulation can still spill beyond inline storage.

## `sources/llvm-project/llvm/lib/Support/Process.cpp`
- Purpose: OS-independent pieces of the process abstraction.
- Important symbols: `Process::FindInEnvPath` overloads, ANSI `colorcodes` table, `coreFilesPrevented`, `Process::Exit`.
- Dependencies/integration: relies on `path`, `fs`, env access, and `CrashRecoveryContext`; platform-specific behavior is in included `.inc` files.
- Risks/study notes: `FindInEnvPath` asserts the filename is not absolute and ignores empty path entries. `Exit()` routes through crash recovery when active, so it is not a plain `_Exit` wrapper.

## `sources/llvm-project/llvm/lib/Support/Program.cpp`
- Purpose: OS-independent wrappers for launching and waiting on subprocesses.
- Important symbols: internal `Execute` declaration, `ExecuteAndWait`, `ExecuteNoWait`, `commandLineFitsWithinSystemLimits`, `printArg`.
- Dependencies/integration: integrates with platform-specific `Unix/Program.inc` / `Windows/Program.inc`, `ProcessInfo`, redirection arrays, and affinity masks.
- Risks/study notes: `printArg()` is intentionally incomplete shell quoting, suitable for display/debug output rather than full shell reproduction. Redirection arrays are asserted to be size 0 or 3.

## `sources/llvm-project/llvm/lib/Support/ProgramStack.cpp`
- Purpose: stack utilities for querying the current stack pointer, choosing default stack size, and running work on a fresh stack.
- Important symbols: `getStackPointer`, `getDefaultStackSize`, `runOnNewStack`.
- Dependencies/integration: uses compiler builtins or platform intrinsics plus `llvm::thread`; supports crash recovery and deep-recursion use cases.
- Risks/study notes: `runOnNewStack()` achieves a fresh stack by spawning a thread, not by switching stacks in-place. Unix default stack size comes from `getrlimit(RLIMIT_STACK)`.

## `sources/llvm-project/llvm/lib/Support/RISCVAttributeParser.cpp`
- Purpose: decodes RISC-V ELF compact attributes into printable descriptions.
- Important symbols: `displayRoutines`, `atomicAbi`, `unalignedAccess`, `stackAlign`, `handler`.
- Dependencies/integration: extends generic ELF compact attribute parsing; uses ULEB128 decoding and base-class printer helpers.
- Risks/study notes: some attributes are rendered with raw numeric descriptions rather than mapped enums. Unknown tags are left unhandled for higher-level fallback.

## `sources/llvm-project/llvm/lib/Support/RISCVAttributes.cpp`
- Purpose: static mapping from RISC-V attribute tags to textual names.
- Important symbols: `tagData`, `RISCVAttributeTags`, `getRISCVAttributeTags()`.
- Dependencies/integration: shared by RISC-V attribute parsers/dumpers.
- Risks/study notes: declarative only; tag/name drift would break diagnostics rather than runtime behavior.

## `sources/llvm-project/llvm/lib/Support/RISCVISAUtils.cpp`
- Purpose: canonical ordering/comparison logic for RISC-V ISA extension names.
- Important symbols: `singleLetterExtensionRank`, `getExtensionRank`, `RISCVISAUtils::compareExtension`.
- Dependencies/integration: uses `RISCVISAUtils::AllStdExts` and simple string ranking; shared by TableGen and ISA info code.
- Risks/study notes: comparison intentionally ignores version numbers. The file documents incomplete category handling (`zxm` TODO), so canonicalization rules are not fully general yet.

## `sources/llvm-project/llvm/lib/Support/RWMutex.cpp`
- Purpose: configurable reader/writer mutex implementation with several platform/build fallbacks.
- Important symbols: `RWMutexImpl` ctor/dtor and shared/exclusive lock methods.
- Dependencies/integration: selected only when `LLVM_USE_RW_MUTEX_IMPL` is enabled; uses pthread rwlocks when available, otherwise falls back to `MutexImpl`.
- Risks/study notes: with threading disabled, all operations are no-ops. In the mutex fallback path, reader/writer distinction disappears completely, so code only gets mutual exclusion, not read concurrency.

## `sources/llvm-project/llvm/lib/Support/RandomNumberGenerator.cpp`
- Purpose: deterministic seeded RNG wrapper plus OS-backed random-byte acquisition.
- Important symbols: managed `cl::opt<uint64_t> Seed`, `initRandomSeedOptions`, `RandomNumberGenerator::{RandomNumberGenerator,operator()}`, `getRandomBytes`.
- Dependencies/integration: uses LLVM command-line/debug infrastructure, `ManagedStatic`, and platform entropy sources (`CryptGenRandom` or `/dev/urandom`).
- Risks/study notes: the class RNG is deterministic and explicitly not cryptographically secure; only `getRandomBytes()` targets OS entropy. Seeding mixes a global seed with caller salt via `std::seed_seq`, making runs reproducible when `-rng-seed` is fixed.
