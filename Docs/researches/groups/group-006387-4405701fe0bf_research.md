## `sources/llvm-project/llvm/lib/Support/ELFAttrParserExtended.cpp`
- Purpose/integration: parses LLVM’s “extended build attributes” ELF subsection format into `SubSectionVec` and optionally emits a structured dump through `ScopedPrinter`; this is a support-side reader, not a generic ELF attribute parser.
- Key symbols/deps/risks/study notes: `ELFExtendedAttrParser::parse()` drives `DataExtractor`/`Cursor` over versioned records, validates format/version, subsection length, optionality/type bytes, and decodes tag/value pairs as ULEB128 or NTBS; `getAttributeValue/String(BuildAttrSubsectionName, Tag)` and `getTagName()` are lookup helpers over parsed state, while the tag-only overloads intentionally `assert(0)` to force subsection-qualified access. Main risk is correctness around offset math and loop bounds (`BytesAllButAttributes`, subsection end calculation); malformed input returns `createStringError`, but duplicate tags/subsections resolve by first match and unknown tags print numerically.

## `sources/llvm-project/llvm/lib/Support/ELFAttributes.cpp`
- Purpose/integration: string↔numeric conversion helpers for ELF attribute tags, shared by architecture-specific attribute tables.
- Key symbols/deps/risks/study notes: `attrTypeAsString()` scans a `TagNameMap` and optionally strips the `"Tag_"` prefix; `attrTypeFromString()` accepts either prefixed or unprefixed names and returns `std::optional<unsigned>`. Behavior depends entirely on linear `find_if` over supplied tables, so duplicate tag names or nonstandard prefixes would be ambiguous; empty `StringRef`/`nullopt` are the “not found” contract.

## `sources/llvm-project/llvm/lib/Support/Errno.cpp`
- Purpose/integration: wraps platform-specific `strerror` APIs behind `llvm::sys::StrError()` for consistent error-string production.
- Key symbols/deps/risks/study notes: `StrError()` delegates to `errno`; `StrError(int)` selects `strerror_r`, Windows `strerror_s`, or plain `strerror` based on config macros from `llvm/Config/config.h`. Risk is platform macro complexity: glibc’s GNU `strerror_r` has a different return convention, and the fallback path is inherently thread-unsafe.

## `sources/llvm-project/llvm/lib/Support/Error.cpp`
- Purpose/integration: core implementation for LLVM’s `Error`/`Expected` ecosystem, including conversion, logging, fatal bridging, and C API shims.
- Key symbols/deps/risks/study notes: defines `ErrorErrorCategory`, out-of-line RTTI anchors/IDs, `logAllUnhandledErrors()`, `toString()`, `errorCodeToError()`, `errorToErrorCode()`, `StringError`, fatal wrappers, and `LLVM*` C bindings such as `LLVMGetErrorMessage`; `errorToErrorCode()` escalates `inconvertibleErrorCode()` to `report_fatal_error`. Study the ownership model: errors are meant to be consumed exactly once, and ABI-facing helpers allocate raw `char[]` messages that callers must free via `LLVMDisposeErrorMessage()`.

## `sources/llvm-project/llvm/lib/Support/ErrorHandling.cpp`
- Purpose/integration: process-level fatal/OOM reporting infrastructure, callback registration, `llvm_unreachable`, and Windows error-code mapping.
- Key symbols/deps/risks/study notes: global fatal and bad-alloc handlers are protected by optional mutexes under `LLVM_ENABLE_THREADS`; `report_fatal_error()` snapshots the handler without holding the lock, writes directly to fd `2` via `write_retry()`, runs interrupt handlers, then aborts or exits. Windows-only `mapLastWindowsError()`/`mapWindowsError()` translate Win32 and Winsock codes into `llvm::errc`; main risks are async-safety/minimal-allocation constraints in fatal paths and platform-specific behavior under exceptions vs no-exceptions.

