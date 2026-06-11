## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser_unittest.cc`
Purpose: executable spec for `ParseStdlibModule`/`ParsedModule`; this is the only visible evidence for the SQL stdlib doc parser contract.

Important symbols/configuration: local `Parse(std::string_view)` helper bridges test strings into `ParseStdlibModule(sql.data(), uint32_t(sql.size()))`. Tests cover `table_views`, `functions`, `macros`, `errors`, `exposed`, argument/column descriptions, scalar vs table functions, delegating functions, multiline comments, license-header exclusion, and parse-error recording.

Dependencies/integration: depends on `sql_module_doc_parser.h` and `gtest/gmock`. The parser is expected to understand Perfetto SQL extensions like `CREATE PERFETTO TABLE/VIEW/FUNCTION/MACRO`, `RETURNS TABLE(...)`, `DELEGATES TO`, and `Expr`.

Risks/study notes: tests imply name-based exposure rules (`_internal_*` => `exposed == false`) and that only contiguous `--` comments immediately associated with declarations become descriptions. There is no visible coverage for malformed-but-partially-valid modules, duplicate names, unusual SQL quoting, or ordering guarantees beyond append order.

## `sources/perfetto/src/trace_processor/util/sql_modules.h`
Purpose: small utility/header-only helpers for mapping filesystem-style SQL module paths into Perfetto include/package identifiers.

Important symbols/configuration: `NameToPackage` maps a name to a vector of `(package, module)` pairs. `RegisteredPackage` stores `modules` as `FlatHashMap<std::string, std::string_view>` and explicitly requires bodies to outlive all database connections. Helpers: `ReplaceSlashWithDot`, `GetIncludeKey`, `GetPackageName`, `IsPackagePrefixOf`.

Dependencies/integration: uses Perfetto base containers and string helpers. This likely sits between on-disk SQL module packaging and `INCLUDE PERFETTO MODULE` resolution.

Risks/study notes: `GetIncludeKey` strips everything after the last `.` and rewrites `/` to `.`, so filenames with multiple dots collapse to a single logical include key. `RegisteredPackage` is lifetime-sensitive because it stores `string_view`s, not owning strings.

## `sources/perfetto/src/trace_processor/util/streaming_line_reader.cc`
Purpose: implementation of a chunk-friendly line tokenizer for large streamed text inputs.

Important symbols/configuration: `BeginWrite` reserves writable space in `buf_`; `EndWrite` shrinks to actual write size, tokenizes complete newline-terminated lines, then erases consumed bytes while retaining any trailing partial line. `Tokenize` scans for `'\n'`, batches `base::StringView`s, and invokes `lines_callback_`.

Dependencies/integration: relies on `perfetto/base/logging.h` DCHECKs and `base::StringView`. Designed for streaming decompression pipelines.

Risks/study notes: only newline-terminated lines are emitted; a trailing unterminated fragment remains buffered forever unless more data arrives. `erase` on `std::vector<char>` is O(n), so repeated tiny writes with long carried-over tails can be costly.

## `sources/perfetto/src/trace_processor/util/streaming_line_reader.h`
Purpose: public API and behavioral contract for `StreamingLineReader`.

Important symbols/configuration: `LinesCallback` receives `std::vector<base::StringView>`. API supports whole-buffer `Tokenize`, or incremental `BeginWrite`/`EndWrite`. Header documents two intentional differences vs `base::StringSplitter`: empty lines are preserved, and the last line is ignored unless newline-terminated.

Dependencies/integration: meant for use with `ZipReader`/compressed inputs, but usable generally for chunked text parsing.

Risks/study notes: callback `StringView`s are ephemeral and only valid during the callback. There is no flush/finalize API for emitting a final unterminated line.

## `sources/perfetto/src/trace_processor/util/streaming_line_reader_unittest.cc`
Purpose: validates both whole-input and incremental line tokenization behavior.

Important symbols/configuration: `LineSink` converts callback `StringView`s into owned `std::string`s for assertions. Tests cover empty-line preservation, chunk-boundary recombination, oversized write reservations, and randomized chunking over a 10k-character corpus.

