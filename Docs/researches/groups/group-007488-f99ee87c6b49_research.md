## `sources/perfetto/src/kernel_utils/syscall_table_unittest.cc`
- Purpose: architecture-specific regression tests for `SyscallTable`, validating both ID→name and name→ID lookup behavior for `kArm64`, `kArm32`, `kX86_64`, and `kX86`.
- Important symbols: `SyscallTable`, `Architecture`, `kMaxSyscalls`, `GetById`, `GetByName`. Tests explicitly check missing entries returning `nullptr` or `std::nullopt`, and x86_64 duplicate-name handling (`sys_pwritev2` at IDs 328 and 547, name lookup resolving to 328).
- Dependencies/integration: depends on `src/kernel_utils/syscall_table.h` and gtest; this is the observable contract for the generated/static syscall tables used elsewhere in kernel event decoding.
- Risks/study notes: empty-string slots on x86_64 (`335`, `511`) are semantically distinct from `nullptr` missing slots; callers must not conflate “reserved/blank” with “out of range”.

## `sources/perfetto/src/perfetto_cmd/BUILD.gn`
- Purpose: build graph for Perfetto CLI binaries and their test/proto targets.
- Important configuration: defines executables `perfetto` and `trigger_perfetto`; reusable source sets `perfetto_cmd`, `trigger_perfetto_cmd`, `trigger_producer`, `bugreport_path`; generated proto target `protos_@TYPE@`; unit test target `unittests`.
- Dependencies/integration: `perfetto_cmd` pulls in tracing IPC consumer code, config/common protos, proto text conversion, and Android-only lazy loader support; `trigger_perfetto_cmd` is producer-side only. `assert_no_deps` blocks accidental `trace_processor` linkage and optionally Abseil linkage in standalone/generator builds.
- Risks/study notes: Android-specific source inclusion (`perfetto_cmd_android.cc`) means behavior differs materially by platform; the file also documents the intentional binary split between full CLI and restricted trigger-only helper.

## `sources/perfetto/src/perfetto_cmd/bugreport_path.h`
- Purpose: tiny inline path helper for bugreport trace cloning/saving.
- Important symbols: `GetBugreportTraceDir()` and `GetBugreportTracePath()`. Android platform builds use `/data/misc/perfetto-traces/bugreport`; non-Android falls back to `base::GetSysTempDir()` for tests only.
- Dependencies/integration: gated by `PERFETTO_BUILDFLAG(PERFETTO_OS_ANDROID)` and `PERFETTO_ANDROID_BUILD`; used by `perfetto_cmd` bugreport flows.
- Risks/study notes: non-Android path semantics are test-only and should not be treated as production behavior; callers implicitly rely on string concatenation and fixed filename `systrace.pftrace`.

## `sources/perfetto/src/perfetto_cmd/config.cc`
- Purpose: converts lightweight CLI flags into a `TraceConfig`.
- Important symbols: internal parsers `SplitValueAndUnit`, `ConvertValue`, `ConvertTimeToMs`, `ConvertSizeToKb`; exported `CreateConfigFromOptions`. Special category handling adds `android.surfaceflinger.frametimeline` for `gfx`, `linux.sys_stats` for `disk`, and separate `linux.ftrace` instance for `hyp`/`hypervisor`.
- Dependencies/integration: uses tracing core `TraceConfig`/`DataSourceConfig` plus generated `FtraceConfig` and `SysStatsConfig` protos. Produces the config that `perfetto_cmd` sends to traced when `--config` is not used.
- Risks/study notes: parsing is strict about units and trailing junk; empty string means zero for sizes/time in helper layer. Multiplication is unchecked, so very large user-provided magnitudes could overflow `uint64_t` before later narrowing to protobuf integer fields.

## `sources/perfetto/src/perfetto_cmd/config.h`
- Purpose: declares the lightweight config input struct and conversion API.
- Important symbols: `ConfigOptions` defaults (`time = "10s"`, `buffer_size = "32mb"`) and `CreateConfigFromOptions`.
- Dependencies/integration: only forward-declares `TraceConfig`; keeps CLI option parsing decoupled from full protobuf includes.
- Risks/study notes: structure intentionally models only a small subset of trace configuration, so callers needing advanced features must use full proto/pbtxt config paths.