## `sources/llvm-project/llvm/lib/Support/ExponentialBackoff.cpp`
- Purpose/integration: implements jittered exponential retry sleeping for clients that poll/retry until a deadline.
- Key symbols/deps/risks/study notes: `waitForNextAttempt()` computes `CurMaxWait = min(MinWait * CurrentMultiplier, MaxWait)`, samples a uniform delay from `[MinWait, CurMaxWait]`, caps by `EndTime - Now`, doubles `CurrentMultiplier` until saturated, then sleeps. The randomness comes directly from `std::random_device`; behavior depends on duration `.count()` units and assumes `MinWait <= MaxWait`.

## `sources/llvm-project/llvm/lib/Support/ExtensibleRTTI.cpp`
- Purpose/integration: out-of-line anchor/ID definitions for LLVM’s extensible RTTI root type.
- Key symbols/deps/risks/study notes: only `RTTIRoot::anchor()` and static `RTTIRoot::ID` live here, ensuring one vtable/type-id definition point. No logic risk; it is ABI/linkage scaffolding.

## `sources/llvm-project/llvm/lib/Support/FileCollector.cpp`
- Purpose/integration: records files/directories touched through a VFS and can materialize a copied tree plus YAML VFS overlay, used by tooling that wants reproducible file sets.
- Key symbols/deps/risks/study notes: `FileCollectorBase` synchronizes `addFile/addDirectory`; `FileCollector::PathCanonicalizer` normalizes absolute/native paths, resolves directory symlinks via cached `getRealPath`, and maps canonical virtual paths to real copy destinations; `copyFiles()` recreates directories, copies files, permissions, and timestamps; `writeMapping()` configures `VFSWriter` case sensitivity and emits overlay YAML. Integration hinges on `createCollectorVFS()`, which wraps a base `vfs::FileSystem` and intercepts `status/openFileForRead/dir_begin/getRealPath`; risks are partial-error handling when `StopOnError=false`, real-path assumptions for nonexistent paths, and correctness on case-insensitive filesystems.

## `sources/llvm-project/llvm/lib/Support/FileOutputBuffer.cpp`
- Purpose/integration: provides writable buffers that commit atomically to disk or, when needed, stage purely in memory.
- Key symbols/deps/risks/study notes: `OnDiskBuffer` writes through a temp file plus `mapped_file_region`, `commit()` unmaps then `Temp.keep(FinalPath)`; `InMemoryBuffer` holds `OwningMemoryBlock` and writes on `commit()`, also supporting `"-"` to stdout. `FileOutputBuffer::create()` chooses mode from flags, file type, and size; notable quirk is `F_mmap` causing the in-memory path despite the name, and special files intentionally bypass rename-based atomic replacement.

## `sources/llvm-project/llvm/lib/Support/FileUtilities.cpp`
- Purpose/integration: misc filesystem helpers, notably tolerant file diffing and permission/date propagation.
- Key symbols/deps/risks/study notes: `DiffFilesWithTolerance()` mmaps both files, fast-paths byte equality, then backs up to numeric token boundaries and compares parsed floats with absolute/relative tolerances, including Fortran-style `D`/`d` exponents; `FilePermissionsApplier::create/apply()` snapshots input metadata and reapplies timestamps, ownership, and permissions to an output. Risks: numeric diff is text-oriented and heuristic, not a formal parser; permission logic differs on Windows and strips setuid/setgid bits when writing to a different output file.

## `sources/llvm-project/llvm/lib/Support/FloatingPointMode.cpp`
- Purpose/integration: utilities over `FPClassTest` bitmasks plus printing/comparison helpers for floating-point class analysis.
- Key symbols/deps/risks/study notes: `fneg()`, `inverse_fabs()`, and `unknown_sign()` remap class bits; `operator<<` prints canonical/aliased names using the ordered `NoFPClassName` table; `DenormalFPEnv::print()` formats default/F32 denormal modes; `cannotOrderStrictlyGreater*` and symmetric wrappers reason about ordering impossibility by examining extremal class bits. These routines assume the enum bit layout/order matches numeric comparisons, so changes to `FPClassTest` encoding would be high-risk.

