## `sources/llvm-project/llvm/lib/Support/Regex.cpp`
- Wraps LLVM’s POSIX-style regex engine (`llvm_regcomp`, `llvm_regexec`, `llvm_regfree`) behind `Regex`; constructors translate `IgnoreCase`, `Newline`, and `BasicRegex` into `REG_*` flags and compile with `REG_PEND`.
- Key APIs are `isValid`, `getNumMatches`, `match`, `sub`, `isLiteralERE`, and `escape`; `match` returns `StringRef` slices into the input, and `sub` performs a single-match replacement with `\g<ref>`, decimal backrefs, `\t`, and `\n`.
- Risks/study notes: abnormal `regexec` failures report `error` instead of local `rc`, so emitted diagnostics may be wrong; `sub` is not global replacement; `RegexMetachars` is the exact literal/escape policy used by `isLiteralERE` and `escape`.

## `sources/llvm-project/llvm/lib/Support/RewriteBuffer.cpp`
- Implements `RewriteBuffer` mutation primitives over an internal rope-backed buffer: `write`, `RemoveText`, `InsertText`, and `ReplaceText`.
- Depends on `RewriteRope` iteration and offset-mapping helpers from the header (`getMappedOffset`, `AddReplaceDelta`, `AddInsertDelta`); `write` emits whole rope pieces efficiently instead of iterating character-by-character.
- Risks/study notes: `removeLineIfEmpty` contains a documented offset-accounting bug when prior edits exist on the same line; line cleanup only removes whitespace excluding newline and relies on debug-only bounds assertions.

## `sources/llvm-project/llvm/lib/Support/RewriteRope.cpp`
- Core rope implementation for rewriting: a B+ tree of `RopePiece` objects with anonymous `RopePieceBTreeNode`, `RopePieceBTreeLeaf`, and `RopePieceBTreeInterior`; `WidthFactor = 8` controls node fanout.
- Integration role is efficient mid-buffer insert/erase for rewrite clients; leaves maintain a linked list for cheap iteration, roots are replaced on split, and `RewriteRope::MakeRopeString` amortizes small allocations via `AllocBuffer`.
- Risks/study notes: erase intentionally does not rebalance underfull nodes, so tree shape can degrade after many deletions; copy construction only supports empty trees (`assert`); correctness hinges on manual piece-splitting and refcounted-string lifetime.

## `sources/llvm-project/llvm/lib/Support/SHA1.cpp`
- Private SHA-1 implementation with fully unrolled rounds (`r0`..`r4`), endian-aware block loading, and state methods `init`, `update`, `pad`, `final`, `result`, and static `hash`.
- Depends on `ArrayRef`, `StringRef`, `Endian`, and `SwapByteOrder`; `update(StringRef)` just reinterprets bytes, and `result()` snapshots/restores state so callers can query without consuming the hasher.
- Risks/study notes: padding code explicitly writes only 32 useful length bits and zeroes the upper bytes, so very large inputs are a visible limitation; this is legacy hash utility code, not modern cryptographic guidance.

## `sources/llvm-project/llvm/lib/Support/SHA256.cpp`
- SHA-256 implementation parallel to `SHA1.cpp`, using macro-expanded round logic (`F_EXPAND`) across 64 unrolled steps and the usual `init`/`update`/`pad`/`final`/`result` flow.
- Depends on the same byte-loading utilities as SHA-1; `pad` writes a full 64-bit big-endian bit length, and finalization byte-swaps state on little-endian hosts.
- Risks/study notes: logic is dense and macro-heavy, so verification should focus on message schedule mutation (`W00`..`W15`) and endian handling; `update(StringRef)` again uses a byte reinterpret cast.

## `sources/llvm-project/llvm/lib/Support/ScaledNumber.cpp`
- Implements fixed/scaled-number arithmetic helpers (`multiply64`, `divide32`, `divide64`, `compareImpl`) plus string formatting/printing for `ScaledNumberBase`.
- Depends on bit helpers (`countl_zero`, `countr_zero`), `APFloat`, and `raw_ostream`; `toString` does manual decimal expansion when possible and falls back to `APFloat::x87DoubleExtended` for extreme scales.
- Risks/study notes: rounding behavior is spread across `getRounded`/`getAdjusted` callers and bit-shift bookkeeping, so precision bugs will be subtle; many invariants are enforced only with asserts.