## `sources/perfetto/src/perfetto_cmd/config_unittest.cc`
- Purpose: unit coverage for `CreateConfigFromOptions`.
- Important symbols/tests: validates time parsing across `ms/s/m/h`, size parsing across `kb/mb/gb`, empty/invalid inputs, default `write_into_file` behavior, and full-category expansion into serialized `FtraceConfig`.
- Dependencies/integration: parses the raw `ftrace_config_raw()` bytes back into generated proto objects, so tests cover both config composition and protobuf serialization format expectations.
- Risks/study notes: hypervisor handling is verified for both legacy `hyp` and newer `hypervisor` names; tests also assert ordering assumptions for data sources (`linux.ftrace` first, hypervisor instance second when both exist).

## `sources/perfetto/src/perfetto_cmd/main.cc`
- Purpose: thin executable entrypoint.
- Important symbols: `main(int argc, char** argv)` delegates directly to `perfetto::PerfettoCmdMain`.
- Dependencies/integration: links against `perfetto/ext/traced/traced.h`, which exports the library entrypoint used by the standalone binary.
- Risks/study notes: all real behavior lives in library code, making this file ABI/trampoline-only.

## `sources/perfetto/src/perfetto_cmd/packet_writer.cc`
- Purpose: serializes `TracePacket` slices into trace-stream-on-disk format.
- Important symbols: template `GetPreamble<...>()` writes protobuf field tag + length varints for `Trace.packet`; `PacketWriter::~PacketWriter()` flushes the `FILE*`; `WritePacket` emits preamble then packet slices.
- Dependencies/integration: depends on protozero varint helpers and `protos::pbzero::Trace::kPacketFieldNumber`; used by `perfetto_cmd` readback when traced returns packet streams instead of writing the file itself.
- Risks/study notes: write path assumes `FILE*` remains valid for writer lifetime and does not retry partial `fwrite` failures; destructor flushes but does not surface flush errors.

## `sources/perfetto/src/perfetto_cmd/packet_writer.h`
- Purpose: small wrapper around `FILE*` for writing one or many `TracePacket`s.
- Important symbols: `PacketWriter(FILE*)`, `WritePackets`, `WritePacket`.
- Dependencies/integration: consumes `perfetto::TracePacket` from tracing core and is embedded as `std::optional<PacketWriter>` inside `PerfettoCmd`.
- Risks/study notes: lifetime is manual and non-owning; method declaration names the parameter `packets` in singular `WritePacket`, a cosmetic inconsistency only.