## `sources/llvm-project/llvm/lib/Support/FoldingSet.cpp`
- Purpose/integration: implementation of LLVM’s uniquing hash set, used widely for structural interning.
- Key symbols/deps/risks/study notes: `FoldingSetNodeID` serializes profile data (`AddString`, `AddNodeID`, `Intern`); `FoldingSetBase` maintains circular per-bucket singly linked lists with tagged bucket pointers, supporting growth, lookup by profiled ID, insertion, removal, and iteration. Critical study points are the pointer-tagging/circular-list invariants (`GetNextPtr`, `GetBucketPtr`) and rehash path in `GrowBucketCount()`; low-level memory tricks and host-endianness-aware string packing make this sensitive to ABI/porting errors.

## `sources/llvm-project/llvm/lib/Support/FormatVariadic.cpp`
- Purpose/integration: parses `formatv()` replacement syntax into `ReplacementItem`s and optionally validates argument/index usage.
- Key symbols/deps/risks/study notes: `translateLocChar()` and `consumeFieldLayout()` decode alignment/padding, `parseReplacementItem()` handles `{index[,layout][:options]}`, and `splitLiteralAndReplacement()` also supports escaped braces via doubled `{{`. `formatv_object_base::parseFormatString()` assigns automatic indices, optionally validates count/hole/mixed-index rules under `ENABLE_VALIDATION`, and on release-mode validation failure can synthesize printable error replacements instead of crashing.

## `sources/llvm-project/llvm/lib/Support/FormattedStream.cpp`
- Purpose/integration: tracks line/column position for formatted output streams, including Unicode display width.
- Key symbols/deps/risks/study notes: `UpdatePosition()` processes buffered bytes as UTF-8 code points, preserving partial multibyte sequences across flushes and treating `\n`, `\r`, and tabs specially; `ComputePosition()` avoids rescanning already-accounted bytes; `PadToColumn()` inserts spaces based on tracked column. Integration is via singleton wrappers `fouts()`, `ferrs()`, `fdbgs()`; risk is that correctness depends on valid UTF-8 and raw_ostream buffer behavior not violating the scan pointer assumption.

## `sources/llvm-project/llvm/lib/Support/GlobPattern.cpp`
- Purpose/integration: implements glob parsing and matching with `*`, `?`, bracket classes, escapes, and limited brace expansion.
- Key symbols/deps/risks/study notes: `expand()` builds 256-byte `BitVector` character sets; `parseBraceExpansions()` expands top-level `{a,b}` forms with a configurable `MaxSubPatterns`; `GlobPattern::create()` splits stable prefix/suffix from wildcard core and builds one or more `SubGlobPattern`s; `SubGlobPattern::match()` is a backtracking matcher over segments separated by `*`. Risks are intentionally limited syntax support: nested brace expansion is rejected, `{x}` is rejected, and `longest_substr()` explicitly punts on braces.

## `sources/llvm-project/llvm/lib/Support/GraphWriter.cpp`
- Purpose/integration: support routines for emitting/launching graph visualizations, including temp filename creation and viewer discovery.
- Key symbols/deps/risks/study notes: `DOT::EscapeString()` escapes Graphviz-sensitive label text; `createGraphFilename()` sanitizes names and uses `createTemporaryFile`; `DisplayGraph()` tries OS viewers (`open`, `xdg-open`, Graphviz app, `xdot`, PostScript/PDF generator+viewer, `dotty`) via `GraphSession::TryFindProgram()` and `ExecGraphViewer()`. Behavior is heavily platform/config dependent; failures are reported to `errs()`, background mode exists only on Apple via a hidden command-line option.

## `sources/llvm-project/llvm/lib/Support/HexagonAttributeParser.cpp`
- Purpose/integration: Hexagon-specific dispatch layer over compact ELF attribute parsing.
- Key symbols/deps/risks/study notes: static `DisplayRoutines[]` maps selected `HexagonAttrs::*` tags to `ELFCompactAttrParser::integerAttribute`; `handler()` linearly searches the table, invokes the member-function pointer, and sets `Handled`. Coverage is explicit and narrow: unlisted tags fall through untouched, so new Hexagon attributes require table extension.

