## `sources/perfetto/src/trace_redaction/redact_process_events.cc`
- Purpose: transforms `TracePacket.ftrace_events`, selectively preserving or rewriting process-related ftrace payloads while copying unrelated packet fields through unchanged.
- Key flow: `Transform` validates `Context.timeline`, `Context.package_uid`, and packet bytes; `OnFtraceEvents` iterates bundle events with shared CPU and a reusable `shared_comm`; `OnFtraceEvent` dispatches to handlers for `sched_process_free`, `task_newtask`, `task_rename`, `print`, `suspend_resume`, and `sched_blocked_reason`.
- Redaction behavior: `OnProcessFree` and `OnNewTask` require full required-field presence, gate on `filter_->Includes(context, ts, pid)`, then call `modifier_->Modify(context, ts, cpu, &pid, shared_comm)` before serializing. `OnProcessRename` uses task-level pid if present, otherwise outer event pid, redacts both old/new comm strings separately, and intentionally omits task-level pid from output. `OnPrint` only filters, never modifies. `OnSuspendResume` hardcodes a 3-item action allowlist before applying the pid filter. `OnSchedBlockedReason` filters using inner `sched_blocked_reason.pid()` rather than outer event pid.
- Dependencies/integration: depends on `PidCommModifier`, `PidFilter`, `ProcessThreadTimeline` semantics, `proto_util::AppendField`, and pbzero decoders for ftrace/power/sched/task protos. It is used in `TraceRedactor` twice: once for comm clearing and once during thread merging.
- Risks/study notes: event shells are preserved even when inner payloads are dropped, so downstream cleanup relies on `DropEmptyFtraceEvents`; rename pid compatibility is tied to bug comment `b/407810213`; suspend allowlist is intentionally not context-driven yet; several validation errors assume upstream `VerifyIntegrity` has already enforced timestamp/pid presence on outer ftrace events.

## `sources/perfetto/src/trace_redaction/redact_process_events.h`
- Purpose: declares `RedactProcessEvents`, a `TransformPrimitive` for process-oriented ftrace payloads.
- Important symbols: templated `emplace_modifier` and `emplace_filter` install concrete `PidCommModifier` / `PidFilter` implementations; private helpers mirror the per-event handlers in the `.cc`.
- Dependencies: includes `redact_sched_events.h` to reuse `PidFilter`/`PidCommModifier`-related types via shared redaction infrastructure, plus `trace_redaction_framework.h` for `Context` and primitive base class.
- Integration role: designed to be parameterized differently across pipeline stages without changing logic.
- Study notes/risk: comments document supported message kinds and note that `print` supports filtering only; header-level API makes it easy to misconfigure by forgetting to install `modifier_` or `filter_`, leaving only debug-check protection.

## `sources/perfetto/src/trace_redaction/redact_process_events_unittest.cc`
- Purpose: unit-tests filtering and modification behavior for `task_newtask`, `sched_process_free`, `task_rename`, `print`, `suspend_resume`, and `sched_blocked_reason`.
- Coverage highlights: verifies hard preconditions (`package_uid`, `timeline`, non-null packet), tests both `ClearComms` and `ConnectedToPackage`, exercises rename pid permutations where pid may appear on outer event and/or inner task, and checks that dropped inner payloads leave outer events intact.
- Integration assumptions: uses `ProcessThreadTimeline` test fixtures with carefully chosen open/close events; several tests explicitly document invalid-but-useful timelines to stress edge behavior, especially around `sched_process_free` inclusive/exclusive semantics.
- Risks/study notes: tests encode current implementation details such as “event remains, inner message removed” and fixed suspend allowlist behavior; those would need updates if future transforms start deleting whole ftrace events earlier.

## `sources/perfetto/src/trace_redaction/redact_process_trees.cc`
- Purpose: filters `TracePacket.process_tree` entries by pid/tid connectivity to the target package, then applies a `ProcessTreeModifier`.
- Key flow: `Transform` requires `package_uid`, `timeline`, and `synthetic_process`; locates `process_tree`, copies all non-tree fields unchanged, and passes packet timestamp plus tree bytes into `OnProcessTree`.
- Important symbols: `ProcessTreeDoNothing` is a no-op modifier; `ProcessTreeCreateSynthThreads` appends one synthetic process named `"Other-Processes"` plus one synthetic thread per remaining synthetic tid, naming them `"cpu-<tid>"`.
- Dependencies/integration: uses `PidFilter`-style inclusion indirectly via `filter_->Includes`; integrates with synthetic-thread generation in the broader pipeline so redacted traces still retain non-target CPU activity attribution.
- Risks/study notes: code assumes `TracePacket.timestamp` has been verified upstream; synthetic thread insertion depends on `Context.synthetic_process` being populated correctly and can duplicate data across repeated process-tree packets if used naïvely.