Dependencies/integration: uses `base::SprintfTrunc`, Windows `ssize_t` typedef include, and `ElementsAreArray` matchers.

Risks/study notes: randomized test forces final newline, so it does not exercise the documented “unterminated last line is not emitted” behavior. The tests assume callback order exactly matches input order.

## `sources/perfetto/src/trace_processor/util/symbolizer/BUILD.gn`
Purpose: build graph for native/breakpad/LLVM symbolization support and tests.

Important symbols/configuration: `perfetto_component("symbolizer")` collects common symbolizer sources. `symbolize_database` is gated by `enable_perfetto_trace_processor`. LLVM support is gated by `enable_perfetto_llvm_symbolizer`, dynamically pulls compiler/link flags via `tools/get_llvm_flags.py`, builds `llvm_symbolizer_wrapper` as a shared library, and exposes `llvm_symbolizer` plus C API headers.

Dependencies/integration: ties together trace-processor-facing symbolization, protobuf deps, and optional test data/library runtime dependencies.

Risks/study notes: LLVM mode hard-fails configure time if `llvm-config` is unavailable while enabled. The runtime design depends on loading `libllvm_symbolizer_wrapper.so`, so build/install layout matters.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.cc`
Purpose: parses Breakpad `.sym`/`.breakpad` text files into in-memory symbol, public symbol, file, and line-record tables.

Important symbols/configuration: `ParseFile` reads the whole file; `ParseFromString` validates the first `MODULE` record then walks lines and tries `FUNC`, `PUBLIC`, `FILE`, and unlabeled line records. Lookup APIs are `GetSymbol`, `GetPublicSymbol`, and `GetSourceLocation`, all using `std::upper_bound` over stored vectors.

Dependencies/integration: uses Perfetto file IO, `StringSplitter`, numeric conversion helpers, `DynamicStringWriter`, and `base::Status`. Consumed by `BreakpadSymbolizer`.

Risks/study notes: lookups assume records are appended in address order; the parser never sorts. `PUBLIC` range checking is heuristic (`+0xFFFF`) because breakpad public records lack sizes. Parsing is strict: any malformed recognized record aborts the whole file.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.h`
Purpose: declares the Breakpad parser and the parsed data model.

Important symbols/configuration: `Symbol`, `LineRecord`, and `RecordType { FUNC, PUBLIC }`. Public APIs expose parsing from file/string and address lookups. Test-only accessors expose raw symbol vectors.

Dependencies/integration: depends on `base::Status` and `base::StringView`; designed as a standalone parser reused by higher-level symbolizers.

Risks/study notes: ownership is simple but whole-file/in-memory. `file_path_` is immutable after construction. Comments document log-time lookup, but that only holds if `symbols_`, `public_symbols_`, and `line_records_` remain sorted by start address.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser_unittest.cc`
Purpose: contract tests for Breakpad parsing and lookup behavior.

Important symbols/configuration: covers empty files, missing files, `FUNC`/`PUBLIC` parsing, optional `m` flag, names with spaces, module-header enforcement, address range lookup, `FILE`/LINE source-location mapping, and malformed record failures.

Dependencies/integration: uses `TempFile` for file-path parsing and direct `ParseFromString` for deterministic fixtures.

Risks/study notes: tests strongly imply first-line `MODULE` is mandatory and any parse failure should leave lookups unusable. There is no visible test for out-of-order breakpad records, duplicate file IDs, or non-ASCII symbol/file names.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_symbolizer.cc`
Purpose: adapts `BreakpadParser` to the generic `Symbolizer` interface.

Important symbols/configuration: `MakeFilePath` computes `<symbol_dir>/<HEX_BUILD_ID>.breakpad` using OS-specific separators. `Symbolize` hex-encodes the raw build ID bytes with `base::ToHex`, short-circuits empty build IDs, records `SymbolPathAttempt`s, parses the breakpad file, then emits one `SymbolizedFrame` per requested address, optionally enriched with source file/line.

Dependencies/integration: depends on `BreakpadParser`, `Symbolizer` API, and `base::FileExists`. Used by `symbolize_database` and trace enrichment.