## `sources/llvm-project/llvm/lib/Support/ScopedPrinter.cpp`
- Supplies small out-of-line printing pieces for `ScopedPrinter`: `operator<<` for `HexNumber`, `ScopedPrinter::printBinaryImpl`, and `JSONScopedPrinter` construction.
- Depends on formatting helpers like `format_bytes_with_ascii` and `format_bytes`; block mode is forced for payloads over 16 bytes and indentation derives from `IndentLevel`.
- Risks/study notes: this is presentation-only code, but consumers should note that `printBinaryImpl` switches output shape based on size, which can affect golden tests.

## `sources/llvm-project/llvm/lib/Support/Signals.cpp`
- OS-independent part of LLVM crash/signal support: registers options (`disable-symbolication`, `crash-diagnostics-dir`), maintains a fixed lock-free callback table, and drives llvm-symbolizer-based stack formatting.
- Important config is partly via environment (`LLVM_DISABLE_SYMBOLIZATION`, `LLVM_SYMBOLIZER_PATH`, `LLVM_ENABLE_SYMBOLIZER_MARKUP`); platform-specific handlers are pulled in later via `Unix/Signals.inc` or `Windows/Signals.inc`.
- Risks/study notes: callback capacity is hard-capped at 8 and over-registration fatally aborts; symbolization relies on temp files and external `llvm-symbolizer`, so failure paths commonly degrade to unsymbolized output rather than hard errors.

## `sources/llvm-project/llvm/lib/Support/Signposts.cpp`
- Optional Xcode signpost backend for interval annotations, wrapped by `SignpostEmitter` and hidden behind `LLVM_SUPPORT_XCODE_SIGNPOSTS`.
- When enabled, `SignpostEmitterImpl` owns an `os_log_t`, maps object pointers to `os_signpost_id_t` under a `SmartMutex`, and emits begin/end events labeled `"LLVM Timers"`.
- Risks/study notes: the non-Apple or feature-off path compiles to a no-op stub; the pointer-to-signpost cache is never pruned before emitter destruction, so churny identities can accumulate.

## `sources/llvm-project/llvm/lib/Support/SipHash.cpp`
- Provides ABI-stable SipHash wrappers: `getSipHash_2_4_64`, `getSipHash_2_4_128`, `getStableSipHash`, and `getPointerAuthStableSipHash`.
- Depends on bundled `siphash/SipHash.h`, endian helpers, and `StringExtras`; the stable 64-bit hash uses a fixed 16-byte key and decodes the result as little-endian.
- Risks/study notes: stability is the point here, so changing the key, round counts, or byte-order convention would be ABI-significant; pointer-auth discriminator logic intentionally forces a non-zero 16-bit result.

## `sources/llvm-project/llvm/lib/Support/SlowDynamicAPInt.cpp`
- Implements a signed arbitrary-width integer wrapper over `APInt`, with convenience `int64_t` constructors/operators and out-of-line arithmetic/comparison logic.
- Integration revolves around `runOpWithExpandOnOverflow`, which sign-extends both operands to the max width and doubles width on overflow for `+`, `-`, `*`, and `/`; helpers include `abs`, `ceilDiv`, `floorDiv`, `mod`, `gcd`, and `lcm`.
- Risks/study notes: this is correctness-first and allocation-heavy compared with fixed-width math; signed semantics depend on repeated sign extension, and some domain constraints (`mod` requires positive divisor) are assert-only.

## `sources/llvm-project/llvm/lib/Support/SmallPtrSet.cpp`
- Out-of-line implementation for `SmallPtrSet` growth, probing, deletion, copying, moving, and swapping between inline-small and heap-big modes.
- Uses `DenseMapInfo<void *>` hashing and open addressing; `eraseFromBucket` is Knuth TAOCP Algorithm R, and `Grow` reinserts all non-empty, non-tombstone entries into a fresh table.
- Risks/study notes: correctness depends on marker invariants and tombstone handling; `swap` has a visible `FIXME` assuming identical small sizes, so template/config mismatches matter.

## `sources/llvm-project/llvm/lib/Support/SmallVector.cpp`
- Houses layout assertions and out-of-line growth helpers for `SmallVectorBase`, including `mallocForGrow`, `grow_pod`, and capacity overflow reporting.
- Configuration matters: overflow either throws `std::length_error` or calls `report_fatal_error` depending on `LLVM_ENABLE_EXCEPTIONS`; template instantiation differs between 32-bit and 64-bit size types.
- Risks/study notes: `replaceAllocation` exists specifically to avoid allocator returns that alias inline storage and would break `isSmall()`; growth policy is always `2 * OldCapacity + 1`, so capacity behavior is deterministic.