## `sources/perfetto/src/trace_redaction/redact_sched_events.cc`
- Purpose: rewrites scheduling-related ftrace data, handling both normal `event` messages and packed `compact_sched` encoding.
- Key pieces: `InternTable` deduplicates/extends compact-sched comm strings in a fixed backing array; `Transform` validates `timeline`, `package_uid`, `modifier_`, `waking_filter_`; `OnFtraceEventSwitch` always preserves switch events but may rewrite `prev/next_pid` and `prev/next_comm`; `OnFtraceEventWaking` may drop waking payloads entirely based on wakee pid filter.
- Compact sched logic: `OnCompSchedSwitch` rewrites packed `switch_next_pid` and `switch_next_comm_index` while passing through untouched packed fields as opaque blobs; `OnCompactSchedWaking` filters associative-array rows and repairs delta timestamps via a bucket so dropped rows do not distort downstream absolute times.
- Dependencies/integration: depends on `protozero::PackedVarInt`, pbzero sched protos, `PidCommModifier`, `PidFilter`, and shared `proto_util`. Used twice in the redaction pipeline: first for comm clearing, later for thread merging pid rewrites.
- Risks/study notes: `InternTable` has a fixed `4096 * 16` char budget and returns `-1` on overflow; compact-sched parsing is strict about parallel packed-array lengths; waking only considers wakee pid, leaving outer waker pid untouched for separate transforms.

## `sources/perfetto/src/trace_redaction/redact_sched_events.h`
- Purpose: declares schedule-event redaction plus the compact-sched `InternTable`.
- Important symbols: `InternTable::Push/Find/values`, `RedactSchedEvents::emplace_modifier`, and `emplace_waking_filter`.
- Dependencies: relies on `filtering.h`, `modify.h`, `trace_redaction_framework.h`, and pbzero sched/ftrace bundle types.
- Integration role: exposes only waking filter configuration; switch events are always rewritten, while waking events can be filtered away by not populating the parent payload.
- Study notes/risk: `InternTable` stores `std::string_view`s into its internal char array, so lifetime is tightly bound to the table object; no public setter exists for a distinct switch filter because switch redaction is modifier-only.

## `sources/perfetto/src/trace_redaction/redact_sched_events_integrationtest.cc`
- Purpose: integration test against real trace data to ensure switch comm redaction preserves names only for expected target-package tids.
- Setup: pipeline includes `FindPackageUid`, `CollectTimelineEvents`, and a single `RedactSchedEvents` configured with `ClearComms` and `AllowAll` waking filter; expected pid-to-name map is hardcoded from SQL comments over the fixture trace.
- Assertions: iterates redacted trace with pbzero decoders, checks every `sched_switch` `prev_comm` and `next_comm`; if pid is in expected map name must match, otherwise comm must be empty.
- Study notes/risk: test depends on stable fixture contents and thread naming in the trace; it validates integration with timeline collection rather than unit-level handler behavior.

## `sources/perfetto/src/trace_redaction/redact_sched_events_unittest.cc`
- Purpose: comprehensive unit tests for switch, compact-sched switch, waking ftrace events, and compact-sched waking filtering/timestamp repair.
- Coverage highlights: confirms `ClearComms` only clears non-target comms; `ChangePidTo<>` verifies pid rewriting for non-target wakees/switch targets; compact-sched tests verify intern-table growth, retention of shared comms, and rewriting of packed pid arrays.
- Important behavioral tests: compact waking tests validate associative-array row filtering and the timestamp “bucket” repair when rows are removed, including thrashing keep/drop patterns.
- Study notes/risk: many tests encode low-level implementation details of packed representation and current merge/redaction rules; changing how compact sched is normalized would likely require broad test rewrites.