## `sources/llvm-project/llvm/lib/Support/HexagonAttributes.cpp`
- Purpose/integration: declares the Hexagon ELF attribute tag-name table consumed by generic ELF attribute helpers/parsers.
- Key symbols/deps/risks/study notes: `TagData[]` defines `Tag_arch`, `Tag_hvx_arch`, etc.; `constexpr TagNameMap HexagonAttributeTags` is returned by `getHexagonAttributeTags()`. This is pure metadata, but parser/display fidelity depends on this table matching the enum definitions exactly.

## `sources/llvm-project/llvm/lib/Support/InitLLVM.cpp`
- Purpose/integration: RAII process bootstrap/shutdown helper used by LLVM tools to normalize signal/error/OOM/argument handling.
- Key symbols/deps/risks/study notes: constructor installs std-handle cleanup, optional SIGPIPE handling, stack printer, OOM new-handler, and AIX resource-limit raising; on z/OS it enables stdout/stderr auto-conversion, and on Windows it replaces `argc/argv` with UTF-8 converted command-line arguments. Destructor flushes/restores std handles and calls `llvm_shutdown()`; risk is global side effects, especially around signal handlers and Windows argv replacement.

## `sources/llvm-project/llvm/lib/Support/InstructionCost.cpp`
- Purpose/integration: textual formatter for `InstructionCost`, LLVM’s scaled/invalid instruction cost wrapper.
- Key symbols/deps/risks/study notes: `InstructionCost::print()` prints signed whole and fractional parts based on `CostGranularity`, trimming trailing zero decimal digits, or `"Invalid"` when the sentinel invalid state is set. This is presentation-only but important for diagnostics and test stability.

## `sources/llvm-project/llvm/lib/Support/IntEqClasses.cpp`
- Purpose/integration: union-find for small integer equivalence classes with a post-build compression phase.
- Key symbols/deps/risks/study notes: `grow()` initializes singleton leaders, `join()` incrementally path-compresses while merging by smaller leader id, `findLeader()` walks parent links, `compress()` renumbers leaders densely into `[0, NumClasses)`, and `uncompress()` reconstructs leader pointers. API invariants are strict: `join/findLeader` assert if called after `compress()`, and `grow()` only before compression.

## `sources/llvm-project/llvm/lib/Support/IntegerInclusiveInterval.cpp`
- Purpose/integration: parses, queries, prints, and merges ordered inclusive integer intervals for debugging/bisection style option parsing.
- Key symbols/deps/risks/study notes: `parseIntervals()` uses a regex to accept `N` or `N-M`, rejects empty/malformed/out-of-order/overlapping input, and returns `Expected<IntervalList>`; `contains()` linearly scans; `printIntervals()` uses `ListSeparator`; `mergeAdjacentIntervals()` merges only exactly adjacent intervals. Risk: parsing is decimal-only and requires strictly increasing non-touching inputs unless callers explicitly run merge afterward.

## `sources/llvm-project/llvm/lib/Support/IntervalMap.cpp`
- Purpose/integration: non-template support code for the ADT interval map tree structure.
- Key symbols/deps/risks/study notes: `IntervalMapImpl::Path` supports root replacement and sibling navigation/movement within the search path; `distribute()` evenly rebalances element counts across nodes and returns the node/index pair corresponding to an insertion position. This file is all tree bookkeeping; correctness depends on path offsets, node sizes, and left-leaning distribution math staying consistent with the templated container code.

## `sources/llvm-project/llvm/lib/Support/JSON.cpp`
- Purpose/integration: full JSON value model, parser, serializer, diagnostics, and formatting support for LLVM tools.
- Key symbols/deps/risks/study notes: `Object` and `Array` are convenience wrappers; `Value` manually manages a tagged union with custom copy/move/destroy logic; `Path`/`Path::Root` build contextual validation errors; `Parser` is a recursive-descent parser with UTF-8 validation, explicit number parsing to `int64_t`/`uint64_t`/`double`, string escape handling, and lenient surrogate replacement with U+FFFD; `OStream` pretty-prints JSON with optional comments and stable object-key sorting. Main risks are manual lifetime management in `Value::moveFrom/destroy`, recursion depth on large inputs, and deliberate nonstandard output comments in diagnostic-print paths.