Risks/study notes: whole-file parse happens per `Symbolize` call; no cache is visible. Missing symbol data for a found file still yields a `frames` entry per address, but possibly empty function names. `file_path_for_testing_` bypasses build-ID-derived lookup entirely.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_symbolizer.h`
Purpose: declaration of the Breakpad-backed `Symbolizer`.

Important symbols/configuration: constructor takes a directory path, `Symbolize` overrides the base interface, and `SetBreakpadFileForTesting` injects a concrete file path.

Dependencies/integration: minimal wrapper around `symbolizer.h`; moveable but not explicitly copyable.

Risks/study notes: API docs require breakpad filenames to use uppercase hex module IDs plus `.breakpad`; correctness depends on callers providing build IDs in the raw-byte form expected by `base::ToHex`.

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_symbolizer_unittest.cc`
Purpose: validates Breakpad symbolizer path failure handling and frame/source-location output.

Important symbols/configuration: `NonExistentFile` checks failed-attempt reporting. Fixture files exercise function-only and file/line-enriched results. Tests assert address-wise output order and empty frames for unmapped PCs.

Dependencies/integration: uses `TempFile`, `WriteAll`, and the generic `Symbolizer::Environment`.

Risks/study notes: tests use `SetBreakpadFileForTesting`, so directory/path derivation logic is only indirectly covered. No test covers `PUBLIC` fallback in `BreakpadSymbolizer` even though parser support exists.

## `sources/perfetto/src/trace_processor/util/symbolizer/elf.h`
Purpose: portable minimal ELF ABI definitions used without depending on platform `<elf.h>`.

Important symbols/configuration: constant set for program headers, notes, build IDs, magic bytes, and `Elf32`/`Elf64` struct layouts. Helper templates `GetShdr` and `GetPhdr` perform pointer arithmetic into mmapped files.

Dependencies/integration: consumed by local symbolization/indexing code to inspect ELF binaries cross-platform.

Risks/study notes: this is hand-maintained ABI surface; any struct/layout mistake corrupts parsing. Helpers do no bounds checking themselves; callers must validate ranges.

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem.h`
Purpose: abstraction for recursive directory walking across POSIX and Windows.

Important symbols/configuration: `FileCallback` receives `(const char* path, size_t size)`. `WalkDirectories` accepts a vector of roots and returns `bool`.

Dependencies/integration: used by local binary indexing to scan symbol directories.

Risks/study notes: callback contract is size-based and path-string-based only; no error details beyond success/failure bool.

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem_posix.cc`
Purpose: POSIX implementation of recursive directory walking, with build-flag fallback.

Important symbols/configuration: under `PERFETTO_LOCAL_SYMBOLIZER`, uses `fts_open`/`fts_read` with `FTS_LOGICAL | FTS_NOCHDIR`; invokes callback for regular files (`FTS_F`). MSan unpoisoning is explicitly applied to `FTSENT` structures.

Dependencies/integration: depends on libc `fts`, `stat`, and Perfetto scoped-resource/file utils.

Risks/study notes: unavailable when local symbolizer support is off, in which case it silently returns `false`. Logical traversal follows symlinks, so recursion behavior depends on `fts` cycle handling.

## `sources/perfetto/src/trace_processor/util/symbolizer/filesystem_windows.cc`
Purpose: Windows directory walker for recursive file discovery.

Important symbols/configuration: uses `FindFirstFileA`/`FindNextFileA`, accumulates child directories, computes 64-bit file sizes with `ULARGE_INTEGER`, and recursively calls `WalkDirectories(sub_dirs, fn)`.

Dependencies/integration: Windows-only counterpart to the POSIX walker.