## `sources/perfetto/src/perfetto_cmd/packet_writer_unittest.cc`
- Purpose: end-to-end serialization sanity test for `PacketWriter`.
- Important symbols: helper `CreateTracePacket` builds a `TracePacket` from generated proto serialization; test writes to temp file, rereads as `protos::gen::Trace`, and checks payload.
- Dependencies/integration: validates that concatenated length-delimited packets are parseable by the normal trace proto decoder, not just by custom readers.
- Risks/study notes: test covers only one packet and happy-path file I/O; it does not exercise multi-slice packets, multiple packets, or write failure handling.

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd.cc`
- Purpose: main CLI implementation for trace start/stop/query/attach/detach/clone/upload flows.
- Important symbols: `PerfettoCmd::ParseCmdlineAndMaybeDaemonize`, `ConnectToServiceAndRun`, `OnConnect`, `OnTraceData`, `ReadbackTraceDataAndQuit`, `FinalizeTraceAndExit`, clone helpers, and query rendering logic. Features include pbtxt parsing, notes injection, background-wait pipes, clone snapshot triggers, bugreport cloning, and output file management.
- Dependencies/integration: sits at the boundary between user CLI, `TraceConfig`, IPC consumer endpoint, Android stats logging, trigger producer mode, and `PacketWriter`. It also integrates with observable events for “all data sources started” and clone-trigger hits.
- Risks/study notes: this file contains substantial policy, not just plumbing. Notable sharp edges are extensive option exclusivity rules, platform-specific branches, intentional legacy behaviors (some service errors still exit successfully), and concurrency around snapshot cloning via secondary `PerfettoCmd` instances and shared `getopt` state.

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd.h`
- Purpose: declares `PerfettoCmd` and its state machine as a `Consumer` implementation.
- Important symbols: public two-phase API (`ParseCmdlineAndMaybeDaemonize`, `ConnectToServiceRunAndMaybeNotify`), IPC callbacks, bugreport/clone helpers, `WaitStatus`, and Android-only reporting helpers. Member state tracks output stream, trace config, attach/detach/clone mode, background wait, statsd logging, and snapshot threads.
- Dependencies/integration: ties together base task runner abstractions, IPC consumer client, trace config, packet writer, and Android stats atoms. `friend class PerfettoCmdlineUnitTest` exposes internal state to tests.
- Risks/study notes: move/copy semantics are implicit via owning members and weak pointer factory; snapshot support relies on secondary threads but keeps only one main-thread instance eligible for signal handling and clone orchestration.

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_android.cc`
- Purpose: Android-only extensions for incidentd and framework reporting plus config extraction from existing traces.
- Important symbols: `SaveTraceIntoIncidentOrCrash`, `ReportTraceToAndroidFramework`, `SaveOutputToIncidentTraceOrCrash`, `CreateUnlinkedTmpFile`, `ParseTraceConfigFromMmapedTrace`. `kTrustedUid = 9999` filters which embedded trace configs are trusted.
- Dependencies/integration: lazy-loads Android internal reporting APIs, uses `sendfile` for staging incident traces, consults trace packets via pbzero decoding, and reuses CLI UUID/statsd logging.
- Risks/study notes: trust model is explicit: only trace packets authored by traced’s UID may supply reusable trace config. `sendfile` loop is guarded by CPU-time timeout, not wall time; failures are fatal. The parser returns the first trusted `trace_config` packet it finds, not a merged view.

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_state.proto`
- Purpose: persistent/simple state schema for tracking upload timing and byte counts.
- Important symbols: `PerfettoCmdState` with global `first_trace_timestamp`, `last_trace_timestamp`, `total_bytes_uploaded`, and repeated `PerSessionState` entries keyed by `session_name`.
- Dependencies/integration: built into generated C++ via `perfetto_proto_library("protos_@TYPE@")`; presumably used by unseen persistence/reporting code, but only schema is visible here.
- Risks/study notes: proto2 optional fields mean absent vs zero is meaningful; field numbering inside `PerSessionState` is non-sequential in source order (`3` precedes `2`) but wire-compatible.

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_unittest.cc`
- Purpose: tests CLI parsing behaviors and Android trace-config extraction.
- Important symbols/tests: `ParseCmdline` helper exercises `--add-note` parsing, including empty values and values containing `=`. Android-only tests validate `ParseTraceConfigFromMmapedTrace` against invalid input, trusted/untrusted trace packets, and selecting only trusted embedded configs.
- Dependencies/integration: reaches into private `trace_config_` via friend access; reuses `PacketWriter` and generated trace protos to produce realistic trace files.
- Risks/study notes: tests document that notes without `=` are accepted with empty value, and that malicious earlier packets without `trusted_uid` must be ignored even if later trusted config exists.

## `sources/perfetto/src/perfetto_cmd/trigger_perfetto.cc`
- Purpose: minimal CLI for sending activation triggers without full tracing capabilities.
- Important symbols: `TriggerPerfettoMain`, local `PrintUsage`, `opterr = 0` to suppress getopt hard failures, and tolerant parsing of unknown options.
- Dependencies/integration: constructs `TriggerProducer` on a task runner and exits based on callback success. Designed for app-facing forward/backward compatibility.
- Risks/study notes: intentionally ignoring unknown arguments preserves API compatibility across Android versions but can hide user mistakes; trigger names are simply all non-option argv tail values.

## `sources/perfetto/src/perfetto_cmd/trigger_perfetto_main.cc`
- Purpose: thin entrypoint for `trigger_perfetto`.
- Important symbols: `main` forwards to `perfetto::TriggerPerfettoMain`.
- Dependencies/integration: mirrors `main.cc` pattern for the trigger-only binary.
- Risks/study notes: no standalone logic.

## `sources/perfetto/src/perfetto_cmd/trigger_producer.cc`
- Purpose: producer-side helper that connects to traced and fires triggers.
- Important symbols: constructor connects `ProducerIPCClient`, schedules 10s failure timeout, and stores a one-shot callback guard `issued_callback_`; `OnConnect` calls `ActivateTriggers`.
- Dependencies/integration: implements `Producer` only enough to satisfy IPC handshake; all data-source methods are `PERFETTO_DFATAL` because this producer should never be asked to produce trace data.
- Risks/study notes: success is reported immediately after posting a task following `ActivateTriggers`, not after service acknowledgment that triggers were acted on; disconnect callback is intentionally ignored.

## `sources/perfetto/src/perfetto_cmd/trigger_producer.h`
- Purpose: declaration of trigger-only `Producer`.
- Important symbols: constructor takes `TaskRunner`, completion callback, and borrowed trigger vector; overrides all `Producer` virtuals.
- Dependencies/integration: wraps a `TracingService::ProducerEndpoint` and weak pointer factory to manage async completion.
- Risks/study notes: trigger vector is borrowed, so caller must keep it alive for producer lifetime; interface comments make the intended one-shot nature explicit.

## `sources/perfetto/src/profiling/common/BUILD.gn`
- Purpose: build graph for shared profiling support libraries and tests.
- Important configuration: defines reusable source sets for unwind support, callstack trie/interner/interning output, proc helpers, producer authorization support, and profiler guardrails; `unittests` aggregates focused tests for these utilities.
- Dependencies/integration: common profiling code depends on base utilities, tracing core headers, `libunwindstack`, and package-list parsing from traced probes.
- Risks/study notes: this target cluster is the substrate for multiple profilers; the split between old `proc_utils` and newer `proc_cmdline` already exists in build topology.

## `sources/perfetto/src/profiling/common/callstack_trie.cc`
- Purpose: implements a global trie of interned callstacks with shared suffix structure.
- Important symbols: `CreateCallsite` overloads, `BuildInverseCallstack`, `IncrementNode`/`DecrementNode`, and `InternCodeLocation`. It interns mapping/build-id/function metadata and stores frames bottom-first despite libunwindstack delivering top-first.
- Dependencies/integration: relies on `Interner`, `unwindstack::FrameData`, and `base::StringSplitter`; downstream code uses node IDs as stable callstack intern IDs.
- Risks/study notes: node deletion is refcount-driven only if external callers use increment/decrement consistently. Frame cache equivalence is based on full interned frame data, but children lookup uses ordered `std::set` keyed on frame location.

## `sources/perfetto/src/profiling/common/callstack_trie.h`
- Purpose: declares callstack trie data structures plus `Mapping` and `Frame` value types.
- Important symbols: `Mapping` and `Frame` ordering/equality, nested `GlobalCallstackTrie::Node`, `ClearTrie`, and root node initialization with ID 1. Comments document the inverted tree layout and trace-processor dependency on root callsite ID being exactly `1`.
- Dependencies/integration: uses `unwindstack`, `Interner`, and custom `std::hash` specializations at file end so `Mapping`/`Frame` can be interned in unordered containers.
- Risks/study notes: `ClearTrie()` is explicitly incompatible with external node refcounting. Root ID as ABI-like contract is important: changing initialization order would break downstream parsing assumptions.

## `sources/perfetto/src/profiling/common/interner.h`
- Purpose: generic refcounted interning container that returns compact handle objects.
- Important symbols: `Interner<T>::Intern`, nested `Entry`, nested RAII handle `Interned`, and `entry_count_for_testing`. IDs start at `1` and are assigned only on first insertion.
- Dependencies/integration: requires `std::hash<T>` and `operator==` for `T`; heavily reused by callstack/mapping/frame interners.
- Risks/study notes: interned handle comparison is pointer-based, not value-based, which is fine because equal values share one entry. The free `swap` helper appears to take handles by value, so it is not a normal ADL swap implementation for lvalues; copy-and-swap assignment still works because member `swap(*this, other)` resolves via friendship and temporary copies.

## `sources/perfetto/src/profiling/common/interner_unittest.cc`
- Purpose: validates refcounting, move/copy semantics, deduplication, and ID behavior of `Interner<std::string>`.
- Important symbols/tests: basic lifetime cleanup, duplicate string coalescing, move/copy constructors/assignment, unique IDs for distinct values, and consecutiveness of assigned IDs.
- Dependencies/integration: serves as executable documentation for handle semantics expected by profiling interners.
- Risks/study notes: tests focus on strings only, so correctness for more complex `T` relies on hash/equality/order implementations in those types.

## `sources/perfetto/src/profiling/common/interning_output.cc`
- Purpose: incremental emission of interned profiling metadata into trace packets.
- Important symbols: `InterningOutputTracker::WriteFixedInterningsPacket`, `WriteMap`, `WriteFrame`, string writers by logical field type, `WriteCallstack`, `ClearHistory`. Uses bitflags to permit same underlying string ID to be emitted under multiple proto fields.
- Dependencies/integration: writes pbzero `InternedData`, `Mapping`, `Frame`, and `Callstack` messages, and depends on `GlobalCallstackTrie` for callstack reconstruction.
- Risks/study notes: ordering is deliberate: mappings before frames, frames before callstacks, because trace processor relies on that. Incremental state is per-tracker; if history is cleared at the wrong time, downstream consumers need packet sequence reset semantics to remain correct.

## `sources/perfetto/src/profiling/common/interning_output.h`
- Purpose: declaration of the incremental interning emission helper.
- Important symbols: output methods, `IsCallstackNew`, `ClearHistory`, and `HeapprofdNextIndexMutable` for a separate monotonically increasing heap-profiler index.
- Dependencies/integration: sits between common interning structures and `TraceWriter`/pbzero encoding.
- Risks/study notes: comments note `next_index_` is orthogonal to the rest of incremental state, so blindly clearing all tracker state may be semantically wrong for heapprofd callers.

## `sources/perfetto/src/profiling/common/proc_cmdline.cc`
- Purpose: robust `/proc/<pid>/cmdline` reader and glob matcher with explicit handling of malformed kernel/userspace cmdlines.
- Important symbols: `ReadProcCmdlineForPID`, `FindBinaryName`, `MatchGlobPattern`. Matching uses full cmdline when pattern begins with `/`, otherwise binary-name-only matching.
- Dependencies/integration: uses `base::OpenFile`, direct `read`, `memchr`/`memrchr`, and `fnmatch`; newer profiler code can use this instead of older normalization logic.
- Risks/study notes: deliberately best-effort: malformed or rewritten cmdlines still produce empty or degraded strings instead of early hard failures. Read size is capped at 511 bytes, so long cmdlines truncate and matching semantics degrade accordingly.

## `sources/perfetto/src/profiling/common/proc_cmdline.h`
- Purpose: public header for the newer glob-aware cmdline helpers.
- Important symbols: the three helper declarations and usage comments describing argv0/binname extraction flow.
- Dependencies/integration: namespaced under `profiling::glob_aware` to coexist with older `proc_utils` behavior during migration.
- Risks/study notes: header itself documents semantic transition; callers must pass non-null pointers/C strings but empty strings are allowed.

## `sources/perfetto/src/profiling/common/proc_cmdline_unittest.cc`
- Purpose: tests cmdline parsing and matching edge cases.
- Important symbols/tests: covers plain names, absolute paths with args, processes that rewrite spaces instead of NULs, empty/degenerate cmdlines, and absolute-vs-relative glob semantics.
- Dependencies/integration: codifies the intended distinction between full-path patterns and basename patterns.
- Risks/study notes: test expectations show that `"./top"` matches `"top"` but not `"./top"` because relative-path matching still uses basename mode unless pattern starts with `/`.

## `sources/perfetto/src/profiling/common/proc_utils.cc`
- Purpose: older profiling process helpers for `/proc` enumeration, status parsing, cmdline normalization, and PID filtering.
- Important symbols: `ReadStatus`, `GetRssAnonAndSwap`, `RemoveUnderAnonThreshold`, `GetUids`, `NormalizeCmdLine`, `NormalizeCmdlines`, `GetCmdlineForPID`, `FindAllProfilablePids`, `FindPidsForCmdlines`, and glob-aware bridge `FindPidsForCmdlinePatterns`.
- Dependencies/integration: used by profilers and guardrails; partially delegates to newer `proc_cmdline` for pattern matching while keeping older exact-normalized-cmdline flows.
- Risks/study notes: normalization strips path and anything after `@` in argv0, which intentionally collapses Android service version suffixes but can also erase meaningful distinctions. Error handling is mixed best-effort/logging rather than strongly typed.

## `sources/perfetto/src/profiling/common/proc_utils.h`
- Purpose: declares profiling `/proc` utilities and the `Uids` struct.
- Important symbols: template `ForEachPid`, status/cmdline helpers, PID discovery APIs, and temporary `glob_aware` wrapper namespace.
- Dependencies/integration: exposes both old exact-cmdline and newer glob-aware search paths to profiler implementations.
- Risks/study notes: `ForEachPid` is inline/template and directly scans `/proc`; callers inherit its behavior of silently skipping non-numeric directory entries and logging fatal/error only if `/proc` cannot be opened.

## `sources/perfetto/src/profiling/common/proc_utils_unittest.cc`
- Purpose: unit tests for old cmdline normalization, PID enumeration, RSS/swap parsing, and UID parsing.
- Important symbols/tests: checks `NormalizeCmdLine` on path/`@`/slash/NUL edge cases, `FindAllProfilablePids` via forked child, and parsers for `RssAnon`/`VmSwap` and `Uid:` lines.
- Dependencies/integration: validates helper behavior against actual `/proc`-like data snippets and a real temporary child process.
- Risks/study notes: tests demonstrate that malformed status strings produce `std::nullopt`, and that normalization failure is reported as `-1` when no NUL terminator is found.

## `sources/perfetto/src/profiling/common/producer_support.cc`
- Purpose: authorization policy for whether a profiling producer may target a given UID/app.
- Important symbols: `CanProfile`, `CanProfileAndroid`, helpers `FindInPackagesList` and `AllPackagesProfileableByTrustedInitiator`. Android user builds distinguish platform UIDs, app UIDs, SDK sandbox UIDs, isolated UIDs, installer constraints, and session initiator trust level.
- Dependencies/integration: consumes `DataSourceConfig::session_initiator()`, Android build props, and `packages.list` parsing from traced probes.
- Risks/study notes: logic is intentionally conservative for isolated processes: trusted initiator may profile them only if every package is profileable/debuggable. Non-Android or non-platform builds bypass these checks entirely.

## `sources/perfetto/src/profiling/common/producer_support.h`
- Purpose: declaration of profiler authorization helpers.
- Important symbols: `CanProfile` and testable `CanProfileAndroid`.
- Dependencies/integration: keeps callers independent from package-list parser details while allowing unit tests to inject build type and package list path.
- Risks/study notes: API surface is small but policy-heavy; subtle behavior comes from `DataSourceConfig::session_initiator()` and caller-provided `installed_by` filters.

## `sources/perfetto/src/profiling/common/producer_support_unittest.cc`
- Purpose: tests Android profiling authorization matrix.
- Important symbols/tests: covers userdebug bypass, debuggable apps, profileable/profileable-from-shell flags, installer constraints, multi-user UID offsets, SDK sandbox mapping, and isolated process conservative rules.
- Dependencies/integration: synthesizes `packages.list` lines and `DataSourceConfig` initiator values to verify policy without platform services.
- Risks/study notes: tests document the security contract better than the header: trusted-system vs shell initiators differ materially, especially on user builds.

## `sources/perfetto/src/profiling/common/profiler_guardrails.cc`
- Purpose: runtime CPU and memory guardrail enforcement for profiler daemons.
- Important symbols: `GetCputimeSecForCurrentProcess`, `ProfilerMemoryGuardrails`, `ProfilerCpuGuardrails`, and `GuardrailConfig` consumers `IsOverMemoryThreshold` / `IsOverCpuThreshold`.
- Dependencies/integration: CPU time comes from `/proc/self/stat` via `ReadProcStat`; memory comes from `GetRssAnonAndSwap` over `/proc/self/status`. Intended to shut profilers down when resource budgets are exceeded.
- Risks/study notes: CPU guardrail assumes a valid starting CPU sample exists and `PERFETTO_CHECK`s otherwise; memory guardrails silently disable themselves if usage cannot be read.

## `sources/perfetto/src/profiling/common/profiler_guardrails.h`
- Purpose: declarations for resource guardrail helpers and config struct.
- Important symbols: `GuardrailConfig` (`cpu_guardrail_sec`, `cpu_start_secs`, `memory_guardrail_kb`), `ProfilerCpuGuardrails`, and `ProfilerMemoryGuardrails`.
- Dependencies/integration: exposed to profiling daemons that periodically re-evaluate self-resource usage.
- Risks/study notes: configuration uses optional start time for CPU, reflecting that CPU deltas are relative, not absolute; callers must seed it correctly.

## `sources/perfetto/src/profiling/common/profiler_guardrails_unittest.cc`
- Purpose: verifies CPU and memory threshold calculations using synthetic `/proc` content.
- Important symbols/tests: uses temp files with realistic `/proc/self/stat` and `/proc/self/status` payloads to check exceeded/non-exceeded cases.
- Dependencies/integration: tests the parsing and threshold logic without needing actual process load.
- Risks/study notes: CPU tests depend on host `sysconf(_SC_CLK_TCK)` conversion, matching production logic.

## `sources/perfetto/src/profiling/common/unwind_support.cc`
- Purpose: low-level libunwindstack adapters for reading target memory/maps and managing unwind metadata.
- Important symbols: `StackOverlayMemory`, `FDMemory`, `FDMaps`, `UnwindingMetadata`, and `StringifyLibUnwindstackError`. `FDMaps::Parse` marks non-ashmem `/dev/` mappings as device maps; Android-only methods lazily create JIT/Dex helpers.
- Dependencies/integration: bridges Perfetto file abstractions with libunwindstack’s `Memory`/`Maps` APIs; used by profiling daemons during remote unwinding.
- Risks/study notes: `StringifyLibUnwindstackError` lacks a default/fallback return, so new enum values would create undefined behavior unless compiler diagnostics catch it. `StackOverlayMemory` only serves reads fully contained in the overlay range.

## `sources/perfetto/src/profiling/common/unwind_support.h`
- Purpose: declarations for unwinding support classes and metadata container.
- Important symbols: move-enabled `FDMaps`, `FDMemory`, `StackOverlayMemory`, `UnwindingMetadata`, and `StringifyLibUnwindstackError`.
- Dependencies/integration: directly exposes libunwindstack types and Android-only JIT/Dex helpers, making this header part of the profiler/unwinder boundary.
- Risks/study notes: `UnwindingMetadata` owns mutable state like `reparses` and `last_maps_reparse_time`; callers need to manage reparsing cadence externally.

## `sources/perfetto/src/profiling/memory/BUILD.gn`
- Purpose: build graph for heapprofd daemon, clients, preload libraries, support libraries, tests, fuzzers, and benchmarks.
- Important configuration: gates on `enable_perfetto_heapprofd`; defines `heapprofd`, `heapprofd_main`, Android-only `heapprofd_client` and bionic hook exports, standalone/preload clients, shared wire/ring-buffer/client/daemon libraries, unit/integration tests, and fuzzers. Async-safe logging flags are carefully applied for code injected into arbitrary processes.
- Dependencies/integration: daemon depends on common profiling utilities (`callstack_trie`, `interning_output`, `producer_support`, `profiler_guardrails`, `unwind_support`) plus profiling config/trace protos and IPC producer code.
- Risks/study notes: this file captures critical platform split: Android in-process client code must avoid allocating/logging unsafely, while standalone/Linux preload variants use different factories and linker version scripts.

## `sources/perfetto/src/profiling/memory/bookkeeping.cc`
- Purpose: heap allocation bookkeeping keyed by allocation address and aggregated by interned callstack.
- Important symbols: `HeapTracker::RecordMalloc`, `RecordOperation`, `CommitOperation`, and testing helpers `GetSizeForTesting`, `GetMaxForTesting`, `GetMaxCountForTesting`. It caches frames by `loc.pc`, interns callstacks through `GlobalCallstackTrie`, and uses sequence numbers to reconcile out-of-order malloc/free streams.
- Dependencies/integration: depends on `callstack_trie` interned frames/nodes and maintains per-callstack aggregate structures defined in the unseen header. Commit path distinguishes allocation commits from frees using `sequence_number` ordering and pending-op buffering.
- Risks/study notes: frame cache keyed only by program counter assumes PC uniquely determines full frame metadata in this context; if build ID or mapping details changed for the same PC, cache reuse could become stale. Sequence-number reconciliation intentionally “pretends” overwritten allocations freed at commit boundary, so temporal accuracy is traded for consistent aggregate state.