## `sources/perfetto/src/trace_redaction/redactor_clock_converter.cc`
- Purpose: wraps trace processor clock synchronization for redaction-time timestamp normalization into the chosen trace clock domain.
- Key symbols: `RedactorClockSynchronizerListenerImpl` converts invalid snapshot events into hard failures but treats cache misses as OK; `RedactorClockConverter` defaults trace time state to boottime, lazily sets `primary_trace_clock_` in `GetTraceClock`, stores per-sequence default clocks, and exposes `AddClockSnapshot` / `ConvertToTrace`.
- Dependencies/integration: built on `trace_processor::ClockSynchronizer`, `TraceTimeState`, `ClockId`, and `BuiltinClock`; meant for transforms/builders that need timestamps aligned with `ProcessThreadTimeline`.
- Risks/study notes: only `kPerfDataSource` has a global default (`MONOTONIC_RAW`); unknown or unset datasource clocks are hard errors; conversion failure is surfaced as status rather than persisted diagnostics.

## `sources/perfetto/src/trace_redaction/redactor_clock_converter.h`
- Purpose: declares the clock-conversion helper used by the redaction framework context.
- Important symbols: `DataSourceType` enum, per-sequence `SequenceClocks` cache, aliases for `SequenceId`, `ClockId`, and `ClockTimestamp`.
- Dependencies: uses `base::FlatHashMap`, `status_or`, and trace processor clock sync types.
- Integration role: embedded in `Context` so collectors can register snapshots/defaults and later transforms can request normalized timestamps.
- Study notes/risk: current enum has only `kPerfDataSource` and `kUnknown`, so new datasource support requires code changes in both global default mapping and packet collection paths.

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.cc`
- Purpose: trims `ProcessTree` packets down to processes/threads connected to the target package, leaving unrelated non-process-tree packet fields unchanged.
- Key flow: local helpers decode process/thread records and query `timeline.PidConnectsToUid(ts, pid_or_tid, package)`; `Transform` requires `package_uid` and `timeline`, reads packet timestamp, copies only matching `processes`/`threads`, and passes all other process-tree fields through.
- Dependencies/integration: uses pbzero `ProcessTree` decoders and is typically paired with `AddSythThreadsToProcessTrees` so reduced process trees still include synthetic CPU carrier threads.
- Risks/study notes: helper name typo `ShoudCopyThreadToProcessTree` is cosmetic only; process and thread selection is timestamp-sensitive and assumes upstream integrity verification guaranteed packet timestamps.

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees.h`
- Purpose: declares the simple `ReduceThreadsInProcessTrees` transform primitive.
- Dependencies: only needs `trace_redaction_framework.h` and `base::Status`.
- Integration role: intentionally minimal API because all policy comes from `Context.package_uid` and `Context.timeline`.
- Study notes/risk: no configurable filter/modifier hooks here; if alternative inclusion policies are needed, this class would require extension or replacement.

## `sources/perfetto/src/trace_redaction/reduce_threads_in_process_trees_integrationtest.cc`
- Purpose: end-to-end test for process-tree reduction plus synthetic-thread insertion on a real trace.
- Setup: pipeline runs `FindPackageUid`, `CollectTimelineEvents`, `CollectSystemInfo`, `BuildSyntheticThreads`, `ReduceThreadsInProcessTrees`, and `AddSythThreadsToProcessTrees`.
- Assertions: helper functions decode all process-tree packets and collect pids/tids across the trace; tests check redacted counts and presence of target pid `7105` plus synthetic pid `4194305`.
- Risks/study notes: comments explicitly call out current duplication bugs/TODOs, where synthetic process and threads are inserted into every process-tree packet instead of once; tests currently lock in those repeated counts.

## `sources/perfetto/src/trace_redaction/scrub_process_stats.cc`
- Purpose: filters `TracePacket.process_stats.processes` down to pids included by a configured `PidFilter`.
- Key flow: early-exits without reserialization if no `process_stats` field exists; otherwise requires `package_uid` and `timeline`, reads packet timestamp, copies all non-process entries unchanged, and appends only accepted `ProcessStats::Process` messages.
- Dependencies/integration: relies on upstream verification for the presence of packet timestamp when `process_stats` exists; used in `TraceRedactor` with `ConnectedToPackage`.
- Risks/study notes: `OnProcess` uses `PERFETTO_DCHECK` rather than status error for missing pid, so malformed packets depend on debug builds or prior integrity checks to surface cleanly.