Risks/study notes: recursion ignores the return value of nested `WalkDirectories`; top-level always returns `true` once started. `FindClose(fh)` is called even if `fh == INVALID_HANDLE_VALUE`, which is questionable API usage.

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.cc`
Purpose: runtime loader and RAII wrapper for the optional LLVM symbolizer shared library C API.

Important symbols/configuration: `SymbolizationResultBatch` owns/free-callback-managed batch buffers and exposes `GetFramesForRequest` plus `GetErrors`. `LlvmSymbolizer` loads `libllvm_symbolizer_wrapper.so` via `dlopen`, resolves `Create/Destroy/Symbolize/Free` symbols, constructs the underlying symbolizer, and logs batch errors.

Dependencies/integration: depends on POSIX `dlopen`/`dlsym` and the C API header. This is the trace-processor side of the dynamic boundary.

Risks/study notes: deliberately avoids `dlclose`; library handles persist for process lifetime. Failure modes are mostly logged and converted into empty results rather than surfaced as rich statuses.

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.h`
Purpose: declarations for the LLVM dynamic-loader wrapper and batched result view.

Important symbols/configuration: `SymbolizationResultBatch` stores raw pointer/size views into a single flat C-allocated buffer, guarded by `ScopedResultHandle`. `LlvmSymbolizer` keeps a no-op `ScopedLibraryHandle`, a scoped underlying symbolizer, and function pointers to C API entry points.

Dependencies/integration: bridges C and C++ ownership conventions with `base::ScopedResource`.

Risks/study notes: callers must keep `SymbolizationResultBatch` alive while accessing returned frame/error pointers. The “no-op dlclose” policy intentionally leaks the shared object handle.

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_c_api.h`
Purpose: stable C ABI between Perfetto and the LLVM-backed wrapper shared library.

Important symbols/configuration: defines opaque `LlvmSymbolizer`, `SymbolizationRequest`, `LlvmSymbolizedFrame`, `SymbolizationResultRange`, `SymbolizationError`, and `BatchSymbolizationResult`. Exported functions are create/destroy/symbolize/free, all marked with default visibility.

Dependencies/integration: consumed by both `llvm_symbolizer.cc` and `llvm_symbolizer_wrapper.cc`; designed to flatten C++ LLVM results into a single buffer suitable for dynamic loading boundaries.

Risks/study notes: the buffer ownership model is subtle: `ranges` points to the base allocation and is the pointer passed to `free`. The comment says `binary_path_len` is future-facing; current implementation still assumes null-terminated paths.

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_unittest.cc`
Purpose: smoke/integration tests for the LLVM symbolizer wrapper when the feature flag is enabled.

Important symbols/configuration: `ConstructDestruct` checks library loading/symbol resolution. `Symbolize` uses fixed addresses against `test/data/test_symbolizer_binary` and expects one normal frame and two frames for an inlined callsite.

Dependencies/integration: gated by `PERFETTO_LLVM_SYMBOLIZER`; depends on test binary build stability and absolute source-path expectations.

Risks/study notes: addresses and file paths are brittle by design; recompiling test data requires fixture updates. This test exercises end-to-end dynamic loading and wrapper behavior, not just API shape.

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_wrapper.cc`
Purpose: actual LLVM-dependent implementation hidden behind the C ABI shared library.

Important symbols/configuration: `LlvmSymbolizerImpl` configures `llvm::symbolize::LLVMSymbolizer::Options` (`UseSymbolTable`, `Demangle`, linkage-name printing, absolute file paths, etc.). `Symbolize` performs a two-pass algorithm: first collect `DIInliningInfo`/errors and total required memory; then allocate one buffer and pack ranges, frames, errors, and strings contiguously.

Dependencies/integration: directly depends on LLVM DebugInfo/Object APIs and exports the C ABI functions declared in `llvm_symbolizer_c_api.h`.

Risks/study notes: memory layout correctness is critical because all result pointers alias one allocation. `binary_path_len` is ignored. `LlvmSymbolizer_Symbolize` assumes `sym` is valid and does no null guard.

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.cc`
Purpose: local native symbolization stack for ELF/Mach-O binaries, build-ID indexing/finding, JSON parsing of external `llvm-symbolizer`, and `Symbolizer` implementation.

