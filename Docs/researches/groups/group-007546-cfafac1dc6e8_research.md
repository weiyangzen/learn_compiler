## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.cc`
Implements the `android.system_property` probe data source: it decodes `AndroidSystemPropertyConfig`, clamps `poll_ms` to a 100 ms minimum, filters configured property names to the hardcoded `debug.tracing.` prefix, and writes `android_system_property` packets through a `TraceWriter`. Key flow is `Start() -> Tick() -> WriteState()`, with polling aligned to wall-clock modulo the poll period and timestamps taken from boot time; on Android, `ReadProperty()` delegates to `base::GetAndroidProp`, otherwise it logs unsupported-platform errors. Integration risk is predictable-but-chatty flushing: every write forces `writer_->Flush()` to avoid DISCARD-buffer loss for slow emitters, so this source trades throughput for delivery reliability.

## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source.h`
Declares a `ProbesDataSource` subclass with explicit `Start`/`Flush` overrides and a virtual `ReadProperty()` seam for tests. Important state is `task_runner_`, `writer_`, `poll_period_ms_`, filtered `property_names_`, and a tail-positioned `WeakPtrFactory` used to safely reschedule `Tick()`. Study note: the API surface is intentionally small; almost all behavior is in constructor-time config validation plus periodic packet emission.

## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source_unittest.cc`
Tests constructor filtering and single-shot emission via a mockable subclass overriding `ReadProperty()`, backed by `TraceWriterForTesting` and generated proto decoders. `Success`, `NotPermitted`, and `Failure` verify allowed-prefix filtering and omission of unreadable properties; `poll_ms` behavior is explicitly untested (`TODO`). Risk coverage gap: no assertions around delayed task scheduling, poll alignment, repeated writes, or flush timing.

## `sources/perfetto/src/traced/probes/common/BUILD.gn`
Defines the `common` probe helper source set and splits unit-test support from production code. `android_cpu_per_uid_poller` and `cpu_freq_info` live here; tests pull `:test_support`, gtest/gmock, and tracing test utilities. Integration note: `android_cpu_per_uid_poller` depends on `android_internal:lazy_library_loader`, so this target carries Android-internal dynamic loading concerns into consumers.

## `sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.cc`
Implements a small polling adapter around dynamically loaded `android_internal::GetCpuTimes`, returning per-UID CPU-time deltas grouped by cluster. `Poll()` assumes returned rows are grouped by UID, infers cluster count from the first UID, keys historical totals as `(uid << 32) | cluster`, and emits only UID entries whose cluster deltas contain at least one nonzero value. Main risks are ABI/order assumptions: corrupted cluster indices are silently skipped, first-sample values are treated as deltas-from-zero, and `Start()` must be called before `Poll()` or `lib_` would be unset.

## `sources/perfetto/src/traced/probes/common/android_cpu_per_uid_poller.h`
Declares the lightweight `CpuPerUidTime` value type and `AndroidCpuPerUidPoller` with `Start`, `Poll`, and `Clear`. Important internal state is `last_update_ns_`, the lazily initialized dynamic loader, and `previous_times_` in a `FlatHashMap<uint64_t, uint64_t>`. Study note: this is a reusable helper, not a data source; integration happens wherever a probe needs Android per-UID CPU deltas.

## `sources/perfetto/src/traced/probes/common/cpu_freq_info.cc`
Builds an indexed view of per-CPU available and boost frequencies by scanning a sysfs CPU directory, reading `scaling_available_frequencies` and `scaling_boost_frequencies`, and storing sorted `(cpu,freq)` pairs in flattened vectors. `GetFreqs()` returns pointer ranges into `frequencies_`, `GetCpuFreqIndex()` returns a 1-based global index with `0` as “not found,” and `ReadCpuCurrFreq()` refreshes current frequencies for all configured CPUs from `scaling_cur_freq`. Risks are reliance on sysfs layout and `dirent.d_type`; missing files or parse failures degrade to empty/zero data rather than hard failure.