## `sources/perfetto/src/trace_redaction/scrub_process_stats.h`
- Purpose: declares the `ScrubProcessStats` transform.
- Important symbols: `emplace_filter` installs the `PidFilter` implementation; private helpers split packet-level and process-entry-level work.
- Dependencies: pulls `PidFilter` indirectly from `redact_sched_events.h`, plus `trace_redaction_framework.h`.
- Integration role: reusable filter-only primitive for process stats, with no comm/pid rewriting support.
- Study notes/risk: like other transforms, correct setup depends on caller installing `filter_`; header comments do not restate that invariant.

## `sources/perfetto/src/trace_redaction/scrub_process_stats_integrationtest.cc`
- Purpose: validates that process-stats redaction keeps only stats rows for the target package in a real trace.
- Setup: pipeline is intentionally small: `CollectTimelineEvents` plus `ScrubProcessStats` with `ConnectedToPackage`; `package_uid` is set directly from fixture constant.
- Assertions: `VerifyTraceStats` hardcodes the original trace pid set as a canary against fixture drift; `OnlyKeepsStatsForPackage` expects exactly one remaining pid (`7105`) after redaction.
- Risks/study notes: because the canary enumerates many exact pids, any fixture update will require manual list maintenance before the behavior-specific test can pass again.

## `sources/perfetto/src/trace_redaction/trace_processor_integrationtest.cc`
- Purpose: validates that a fully redacted trace remains queryable by trace processor and exhibits expected high-level semantics.
- Main checks: after running default `TraceRedactor`, SQL queries confirm only the target package remains in `package_list`, synthetic CPU threads count matches CPU count, process list is reduced to pid `0`, pid `1`, a nameless zygote ghost, target process, and synthetic `"Other-Processes"`.
- Before/after comparisons: helper fixture loads both original and redacted traces into trace processor; tests ensure all target-package thread tids are preserved and exactly one nameless zygote remains referenced as the parent of the target app.
- Risks/study notes: comments document assumptions about single app instance and zygote behavior; test `CreatesThreadForEachCPU` appears to mistakenly read `threads.Get(0)` for both thread and CPU counts, so it may not actually compare the two query results.

## `sources/perfetto/src/trace_redaction/trace_redaction_framework.cc`
- Purpose: trivial implementation file defining virtual destructors and default no-op lifecycle hooks for the primitive base classes.
- Important symbols: `CollectPrimitive::Begin/End` return `OkStatus`, enabling collectors that do not need setup/teardown.
- Integration role: keeps vtables out of headers and provides uniform extension points for the redaction pipeline.
- Study notes/risk: no logic beyond lifecycle scaffolding.

## `sources/perfetto/src/trace_redaction/trace_redaction_framework.h`
- Purpose: core framework header defining redaction `Context`, primitive base classes, and helper structs for system/synthetic process state.
- Important symbols/configuration: `NormalizeUid`, `SystemInfo` synthetic tid/cpu tracking, `SyntheticProcess`, `Context::TracePacketMask`, `Context::FtraceEventMask`, `suspend_result_allow_list`, `timeline`, frame-cookie collections, `system_info`, `synthetic_process`, and `clock_converter`.
- Integration role: central contract between collectors, builders, and transforms. Comments explain the three pipeline phases and why state lives in `Context` instead of primitives.
- Dependencies: process/thread timeline, frame-cookie handling, `RedactorClockConverter`, pbzero `TracePacket`, flat sets, bitsets, and ownership-heavy `std::unique_ptr` state.
- Risks/study notes: many invariants are comment-only, especially uid normalization discipline and timeline mode transitions; misuse can silently produce undefined behavior because several transforms rely on prior builders/collectors rather than local revalidation.

## `sources/perfetto/src/trace_redaction/trace_redaction_integration_fixture.cc`
- Purpose: shared test fixture implementation for redaction integration tests.
- Key behavior: constructor defaults source trace to `test/data/trace-redaction-general.pftrace`; `Redact` invokes `TraceRedactor::Redact` and tracks the output temp file only on success; `LoadOriginal`/`LoadRedacted` read raw trace bytes; `CreateTraceProcessor` builds and EOF-finalizes a trace processor from in-memory bytes.
- Dependencies/integration: uses `TmpDirTree`, `ReadFile`, and trace processor parser APIs; widely reused by integration tests in this subset.
- Risks/study notes: failure in parsing/redaction produces `nullptr`/error statuses without additional diagnostics; fixture design encourages tests to share one canonical trace, which comments already flag as brittle.