## `sources/llvm-project/llvm/lib/Support/Jobserver.cpp`
- Purpose/integration: singleton client bootstrap for GNU make-style jobserver coordination across LLVM processes.
- Key symbols/deps/risks/study notes: `parseNativeMakeFlags()` scans `MAKEFLAGS` for `--jobserver-auth=` / `--jobserver-fds=`, distinguishes POSIX pipe/FIFO vs Windows semaphore modes, validates platform compatibility, and returns `JobserverConfig`; `JobserverClient::getInstance()` uses `std::call_once` to lazily construct `JobserverClientImpl` from platform-specific `.inc` code and prints warnings on failure. Study the singleton/testing behavior: `resetForTesting()` destroys the global and reconstructs the `once_flag` in place, which is subtle but intentional.

## `sources/llvm-project/llvm/lib/Support/KnownBits.cpp`
- Purpose/integration: dense transfer functions for LLVM’s known-zero/known-one bit reasoning, central to optimizer/value-tracking logic.
- Key symbols/deps/risks/study notes: this file implements arithmetic/logical/shift/saturating/compare reasoning over `KnownBits`, including helpers like `computeForAddCarry`, `computeForAddSub`, `mul`, `div/rem`, `shl/lshr/ashr`, `abs`, `umax/smax`, saturating truncations, `avg*`, `clmul`, and printers. It relies heavily on `APInt` extremal-value reasoning and often returns all-zero knowledge instead of “conflict” when all executions would be poison; the main study risk is semantic coupling to LLVM IR flags (`nsw`, `nuw`, `exact`, poison on bad shift/divide), so small logic changes can silently miscompile optimizations.

## `sources/llvm-project/llvm/lib/Support/KnownFPClass.cpp`
- Purpose/integration: floating-point analogue of `KnownBits`, propagating sets of possible IEEE classes and sign information through FP operations.
- Key symbols/deps/risks/study notes: constructors and helpers track `KnownFPClasses` plus optional `SignBit`; functions model denormal modes, min/max-like ops, canonicalization, bitcasts from `KnownBits`, arithmetic (`fadd/fmul/fdiv/fma`), transcendental/category operations (`exp/log/sqrt/sin/...`), conversions, and `powi`/`ldexp`/`frexp_mant`. This is semantics-heavy code: denormal flushing (`DenormalMode`), NaN quieting/sign rules, and “logical zero” distinctions are the main risk areas, especially because conservative vs aggressive class elimination directly affects optimizer legality.

## `sources/llvm-project/llvm/lib/Support/LEB128.cpp`
- Purpose/integration: small utility implementations for computing encoded size of ULEB128/SLEB128 integers.
- Key symbols/deps/risks/study notes: `getULEB128Size()` shifts by 7 until zero; `getSLEB128Size()` tracks sign extension and the termination condition used by signed LEB128. Simple but ABI-relevant for DWARF/ELF encoders that precompute buffer sizes.

## `sources/llvm-project/llvm/lib/Support/LSP/CMakeLists.txt`
- Purpose/integration: defines the `LLVMSupportLSP` component library build.
- Key symbols/deps/risks/study notes: the library consists of `Protocol.cpp`, `Transport.cpp`, and `Logging.cpp`, and links against the `Support` component. Configuration is minimal; build impact is mainly component exposure and link dependency declaration.

## `sources/llvm-project/llvm/lib/Support/LSP/Logging.cpp`
- Purpose/integration: lightweight logger for LLVM’s LSP support library, printing timestamped messages to `errs()`.
- Key symbols/deps/risks/study notes: `Logger` is a process-global singleton with `setLogLevel()`, `get()`, and `log()`; `log()` filters by enum `Level`, stamps messages with `system_clock::now()`, serializes through a mutex, and prefixes one-character severity markers from `"DIE"`. It depends on `formatv` formatting and `llvm::sys::TimePoint`; operational risk is low, but level ordering is implicit in the enum-to-index mapping.