## `sources/perfetto/src/traced/probes/common/cpu_freq_info.h`
Declares the sysfs-backed frequency metadata reader with an overridable directory root for tests. Important design detail is the flattened storage plus `frequencies_index_` guard entries, which let callers treat per-CPU frequency tables as stable contiguous ranges without extra allocations. Study note: `ReadFile()` is private and non-virtual, so testability comes from injecting a fake directory tree, not from mocking I/O.

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.cc`
Constructs a synthetic `/sys/devices/system/cpu` subset in a temp directory, including two CPUs, available/boost frequencies, and current-frequency files. `GetInstance()` simply returns a `CpuFreqInfo` rooted at that temp tree. Integration role is fixture support for deterministic parsing/indexing tests without host sysfs dependence.

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.h`
Defines the thin test helper that owns a `base::TmpDirTree` and materializes a `CpuFreqInfo` instance against it. Important dependency is `src/base/test/tmp_dir_tree.h`. Study note: this helper encodes Android-like little/big core fixtures, so tests reflect expected mobile layouts more than generic Linux ones.

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_unittest.cc`
Verifies `GetFreqs()` ordering and `GetCpuFreqIndex()` numbering against the synthetic two-CPU tree. Coverage confirms empty ranges for absent CPUs and the global 1-based indexing behavior across CPU boundaries. Risk gap: `ReadCpuCurrFreq()` is not tested here, so refresh semantics and host CPU-count interactions remain unexercised.

## `sources/perfetto/src/traced/probes/filesystem/BUILD.gn`
Packages the inode/filesystem probe implementation as `filesystem`, with protozero trace/config deps and tracing-core integration; unit tests cover scanner, mount parsing, cache, prefix, and range logic. Source composition shows this area is self-contained around `inode_file_data_source` plus several helper structures. Integration note: it depends on `..:data_source`, making it part of traced probe plumbing rather than a standalone library.

## `sources/perfetto/src/traced/probes/filesystem/file_scanner.cc`
Implements depth-first-ish directory traversal over root directories, with blocking `Scan()` and task-runner-driven chunked `Scan(task_runner)` modes. `Step()` opens directories lazily, skips `.`/`..`, rejects symlinked current directories via `fstat(dirfd)`, reports entries to a `Delegate`, and pushes subdirectories back onto `queue_`; returning `false` from `OnInodeFound` aborts the scan. Risks include partial type information (`DT_UNKNOWN` becomes `UNKNOWN` without fallback `stat`) and reliance on queue ordering for traversal determinism.

## `sources/perfetto/src/traced/probes/filesystem/file_scanner.h`
Declares the traversal engine and delegate protocol: `OnInodeFound(BlockDeviceID, Inode, path, type)` plus `OnInodeScanDone()`. Important configuration is scan slicing through `scan_interval_ms_` and `scan_steps_`, with a `WeakPtrFactory` guarding asynchronous rescans. Study note: `BlockDeviceID` and `Inode` come from traced data-source types, so this helper is tailored to inode mapping, not generic file walking.

## `sources/perfetto/src/traced/probes/filesystem/file_scanner_unittest.cc`
Exercises synchronous/asynchronous scan completion, early-stop behavior, and discovered entry sets against filesystem testdata. The `TestDelegate` adapter makes termination and collection behavior explicit, while `StatFileEntry` ensures expected `st_dev`/`st_ino` values come from the live filesystem rather than hardcoded constants. Risk gap: tests only cover directories and regular files, not symlink rejection, unknown `d_type`, permission failures, or multi-root ordering.

## `sources/perfetto/src/traced/probes/filesystem/fs_mount.cc`
Parses mount-point listings from `/proc/mounts`-style files into a `multimap<BlockDeviceID, std::string>` keyed by `stat(mountpoint).st_dev`. It reads the file wholesale, tokenizes each line on spaces, extracts the second field as mountpoint, and ignores malformed or unstatable lines. Integration role is device-to-mountpoint resolution for inode mapping; risk is simplistic parsing that assumes unescaped space-free mountpoint tokens.

## `sources/perfetto/src/traced/probes/filesystem/fs_mount.h`
Declares `kMountsPath` and `ParseMounts()` with a default path of `/proc/mounts`. The exported type is a multimap because one block device can surface at multiple mountpoints. Study note: there is no caching here; consumers decide when to snapshot mounts.

## `sources/perfetto/src/traced/probes/filesystem/fs_mount_unittest.cc`
Validates both real-host parsing (`/proc` present on Linux/Android) and synthetic parsing from a temp file with malformed lines. Important check is that resulting keys match `stat()`’d `st_dev` values for `/` and `/dev`, not any textual device field from the mount file. Risk gap: escaping, bind mounts, and odd mount formats are not covered.

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.cc`
Implements the `linux.inode_file_map` data source that resolves inode/device pairs from ftrace metadata into trace `InodeFileMap` entries using a layered strategy: static map, LRU cache, then delayed batched filesystem scan. Constructor decodes `InodeFileConfig` fields (`scan_mount_points`, `mount_point_mapping`, `scan_interval_ms`, `scan_delay_ms`, `scan_batch_size`, `do_not_scan`); runtime flow groups requested inodes by block device, emits immediately found entries, and schedules `FileScanner` work for unresolved ones. Major risks are asynchronous state complexity and filtering semantics: `scan_mount_points_` logic skips a block device if any associated mountpoint is outside the allowlist, and unresolved inode sets are carried across scans through `missing_inodes_` / `next_missing_inodes_`.

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.h`
Declares the data source plus helper `CreateStaticDeviceToInodeMap`, and mixes `ProbesDataSource` with `FileScanner::Delegate`. Key mutable state is current packet assembly (`current_trace_packet_`, `current_file_map_`, `current_block_device_id_`), scan queues, `seen_block_devices_`, config-driven scan knobs, injected shared `static_file_map_` and `LRUInodeCache`, and a weak factory for delayed scan continuation. Study note: `FillInodeEntry` is virtual specifically to support unit tests that intercept emitted values.

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source_unittest.cc`
Tests the three resolution tiers: dynamic scan populates cache, static map lookup bypasses cache insertion, and direct cache hits emit without scanning. The test subclass overrides `FillInodeEntry` and seeds `mount_points_` manually from testdata `st_dev`, isolating behavior from live `/proc/mounts`. Risk gap: config features like `mount_point_mapping`, `scan_mount_points`, `do_not_scan`, and multi-scan rollover are not validated.

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.cc`
Implements a classic list+map LRU cache from `(BlockDeviceID, Inode)` to `InodeMapValue`. `Get()` promotes entries by reinserting the current key/value at the list front, and `Insert()` evicts the list tail when capacity is exceeded. Risk/study note: `Get()` returns a pointer into the list front after mutation, so callers must not retain it across further cache operations.

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.h`
Declares the inode cache with `std::map` for lookups and `std::list` for recency ordering. Important type alias is `InodeKey = std::pair<BlockDeviceID, Inode>`. Integration role is a best-effort accelerator for repeated inode-to-path resolution across trace reads.

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache_unittest.cc`
Covers basic insertion/update and capacity eviction semantics using simple synthetic keys and `InodeMapValue` instances. The overflow test confirms LRU ordering is affected by `Get()`, not just `Insert()`. Risk gap: no duplicate-path merge behavior is tested because cache entries are treated as opaque values.

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder.cc`
Builds a trie of “good enough” directory prefixes from DFS-ordered paths, selecting prefixes that bound later lookup work to a configurable step limit. It tracks the previously seen path in `state_`, flushes prefixes when sibling runs exceed the limit boundary, and after `Finalize()` allows `GetPrefix(path)` to walk the stored trie. Main risk is algorithmic precondition: correctness depends on `AddPath()` receiving paths in DFS order and no more inserts after finalization.

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder.h`
Defines `PrefixFinder` and nested `Node`, whose `ToString()` reconstructs slash-separated prefixes via parent links. Important details are `limit_`, trie children stored in an ordered `std::set<Node, NodeComparator>`, and debug-only `finalized_` enforcement. Study note: root prefix stringifies to `""`, so callers must interpret empty string as `/`.

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder_unittest.cc`
Validates the documented example: with limit 4, `/a/*` collapses to root while `/b/*` gets `/b` as prefix. This is a behavior test of the prefix-selection heuristic rather than trie internals. Risk gap: no coverage for degenerate orders, repeated paths, or larger depth transitions.