## `sources/perfetto/src/trace_redaction/trace_redaction_integration_fixture.h`
- Purpose: declares the shared integration-test helper.
- Important symbols: `SetSourceTrace`, `Redact`, `LoadOriginal`, `LoadRedacted`, `CreateTraceProcessor`, and fixture constants `kSomePackageName` / `kSomePackageUid`.
- Integration role: standardizes temp-file handling and source-trace management across redaction tests.
- Study notes/risk: class name contains a persistent typo `Fixure`; tests depending on default trace/package constants inherit that fixture coupling unless they explicitly override them.

## `sources/perfetto/src/trace_redaction/trace_redactor.cc`
- Purpose: orchestrates full trace redaction by mmap-loading the source trace, running collectors, builders, and per-packet transforms, then writing a new trace file.
- Pipeline mechanics: `Collect` runs every collector over every packet with `Begin/End`; `Redact` then executes all builders once; `Transform` serializes each surviving packet back into a one-packet `Trace` wrapper before appending to the destination file.
- Default pipeline assembly in `CreateInstance`: optional `VerifyIntegrity`; collectors for package uid, timeline, frame cookies, system info, clocks; builders for frame-cookie reduction, synthetic threads, allowlists; transforms for broadphase filtering, ftrace filtering, frame filtering, package pruning, perf pruning, process stats scrubbing, two-stage sched/process redaction, thread merging, process-tree reduction/addition, and final empty-ftrace cleanup.
- Dependencies/integration: tightly couples the primitive ordering; uses `ScopedMmap`, `TraceBlobView`, `protozero::HeapBuffered`, and many redaction components from neighboring files.
- Risks/study notes: ordering is semantically significant and documented inline; `Transform` stops applying further transforms once a packet becomes empty; `Build` is declared in the header but the `.cc` currently inlines builder execution inside `Redact` instead of calling a separate method.

## `sources/perfetto/src/trace_redaction/trace_redactor.h`
- Purpose: declares the `TraceRedactor` coordinator and its primitive-registration API.
- Important symbols: `emplace_collect`, `emplace_build`, `emplace_transform`, `Config{verify=true}`, and `CreateInstance`.
- Integration role: acts as a lightweight pipeline container; callers can assemble custom pipelines or use the default factory.
- Dependencies: owns vectors of primitive base-class pointers and works on `trace_processor::TraceBlobView`.
- Study notes/risk: header documents a private `Build(Context*)` method, but visible implementation does not define/use it as a separate step; template registration does no compile-time concept checking beyond required inheritance at instantiation.

## `sources/perfetto/src/trace_redaction/verify_integrity.cc`
- Purpose: preflight collector that rejects malformed or privacy-risky traces before other collectors/builders/transforms operate.
- Checks performed: every packet must have `trusted_uid <= Context::kMaxTrustedUid`; ftrace bundles must not report lost events, errors, missing CPU, or legacy `ftrace_clock`; every ftrace event must have timestamp and pid; packets carrying `process_tree` or `process_stats` must have packet timestamps; `trace_stats` and each `buffer_stats` are rejected on failed flushes, patch failures, ABI violations, or writer packet loss.
- Dependencies/integration: runs as a `CollectPrimitive` but deliberately does not populate `Context`; added first in `TraceRedactor::CreateInstance` when `Config.verify` is enabled.
- Risks/study notes: the lost-events check redundantly tests `events.has_lost_events() && events.has_lost_events()` rather than inspecting the boolean value; behavior is intentionally strict and will reject traces that other tools might partially salvage.

## `sources/perfetto/src/trace_redaction/verify_integrity.h`
- Purpose: declares the integrity-verification collector.
- Important symbols: override of `Collect`, plus helper methods `OnFtraceEvents`, `OnFtraceEvent`, `OnTraceStats`, and `OnBufferStats`.
- Integration role: formalizes the “validate before collect/build/transform” stage while still fitting into the collector interface.
- Study notes/risk: include order is slightly unusual because `trace_redaction_framework.h` precedes the include guard, but the file remains functionally standard.