Important symbols/configuration: major helpers include ELF/Mach-O build ID extraction, `BuildIdIndex`, hand-written minimal JSON parsing (`ParseJsonString/Number/Array/Object`), path search logic (`TryPath`, `FindBinaryInRoot`, `FindKernelBinary`), `LocalBinaryIndexer`, `LocalBinaryFinder`, `LLVMSymbolizerProcess`, and `LocalSymbolizer::Symbolize`. `MaybeLocalSymbolizer` selects “find” vs “index” mode by config.

Dependencies/integration: central integration point among `elf.h`, filesystem walkers, subprocess launching, trace mapping metadata, and external `llvm-symbolizer` JSON output.

Risks/study notes: this file carries the most behavioral risk. JSON parsing is intentionally tiny and non-general. Binary parsing trusts enough file structure to mmap and walk headers manually. Kernel/perf/libunwindstack load-bias correction is heuristic. Caching in `LocalBinaryFinder` is keyed only by absolute mapping path, not by build ID, so repeated lookups for the same path with different build IDs would reuse the first cached result.

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer.h`
Purpose: declarations for local symbol lookup/indexing, subprocess-based LLVM symbolization, and the local `Symbolizer` implementation.

Important symbols/configuration: `FoundBinary`, `BinaryType`, `BinaryPathError`, `BinaryPathAttempt`, `BinaryLookupResult`, abstract `BinaryFinder`, concrete `LocalBinaryIndexer`/`LocalBinaryFinder`, `LLVMSymbolizerProcess`, `LocalSymbolizer`, and `MaybeLocalSymbolizer`.

Dependencies/integration: this is the main internal API surface consumed by symbolization orchestration code.

Risks/study notes: `BinaryLookupResult::ok()` only indicates binary discovery, not frame symbolization success. The finder abstraction separates path resolution from actual symbolization, which is important when studying the higher-level database workflow.

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer_unittest.cc`
Purpose: tests local JSON parsing and binary discovery/indexing behaviors.

Important symbols/configuration: includes synthetic ELF generator `CreateElfWithBuildId`, JSON-line parser test, indexer tests over temporary directory trees, symlink traversal tests, and finder tests for absolute paths, `base.apk!` stripping, filename-only lookup, and `.build-id` layout lookup.

Dependencies/integration: built only where local symbolizer exists; uses `TmpDirTree`, platform symlink APIs, and `elf.h`.

Risks/study notes: tests validate discovery heuristics more than subprocess symbolization. There is no visible test for cache semantics, Mach-O handling, kernel symbol lookup, or malformed JSON beyond simple success paths.

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess.h`
Purpose: small cross-platform wrapper for spawning and communicating with a child process over stdin/stdout pipes.

Important symbols/configuration: constructor takes executable plus argument vector; APIs are `Write` and `Read`. POSIX stores `base::Pipe`s and `pid_t`; Windows stores raw handle pointers.

Dependencies/integration: used specifically by `LLVMSymbolizerProcess` to drive `llvm-symbolizer`.

Risks/study notes: interface is intentionally minimal; there is no explicit process status/query API, only fire-and-forget lifetime tied to object destruction.

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess_posix.cc`
Purpose: POSIX implementation of `Subprocess`.

Important symbols/configuration: creates blocking pipes, forks, dup2s stdin/stdout in the child, and `execvp`s the target. Destructor kills the child with `SIGKILL` and waits. `Write`/`Read` wrap `write`/`read` with `PERFETTO_EINTR`.

Dependencies/integration: relies on UNIX process semantics and Perfetto `Pipe`.

Risks/study notes: destructor always sends `SIGKILL`; there is no graceful shutdown. Child setup does not redirect stderr separately. Command arguments are passed as mutable `char*` pointers into owned `std::string`s.

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess_windows.cc`
Purpose: Windows implementation of `Subprocess`.

Important symbols/configuration: concatenates command line into a single string, creates inheritable stdin/stdout pipes, launches with `CreateProcessA`, closes child process/thread handles, and implements `WriteFile`/`ReadFile` wrappers.

Dependencies/integration: Windows-only backing for local symbolizer subprocess communication.

Risks/study notes: command-line construction is naive and does not quote/escape arguments robustly. Destructor closes pipe handles but does not explicitly terminate or wait for the child process.

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.cc`
Purpose: orchestrates symbolization over an entire loaded trace-processor database and formats user-facing summaries.