## `sources/perfetto/src/traced/probes/filesystem/range_tree.cc`
Implements a compact range map from inode numbers to small sets of likely directory prefixes. `Insert()` assumes strictly increasing inode order and either extends the latest range’s `SmallSet` or starts a new range; `Get()` uses `upper_bound` then returns stringified prefixes from the preceding bucket. Risk is hidden precondition: `Get()` dereferences `lower->second` even when `map_` is empty, so callers must not query an empty tree.

## `sources/perfetto/src/traced/probes/filesystem/range_tree.h`
Declares `RangeTree` as a map from inode lower bounds to `SmallSet<PrefixFinder::Node*, kSetSize>`, with `kSetSize = 3` in an anonymous namespace. The compression idea is that nearby inode numbers often share directory locality, so keeping a bounded candidate set reduces memory versus exact per-inode mappings. Study note: this header includes `inode_file_data_source.h` only for `Inode` typing, creating a relatively heavy dependency edge.

## `sources/perfetto/src/traced/probes/filesystem/range_tree_unittest.cc`
Tests prefix-retention behavior with `kSetSize == 3`, verifying exact hits survive and older candidates fall out once the bounded set overflows. The test explicitly asserts the constant value, so changing `kSetSize` requires updating test expectations. Risk gap: no empty-tree or out-of-range query coverage.