## `sources/llvm-project/llvm/lib/Support/SourceMgr.cpp`
- Implements buffer management, include loading, location mapping, and diagnostics for simple parsers via `SourceMgr`, `SrcBuffer`, `SMFixIt`, and `SMDiagnostic`.
- Depends on `MemoryBuffer`, VFS, `SMLoc`, `WithColor`, and locale helpers; newline offsets are cached lazily in type-specialized vectors to speed `getLineAndColumn` and `getPointerForLineNumber`.
- Risks/study notes: multibyte diagnostics are intentionally partial, with range/fix-it rendering disabled for non-ASCII lines; `FindBufferContainingLoc` is linear over buffers, and offset caches are manually type-erased/destructed.

## `sources/llvm-project/llvm/lib/Support/SpecialCaseList.cpp`
- Parses and queries sanitizer special-case lists, with sections, prefixes, categories, and versioned matching behavior.
- Core types are `RegexMatcher`, `GlobMatcher`, `Matcher`, and `SpecialCaseList::Section::SectionImpl`; v1 uses anchored regexes with `* -> .*`, later versions use `GlobPattern`, and v3+ optionally strips leading `./` for certain path prefixes.
- Risks/study notes: last-match-wins behavior comes from reverse iteration over sections and per-matcher insertion order; glob matching lazily builds prefix/suffix/substring radix indexes, so the first query does extra setup work.

## `sources/llvm-project/llvm/lib/Support/Statistic.cpp`
- Runtime/statics infrastructure for LLVM `Statistic` counters, including registration, reset, and text/JSON printing.
- Important symbols are `TrackingStatistic::RegisterStatistic`, `StatisticInfo`, `EnableStatistics`, `PrintStatistics`, `PrintStatisticsJSON`, `GetStatistics`, and `ResetStatistics`; command-line knobs are `-stats` and `-stats-json`.
- Risks/study notes: behavior diverges sharply with `LLVM_ENABLE_STATS`; `reset()` explicitly allows concurrent updates to be lost after clearing, and lock-order comments show this code is sensitive to shutdown-time mutex interactions.

## `sources/llvm-project/llvm/lib/Support/StringExtras.cpp`
- Miscellaneous string helpers for tokenization, escaping, case conversion, and snake/camel transformations.
- Key routines are `getToken`, `SplitString`, `printEscapedString`, `printHTMLEscaped`, `printLowerCase`, `convertToSnakeFromCamelCase`, and `convertToCamelFromSnakeCase`.
- Risks/study notes: all transformations are simple ASCII-oriented utilities, not full Unicode-aware casing/tokenization; camel/snake conversion logic is intentionally heuristic and best studied with acronym-heavy examples.

## `sources/llvm-project/llvm/lib/Support/StringMap.cpp`
- Backend for `StringMap`, using open addressing with a bucket array plus a parallel stored-hash array allocated in one block.
- Key logic is `hash` (`xxh3_64bits`), `LookupBucketFor`, `FindKey`, `RemoveKey`, and `RehashTable`; growth targets keep load below 3/4 and may also rehash to clean tombstones.
- Risks/study notes: table layout is non-obvious because `createTable` allocates buckets, a sentinel bucket, and hash storage together; reverse-iteration support flips stored hashes with bitwise `~`, which is part of iterator-order behavior.

## `sources/llvm-project/llvm/lib/Support/StringRef.cpp`
- Out-of-line algorithms for `StringRef`: ASCII-insensitive comparison/search, numeric comparison, edit distance, searching, splitting, counting, integer parsing, APInt parsing, floating parsing, and hashing.
- Integration role is foundational across LLVM; notable implementation detail is the optimized `find(StringRef)` path, which uses simple cases for tiny needles and a bad-character skip table for larger ones.
- Risks/study notes: behavior is mostly byte/ASCII based, not locale or Unicode aware; numeric parsing supports radix autosense (`0x`, `0b`, `0o`, legacy octal), and several comments call out legacy semantics such as `count("") == 0`.

## `sources/llvm-project/llvm/lib/Support/StringSaver.cpp`
- Implements allocator-backed string preservation (`StringSaver`) and deduplicating preservation (`UniqueStringSaver`).
- `save(StringRef)` copies bytes plus a NUL terminator into the provided allocator; `save(const Twine &)` materializes through `SmallString<128>` first; `UniqueStringSaver` interns through a set before storing.
- Risks/study notes: returned `StringRef`s are only valid for allocator lifetime; deduplication reduces repeated storage but adds set-lookup overhead and depends on replacing set entries with allocator-owned equivalents.