Important symbols/configuration: SQL queries `kQueryUnsymbolized` and `kQueryMappingsWithoutBuildId`; grouping type `UnsymbolizedMapping`; symbolizer factories for index/find modes; `SymbolizeDatabaseWithSymbolizer` which converts `SymbolizeResult` into serialized `TracePacket.module_symbols`; and summary-format helpers for successes, failures, skipped mappings, color hints, and kernel-specific advice.

Dependencies/integration: depends on `TraceProcessor` SQL API, protobuf writers, `BuildId`, local symbolizer, Breakpad symbolizer, and summary formatting for CLI/tooling.

Risks/study notes: symbolization happens per `(mapping_name, build_id, load_bias)` bucket and per configured symbolizer source. Failed-attempt merging is additive and can duplicate attempted paths across symbolizers. `SymbolizerError` is currently only used for “no paths configured”; deeper symbolizer failures are represented in result details instead of top-level hard failure.

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.h`
Purpose: public API for trace-wide native symbolization and reporting.

Important symbols/configuration: `SymbolizerConfig` partitions explicit search inputs into `index_symbol_paths`, `find_symbol_paths`, `symbol_files`, and `breakpad_paths`. Result types include `SuccessfulMapping`, `FailedMapping`, and `SymbolizerResult`, plus helper APIs `SymbolizeDatabase`, `FormatSymbolizationSummary`, `SymbolizeDatabaseAndLog`, and `GetPerfettoBinaryPath`.

Dependencies/integration: interface layer between enrichment/CLI code and lower-level symbolizers.

Risks/study notes: comments say `kSymbolizerNotAvailable` can mean llvm-symbolizer not found, but the visible implementation mainly uses it for missing configured paths; exact semantics depend on callers.

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolizer.cc`
Purpose: trivial out-of-line virtual destructor definition for `Symbolizer`.

Important symbols/configuration: only `Symbolizer::~Symbolizer() = default;`.

Dependencies/integration: required to anchor the polymorphic base class.