## `sources/perfetto/src/traced/probes/ftrace/BUILD.gn`
Defines the large ftrace probe subsystem: core `ftrace`, auxiliary `tracefs`, reusable `test_support`, generated test proto libraries, privileged integration tests, and a libFuzzer target. Dependencies show this is one of Perfetto’s densest integration points, spanning tracing core, Android internal loaders, kernel symbolization, protozero, and format parsing. Study note: Windows is excluded up front, and many tests/benchmarks are gated by build flags.

## `sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.cc`
Wraps dynamically loaded Android atrace HAL entry points (`ListCategories`, `EnableCategories`, `DisableAllCategories`, `ForgetService`) behind a small RAII class. On Android it allocates a `DynamicLibLoader`; elsewhere methods degrade to empty-success behavior, which avoids breaking non-Android builds while making the wrapper effectively inert. Risk is silent feature absence when symbols are unavailable: category listing becomes empty and enable/disable calls return failure or success depending on method.

## `sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.h`
Declares the HAL wrapper interface with virtual methods for listing and toggling vendor tracing categories. Important design point is destructor-triggered cleanup via the implementation’s private dynamic loader. Integration role is likely an optional atrace backend selected by higher-level ftrace control code.

## `sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.cc`
Implements process-based invocation of `/system/bin/atrace` with stderr capture, timeout handling, and Android-version feature probing. `ExecvAtrace()` forks, redirects stdin/stdout to `/dev/null`, captures stderr through a nonblocking pipe, polls up to 20 seconds, kills timed-out children, and reports errors; `SupportsUserspaceOnly()` and `SupportsPreferSdk()` inspect `ro.build.version.sdk` in sideloaded builds to gate option usage. Risks are platform/version subtleties and a confusing comment mismatch around Android version 36/“35 == Android V”.

## `sources/perfetto/src/traced/probes/ftrace/atrace_wrapper.h`
Defines the abstract `AtraceWrapper` contract and concrete `AtraceWrapperImpl`. The interface exposes runtime capability checks plus `RunAtrace(args, errors)` for higher-level configuration code. Study note: comments explain why pre-P sideloaded devices cannot safely use `--only_userspace`, which is the main reason this abstraction exists.

## `sources/perfetto/src/traced/probes/ftrace/compact_sched.cc`
Validates sched event ABI assumptions and implements packed “compact sched” bundle serialization for `sched_switch` and `sched_waking`. `ValidateFormatForCompactSched()` inspects runtime event layouts from the translation table, requiring exact field types/sizes/offsets; buffering classes delta-encode timestamps, pack primitive fields, and intern comm strings before `CompactSchedBuffer::WriteAndReset()` writes a `compact_sched` submessage. Risks are strict ABI coupling and bounded interner behavior: if runtime formats drift, compact mode is disabled and higher layers must fall back to verbose event encoding.

## `sources/perfetto/src/traced/probes/ftrace/compact_sched.h`
Declares the compact sched format descriptors, config helpers, per-event packed buffers, comm interner, and batch buffer. Important constants are `CommInterner::kExpectedCommLength = 16` and `kMaxElements = 4096`, reflecting kernel task comm expectations and an intentionally fixed-capacity interning strategy. Study note: `CompactSchedConfig` only carries a boolean, so all runtime safety hangs off prior format validation.

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader.cc`
Implements the hot-path raw ftrace reader/parser: nonblocking page reads per CPU, batch parsing, per-data-source serialization, parse-error reporting, compact sched fast paths, generic-event descriptor emission, and optional kernel symbol interning. Core flow is `ReadCycle() -> ReadAndProcessBatch() -> ProcessPagesForDataSource() -> ParsePagePayload() -> ParseEvent()/ParseField()`, with explicit handling for ring-buffer special record types, `__data_loc`, syscalls, kprobes, printk string pointers, inode/dev-id harvesting into `FtraceMetadata`, and compact sched buffering. Major risks are kernel ABI dependence and error tolerance complexity: parsing continues after page-level failures, some assumptions are architecture-conditional, and partial reads/zero lengths/format mismatches are surfaced as `FtraceParseStatus` rather than fatal termination.

## `sources/perfetto/src/traced/probes/ftrace/cpu_reader.h`
Declares `CpuReader`, reusable `ParsingBuffers`, `FtraceClockSnapshot`, lazy-proto `Bundler`, page-header parsing helpers, and the static parsing API used by tests and frozen-trace consumers. Important dependencies are `ProtoTranslationTable`, `FtraceMetadata`, `CompactSchedBuffer`, and `TraceWriter`; typed helpers encode kernel-native values into trace-friendly forms, including block-device translation and address mangling via metadata interning. Study note: the header exposes many static internals because this module is heavily unit-tested and shared between live and frozen trace-reading paths.