## `sources/llvm-project/llvm/lib/Support/SuffixTree.cpp`
- Builds a suffix tree over `ArrayRef<unsigned>` using an incremental Ukkonen-style algorithm, then optionally records descendant-leaf ranges for outlining use cases.
- Important symbols are `insertLeaf`, `insertInternalNode`, `setSuffixIndices`, `setLeafNodes`, `extend`, and `RepeatedSubstringIterator::advance`; node storage uses dedicated allocators for leaves and internals.
- Risks/study notes: this implementation is index-heavy and invariant-sensitive, especially around `Active`, `LeafEndIdx`, and suffix links; repeated-substring iteration is structural and only reports nodes with at least two leaf descendants.

## `sources/llvm-project/llvm/lib/Support/SuffixTreeNode.cpp`
- Defines simple accessors/mutators for suffix-tree node metadata: substring bounds, concatenated length, suffix links, suffix indices, and descendant leaf index ranges.
- `SuffixTreeInternalNode::isRoot()` is encoded as `StartIdx == EmptyIdx`; leaf end positions come from an external pointer, matching the shared-leaf-end update model used during construction.
- Risks/study notes: most misuse is guarded only by asserts (`setLink`, `getEndIdx`), so release builds assume callers maintain those invariants.

## `sources/llvm-project/llvm/lib/Support/SystemUtils.cpp`
- Very small utility file: `CheckBitcodeOutputToConsole` warns if a `raw_ostream` targets a displayed terminal.
- Integration role is user-safety around emitting raw bitcode to interactive consoles; it prints the warning to `errs()` and returns `true` when the caller should consider blocking output.
- Risks/study notes: the check is intentionally narrow (`is_displayed()` only), so it is advisory rather than a comprehensive “binary-safe output” detector.

## `sources/llvm-project/llvm/lib/Support/TarWriter.cpp`
- Minimal tar archive writer with USTAR headers and PAX fallback for long paths; not a general metadata-preserving tar implementation.
- Important pieces are `UstarHeader`, `formatPax`, `computeChecksum`, `splitUstar`, `writePaxHeader`, `writeUstarHeader`, and `TarWriter::append`; files are block-aligned to 512 bytes and deduplicated by full archive path.
- Risks/study notes: metadata is sparse and partly fixed (`Mode` hardcoded, no rich ownership/time fields); `splitUstar` deliberately caps prefix length at 137 bytes for old GNU tar compatibility, so more paths fall back to PAX.

## `sources/llvm-project/llvm/lib/Support/TextEncoding.cpp`
- Encoding conversion abstraction with a built-in table path for UTF-8 <-> IBM1047 and optional ICU or iconv backends for general named encodings.
- Key configuration is `HAVE_ICU`, `HAVE_WINDOWS_ICU`, and `HAVE_ICONV`; `normalizeCharSetName` and `getKnownEncoding` canonicalize aliases, and concrete implementations are `TextEncodingConverterTable`, `TextEncodingConverterICU`, and `TextEncodingConverterIconv`.
- Risks/study notes: buffer overflow handling grows the destination and restarts conversion from the beginning, so large incremental conversions can repeat work; backend error mapping is intentionally coarse and unsupported builds return `invalid_argument`.

## `sources/llvm-project/llvm/lib/Support/ThreadPool.cpp`
- Implements LLVM’s thread-pool executors: `StdThreadPool` when threads are enabled and `SingleThreadExecutor` otherwise.
- Important behavior includes worker creation in `grow`, task execution in `processTasks`, GNU make jobserver integration in `processTasksWithJobserver`, grouped waiting via `ThreadPoolTaskGroup`, and worker naming/strategy application.
- Risks/study notes: group waiting has explicit deadlock avoidance logic and asserts against waiting on the current group; jobserver mode adds another scheduling dependency layer, so throughput and shutdown behavior depend on both LLVM’s queue and external token availability.

## `sources/llvm-project/llvm/lib/Support/Threading.cpp`
- Provides thread-related stubs or platform-backed helpers plus thread-pool sizing logic in `ThreadPoolStrategy::compute_thread_count`.
- In no-thread builds, all helpers degrade to dummy implementations and thread count becomes 1; otherwise platform `.inc` files provide real thread APIs and platform-specific `DefaultStackSize` values are set for Apple and AIX.
- Risks/study notes: `get_threadpool_strategy` accepts `"all"` or numeric strings and intentionally ignores some defaults once the user asks for an explicit count; callers must account for the stubbed behavior when LLVM is built without threading support.