Risks/study notes: no behavioral content.

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolizer.h`
Purpose: common abstraction and data model for all symbolizers.

Important symbols/configuration: `SymbolizedFrame`, `SymbolPathError`, `SymbolPathAttempt`, `SymbolizeResult`, and abstract `Symbolizer` with nested `Environment { optional os_release }`. `Symbolize` returns one vector of frames per input address to support inlining stacks.

Dependencies/integration: implemented by local and breakpad symbolizers and consumed by database/enrichment layers.

Risks/study notes: `SymbolizeResult::ok()` only checks `frames.empty()`, so a symbolizer that returns address-count-sized but empty inner vectors still counts as “ok” to callers unless they inspect content.

## `sources/perfetto/src/trace_processor/util/tar_writer.cc`
Purpose: writes simple uncompressed POSIX ustar archives.

Important symbols/configuration: `TarWriter` can open by path or take ownership of an already-open `ScopedFile`. `AddFile` and `AddFileFromPath` write a 512-byte header plus content plus zero padding. Destructor always writes two zero blocks as end markers. `CreateAndWriteHeader` fills standard ustar fields and computes the checksum.

Dependencies/integration: uses Perfetto file utils/status macros and standard C formatting/time APIs.

Risks/study notes: archive finalization happens unconditionally in the destructor, so partially failed writers still append end markers. Filename validation is stricter than ustar allows because it rejects names longer than 99 chars instead of using the `prefix` field. File size formatting uses octal text sized for standard ustar limits.

## `sources/perfetto/src/trace_processor/util/tar_writer.h`
Purpose: declaration and format notes for the TAR writer.

Important symbols/configuration: documents deliberate choice of uncompressed POSIX ustar. Defines packed `TarHeader` layout with `static_assert(sizeof(TarHeader) == 512)`. Public methods are `AddFile` and `AddFileFromPath`.

Dependencies/integration: standalone utility for producing portable bundles/archives.

Risks/study notes: comments say “supports files up to ~8GB,” but actual limits depend on 11-digit octal size encoding and consumer compatibility. There is no explicit finalize/close API; destructor is part of the protocol.

## `sources/perfetto/src/trace_processor/util/tar_writer_unittest.cc`
Purpose: validates TAR structure, padding, binary content handling, filename limits, and destructor finalization.

Important symbols/configuration: custom test helpers parse raw TAR headers and walk archive structure. Tests cover empty archives, single/multiple files, file import by path, nonexistent input failure, large content, boundary filename lengths, null-byte-containing payloads, and expected padding.

Dependencies/integration: uses `TempFile`, `status_matchers`, standard file streams, and is disabled on Windows.

Risks/study notes: tests parse a simplified subset of ustar and do not validate header checksum or every metadata field. Windows coverage is explicitly absent.

## `sources/perfetto/src/trace_processor/util/trace_blob.cc`
Purpose: core storage/ownership implementation for `TraceBlob`, the owned byte-buffer type used by trace processor readers.

Important symbols/configuration: factory methods `Allocate`, `CopyFrom`, `TakeOwnership`, `FromMmap(base::ScopedMmap)`, and platform-gated `FromMmap(void*, size_t)`. Ownership modes are heap buffer vs null/mmapped. Destructor frees heap memory or resets the mmap handle. Move constructor/assignment transfer buffer state and clear the source.

Dependencies/integration: depends on `ScopedMmap`, platform mmap support, and `RefCounted`. This is low-level binary ingestion infrastructure.

Risks/study notes: move assignment manually destroys and placement-news the object, so invariant changes require care. `FromMmap(void*, size_t)` is unsupported off Unix-like platforms and will fatal.

## `sources/perfetto/src/trace_processor/util/trace_blob_view_reader.cc`
Purpose: buffered reader for slicing logical byte ranges across a queue of `TraceBlobView` chunks.

Important symbols/configuration: `PushBack` appends chunks with absolute offsets; `PopFrontUntil` discards or trims front entries up to a target file offset. `SliceOffImpl` implements both single-slice copying and multi-slice non-copying via a visitor, with a fast path for slices contained entirely in the first chunk. `SliceOff` returns an owning stitched `TraceBlobView` if needed; `MultiSliceOff` returns chunk views.

Dependencies/integration: depends on `TraceBlob`, `TraceBlobView`, `upper_bound`, and is used by parsers needing cross-chunk reads without flattening everything eagerly.

Risks/study notes: requesting unavailable data returns empty/`nullopt` rather than partial slices. Cross-chunk `SliceOff` allocates and copies, so callers sensitive to copying should prefer `MultiSliceOff` or iterator APIs.

## `sources/perfetto/src/trace_processor/util/trace_blob_view_reader.h`
Purpose: public API and iterator abstraction for chunked byte-range reading.

Important symbols/configuration: `Entry` tracks absolute offsets. Nested `Iterator` supports `MaybeAdvance`, `MaybeRead`, `MaybeFindAndRead`, dereference, truthiness, and current `file_offset()`. Reader exposes `PushBack`, `PopFrontUntil`, `PopFrontBytes`, `SliceOff`, `MultiSliceOff`, and offset/availability inspectors.

Dependencies/integration: uses `base::CircularQueue` and `TraceBlobView`. Designed to sit between chunked trace readers and parsers needing file-like offsets.

Risks/study notes: iterators are invalidated by front-pop operations. `GetIterator()` assumes `data_.begin()` is meaningful even for empty readers, so understanding empty-reader iterator semantics depends on `CircularQueue` behavior not shown here.

## `sources/perfetto/src/trace_processor/util/trace_blob_view_reader_unittest.cc`
Purpose: validates slicing, no-copy fast path, and front-pop behavior for `TraceBlobViewReader`.

Important symbols/configuration: helpers create deterministic byte patterns, slice them into fixed chunks, and compare returned views by content or pointer identity. Tests cover contiguous access at every offset, confirming reuse of original backing storage when possible, and buffer shrinking correctness.

Dependencies/integration: uses `TraceBlob`, `TraceBlobView`, and gMock custom matchers.

Risks/study notes: tests do not cover iterator APIs, `MultiSliceOff`, or unavailable-data cases. They mainly exercise single-threaded deterministic buffer usage.

## `sources/perfetto/src/trace_processor/util/trace_enrichment/BUILD.gn`
Purpose: build target definition for trace enrichment.

Important symbols/configuration: `source_set("trace_enrichment")` with two sources and deps on trace processor core plus `deobfuscator` and `symbolize_database`.

Dependencies/integration: this is a higher-level feature composition layer rather than a standalone subsystem.

Risks/study notes: no tests are listed in this build file for enrichment itself.

## `sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.cc`
Purpose: one-stop orchestration for trace enrichment: native symbolization plus Java deobfuscation.

Important symbols/configuration: discovery helpers collect candidate symbol binaries from mappings, system/home/AOSP/Gradle paths, and Gradle `mapping.txt` files. `EnrichTrace` builds a `profiling::SymbolizerConfig`, augments it from env/discovery unless disabled, runs `SymbolizeDatabase`, accumulates human-readable details, then loads explicit and auto-discovered ProGuard maps via `ReadProguardMapsToDeobfuscationPackets`.

Dependencies/integration: depends on trace processor SQL, file utils, symbolization subsystem, and deobfuscator APIs.

Risks/study notes: breakpad search paths are simply mirrored from native symbol paths. Error handling is asymmetric: explicit ProGuard map failures affect top-level status, but native symbolization failure only contributes detail text unless no data is produced at all. There is no deduplication of discovered paths/maps visible here.

## `sources/perfetto/src/trace_processor/util/trace_enrichment/trace_enrichment.h`
Purpose: public API for combined enrichment workflows.

Important symbols/configuration: `EnrichmentConfig` captures explicit symbol paths, explicit ProGuard maps, auto-discovery toggles, verbosity/color flags, and environment-like directories (`android_product_out`, `home_dir`, `working_dir`, `root_dir`). `EnrichmentResult` contains `details`, serialized native symbols, serialized deobfuscation data, and `HasData()`.

Dependencies/integration: intended as the user-facing layer over symbolization and deobfuscation.

Risks/study notes: enum includes statuses like `kPartialSuccess`, `kSymbolizerNotAvailable`, `kDeobfuscationFailed`, but the visible implementation only sets a subset of them.

## `sources/perfetto/src/trace_processor/util/trace_type.cc`
Purpose: heuristic trace-format detector for many ingestion paths.

Important symbols/configuration: magic constants for Fuchsia, perf, zip, gzip, ART, tar, simpleperf, protobuf packet tags, and helpers `MatchesMagic`, `IsProtoTraceWithSymbols`, `IsPprofProfile`, `IsCollapsedStackLine`, and `IsCollapsedStackFormat`. `GuessTraceType` orders checks carefully across binary magics, JSON/XML prefixes, systrace variants, protobuf-based formats, and Android dumpstate signatures. `TraceTypeToString` and `IsContainerTraceType` expose enum metadata.

Dependencies/integration: depends on protozero parsing, Android logcat detection, and perf-text detection. This is central routing logic before choosing importers/decompressors.

Risks/study notes: detection is heuristic and order-sensitive; false positives are possible for textual formats with overlapping prefixes. The collapsed-stack and pprof recognizers are intentionally shallow and may reject unusual-but-valid inputs.

## `sources/perfetto/src/trace_processor/util/trace_type.h`
Purpose: declaration of trace type enum and detection helpers.

Important symbols/configuration: `TraceType` enumerates container, proto, text, Android, ART, tar, and unknown formats. `kGuessTraceMaxLookahead` is 128 bytes. Public APIs are `GuessTraceType`, `TraceTypeToString`, and `IsContainerTraceType`.

Dependencies/integration: shared header for trace ingestion code to classify incoming data.

Risks/study notes: enum is not scoped, so names live directly in the namespace. Any new format requires synchronized updates to enum, string conversion, container classification, and detector ordering.