## `sources/perfetto/src/trace_redaction/verify_integrity_unittest.cc`
- Purpose: unit tests the preflight validation rules for packet uid, ftrace structure, process tree/stats timestamps, and trace/buffer stats failure conditions.
- Coverage highlights: distinguishes valid system/trusted uids from invalid large uids, verifies mandatory CPU/pid/timestamp checks, and tests both boolean and numeric “failure count” style trace stats fields.
- Integration role: serves as executable specification for which malformed packets should abort redaction.
- Risks/study notes: one test named `ValidPacketFtraceBundleHasNoLostEvents` still expects failure because the bundle lacks required CPU, illustrating that test names may capture only one dimension of validity.

## `sources/perfetto/src/tracebox/BUILD.gn`
- Purpose: GN build target for the standalone `tracebox` executable.
- Configuration: guarded by `assert(perfetto_build_standalone)`; always links tracing service/client components and conditionally adds `traced/probes` and `profiling/perf:traced_perf_main` based on feature flags.
- Integration role: packages multiple applets into one binary for manual or autostart operation.
- Study notes/risk: build composition depends on `enable_perfetto_traced_probes` and `enable_perfetto_traced_perf`, so runtime applet availability varies by build.

## `sources/perfetto/src/tracebox/tracebox.cc`
- Purpose: implements a multi-applet launcher that can act as `traced`, `traced_probes`, `traced_perf`, `perfetto`, `trigger_perfetto`, or `websocket_bridge`, or run in autostart mode that spawns the needed services around `perfetto` CLI execution.
- Important symbols: `Applet` table `g_applets`, `PrintUsage`, `PrintTraceboxUsage`, and `TraceboxMain`. Manual mode dispatches based on `argv[0]` or `argv[1]`; autostart mode optionally strips `--system-sockets`, otherwise synthesizes process-unique socket names and exports them via environment variables.
- Integration/dependencies: uses `base::Subprocess`, `Pipe`, `SetEnv`, traced service entrypoints, `PerfettoCmd`, and platform buildflags. On non-Windows it synchronizes startup via notify pipes and arranges process groups so Ctrl-C hits the CLI but not the daemons directly.
- Risks/study notes: autostart is platform-limited; startup failure handling is fatal once child notify messages differ from `"1"`; the comment about daemonization includes a typo (`damonized`) but describes an important ownership model where background CLI owns subprocess lifetime.

## `sources/perfetto/src/traceconv/BUILD.gn`
- Purpose: GN build graph for `traceconv` binaries, libraries, wasm target, and integration tests.
- Important configuration: `traceconv` executable is `testonly`; modular source sets split `utils`, `pprofbuilder`, `lib`, `main`, and public `traceconv_lib`; wasm build is gated by `enable_perfetto_ui`; integration tests are gated by `enable_perfetto_integration_tests`.
- Dependencies: pulls in trace descriptors, trace processor, symbolization/deobfuscation helpers, gzip/tar/protozero utilities, and optional zlib.
- Integration role: exposes both command-line and embeddable conversion functionality, plus a complete static `libpprofbuilder` for Bazel consumers.
- Study notes/risk: several features are highly build-flag-dependent, especially wasm, zlib support, and integration tests.

## `sources/perfetto/src/traceconv/deobfuscate_profile.cc`
- Purpose: emits deobfuscation packets derived from a ProGuard map path rather than consuming trace input directly.
- Key flow: ignores `input`, fetches map path via `profiling::GetPerfettoProguardMapPath()`, logs and returns `1` if absent, then streams packets produced by `ReadProguardMapsToDeobfuscationPackets` into `output`.
- Dependencies/integration: uses profiling/deobfuscation helpers, file utilities, and traceconv utils namespace placement `perfetto::trace_to_text`.
- Risks/study notes: function signature suggests stream-to-stream conversion, but current implementation is environment-driven and ignores the input stream entirely; failure reporting is integer exit-code style, not `Status`.

## `sources/perfetto/src/traceconv/deobfuscate_profile.h`
- Purpose: declares `DeobfuscateProfile(std::istream*, std::ostream*)`.
- Integration role: small API surface for the traceconv command implementation.
- Study notes/risk: namespace is `trace_to_text`, which is broader than this deobfuscation-specific function and may reflect legacy organization.

## `sources/perfetto/src/traceconv/main.cc`
- Purpose: thin executable entrypoint forwarding directly to `perfetto::traceconv::TraceconvMain(argc, argv)`.
- Dependencies/integration: depends only on the public `perfetto/ext/traceconv/traceconv.h` API, keeping CLI bootstrap separate from library implementation.
- Study notes/risk: no local argument handling or error translation; all behavior lives behind `TraceconvMain`.
