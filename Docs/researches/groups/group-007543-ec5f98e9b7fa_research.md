## `sources/perfetto/src/trace_processor/util/zip_reader.cc`
- Purpose: incremental ZIP parser for trace-processor utilities; reads local file headers and compressed payloads without needing the central directory.
- Important symbols: `ZipReader::Parse`, `TryParseHeader/Filename/SkipBytes/CompressedData`, `TryParseUnsizedCompressedData`, `ZipFile::Decompress`, `DecompressLines`, `GetDatetime`.
- Dependencies: `TraceBlobViewReader` for chunked input, `GzipDecompressor` for raw deflate, optional zlib CRC32 via `PERFETTO_ZLIB`, Perfetto status/logging macros.
- Integration role: turns streamed blobs into retained `ZipFile` entries; supports both whole-buffer decompression and line streaming for large text members.
- Risks: only supports classic ZIP features (`version<=20`, no zip64/encryption, only store/deflate); central directory is ignored; duplicate/path-traversal issues are explicitly not handled; streaming data-descriptor path finds payload end by attempting decompression, so malformed streams surface late.

## `sources/perfetto/src/trace_processor/util/zip_reader.h`
- Purpose: public API and state layout for streaming ZIP parsing and retained file access.
- Important symbols: `ZipFile`, `ZipReader`, `kZipFileHdrSize`, nested `ZipFile::Header`, `ZipReader::FileParseState`.
- Dependencies: Perfetto `Status/StatusOr`, `TraceBlobView`, `GzipDecompressor`, `TraceBlobViewReader`.
- Integration role: exposes move-only `ZipFile` objects independent from the reader, enabling callers to keep selected compressed entries and discard parser state.
- Risks/study notes: header comments state non-security-sensitive usage; `TakeFiles()` is the main memory-release hook; `FileParseState` embeds a raw-deflate decompressor, so parser instances are stateful and not reusable concurrently.

## `sources/perfetto/src/trace_processor/util/zip_reader_unittest.cc`
- Purpose: validates one-shot and byte-at-a-time parsing, malformed ZIP handling, lookup, decompression, and line streaming.
- Important symbols: `kTestZip`, `ValidateTestZip`, tests for invalid signature/version, truncation, `Find`, `DecompressLines`, decompression failure.
- Dependencies: `TraceBlob`, `TraceBlobView`, gtest/gmock, status matchers, optional zlib build flag.
- Integration role: defines expected parser behavior for partial input and confirms central file metadata and payload decoding.
- Risks/study notes: coverage is strong for happy path and some corruption cases, but does not cover ZIP64/encryption/data-descriptor ZIPs or duplicate filenames.

## `sources/perfetto/src/trace_processor/virtual_destructors.cc`
- Purpose: out-of-line virtual destructor definition for `ChunkedTraceReader`.
- Important symbols: `ChunkedTraceReader::~ChunkedTraceReader()`.
- Dependencies: `chunked_trace_reader.h`.
- Integration role: provides a translation unit that anchors the vtable/destructor symbol for polymorphic deletion across the trace processor.
- Risks/study notes: minimal ABI-oriented file; behavior is entirely in the interface/derived classes.

## `sources/perfetto/src/trace_redaction/BUILD.gn`
- Purpose: declares build graph for the trace redaction library, CLI, unit tests, and integration tests.
- Important symbols/config: `executable("trace_redactor")`, `source_set("trace_redaction")`, conditional `integrationtests`, `perfetto_unittest_source_set("unittests")`, `enable_perfetto_integration_tests`.
- Dependencies: protozero, trace processor util targets, many Perfetto trace proto targets, base/test support.
- Integration role: makes `trace_redaction` a reusable library and `trace_redactor` the external entrypoint; wires generated protobuf targets needed by packet-level transforms.
- Risks/study notes: source lists show the subsystem surface area; integration tests depend on full trace processor and non-minimal protos, so this target is heavier than the library.

## `sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.cc`
- Purpose: mutates `TracePacket.process_tree` to append one synthetic process and per-CPU synthetic threads.
- Important symbols: local `AddProcessToProcessTree`, `AddThreadsToProcessTree`, `AddSythThreadsToProcessTrees::Transform`.
- Dependencies: `proto_util`, `TransformPrimitive`, `SyntheticProcess` from framework context, `TracePacket`/`ProcessTree` pbzero messages.
- Integration role: supports thread-merging redaction flows by making remapped synthetic tids visible in process trees.
- Risks/study notes: transform errors if `context.synthetic_process` is absent or empty; thread names are synthesized as `"cpu-<tid>"`; class/error strings contain repeated `Syth`/`synthentic` typos, which makes API/searchability rough but not semantic behavior.

## `sources/perfetto/src/trace_redaction/add_synth_threads_to_process_trees.h`
- Purpose: declares the process-tree transform that injects synthetic process/thread records.
- Important symbols: `class AddSythThreadsToProcessTrees : public TransformPrimitive`.
- Dependencies: `trace_redaction_framework.h`, Perfetto status.
- Integration role: pluggable transform primitive for redactor pipelines that rewrite scheduling/thread identity.
- Risks/study notes: visible class-name typo (`Syth`) is part of the public type name, so fixing it later would be source-breaking unless aliased.

## `sources/perfetto/src/trace_redaction/boardphase_packet_filter_integrationtest.cc`
- Purpose: end-to-end check that the broad-phase packet filter keeps only allowlisted top-level packet fields and ftrace subfields.
- Important symbols: `BroadphasePacketFilterIntegrationTest`, `ScanPacketFields`, `ScanFtraceEventFields`.
- Dependencies: `PopulateAllowlists`, `BroadphasePacketFilter`, integration fixture, `Trace`/`TracePacket` pbzero decoders.
- Integration role: verifies interaction between build-stage allowlist population and transform-stage packet pruning.
- Risks/study notes: filename typo (`boardphase`) differs from class/type spelling (`Broadphase`); test is mask-based and intentionally non-fragile, so it checks inclusion/exclusion classes rather than exact packet shape.

## `sources/perfetto/src/trace_redaction/broadphase_packet_filter.cc`
- Purpose: performs coarse field-level packet filtering before narrower transforms run.
- Important symbols: `BroadphasePacketFilter::Transform`, `OnFtraceEvents`, `OnFtraceEvent`.
- Dependencies: `Context.packet_mask`, `Context.ftrace_mask`, `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`.
- Integration role: strips disallowed top-level packet fields and disallowed ftrace event subfields early to reduce downstream work and retained sensitive data.
- Risks/study notes: requires both masks to be non-empty; unknown/out-of-range field IDs are dropped by default; when `kFtraceEvents` is kept, bundle metadata survives even if individual event payload fields are removed.

## `sources/perfetto/src/trace_redaction/broadphase_packet_filter.h`
- Purpose: declares the broad-phase packet/ftrace field filter primitive.
- Important symbols: `class BroadphasePacketFilter`, private `OnFtraceEvents`, `OnFtraceEvent`.
- Dependencies: `trace_redaction_framework.h`, ftrace pbzero headers.
- Integration role: first-pass structural pruning stage in redaction pipelines.
- Risks/study notes: comments clearly define “broad-phase” vs “narrow-phase”; implementation assumes later primitives will further sanitize preserved fields.

## `sources/perfetto/src/trace_redaction/broadphase_packet_filter_unittest.cc`
- Purpose: unit-tests packet-mask and ftrace-mask behavior, including error cases and specific keep/drop semantics.
- Important symbols: tests for empty masks, null/empty packet, packet timestamp retention, bundle retention, event-level retention/drop.
- Dependencies: generated `gen` protobuf classes for easy construction, status matchers, pbzero field-number constants.
- Integration role: locks down contract that packet mask gates top-level traversal and ftrace mask gates per-event payload copying.
- Risks/study notes: tests reveal intentional semantics: keeping `kFtraceEvents` preserves bundle structure even if event payloads become empty.

## `sources/perfetto/src/trace_redaction/collect_clocks.cc`
- Purpose: collects clock-domain conversion metadata needed to relate perf-sample timestamps to trace time without rewriting packet timestamps in-place.
- Important symbols: `CollectClocks::Collect`, `ParseClockSnapshot`, `ParseTracePacketDefaults`, `ParseClock`, `OnTracePacketDefaults`.
- Dependencies: `RedactorClockConverter`, `ClockId/ClockTimestamp` from `trace_processor`, `TracePacket`/`ClockSnapshot`/`TracePacketDefaults` pbzero.
- Integration role: populates `context.clock_converter`, later consumed by perf-event pruning and any time-normalized redaction logic.
- Risks/study notes: mutable member `clock_snapshot_` is reused for performance and implicitly assumes single-threaded collector execution; missing `trusted_packet_sequence_id` or clock fields is fatal for relevant packets.

## `sources/perfetto/src/trace_redaction/collect_clocks.h`
- Purpose: declares the clock metadata collector used to normalize across data-source clock domains.
- Important symbols: `CollectClocks`, helper methods, mutable `std::vector<ClockTimestamp> clock_snapshot_`.
- Dependencies: `trace_redaction_framework.h`.
- Integration role: collector-stage primitive; explicitly separate from transform stage because redacted trace should preserve original timestamp encoding.
- Risks/study notes: header documents the design constraint that timeline computations need normalized clocks even though output packets should remain unnormalized.

## `sources/perfetto/src/trace_redaction/collect_clocks_unittest.cc`
- Purpose: validates collection of primary trace clock, per-sequence perf default clocks, and trace-time conversion math.
- Important symbols: `AddPerfTraceDefaultsToPacket`, tests for single and multiple trusted sequences.
- Dependencies: generated `gen` protobuf classes, status macros/matchers, builtin clock proto enum.
- Integration role: demonstrates the required packet ordering/data dependencies: defaults + snapshot must both be seen before conversion queries succeed.
- Risks/study notes: tests only exercise perf data source handling; they do not cover missing-field failures or packet-level override clocks.

## `sources/perfetto/src/trace_redaction/collect_frame_cookies.cc`
- Purpose: extracts frame timeline cookies, reduces them to cookies belonging to the target package, and filters frame events accordingly.
- Important symbols: `CollectFrameCookies::Begin/Collect`, `ReduceFrameCookies::Build`, `FilterFrameEvents::Transform`, `KeepField`; local `Frame` descriptors for each frame subtype.
- Dependencies: `FrameCookie`, `ProcessThreadTimeline`, `proto_util`, frame-timeline pbzero messages.
- Integration role: preserves only app-relevant `FrameTimelineEvent` data by tying cookies to package-connected pids and later matching both start/end events on cookie.
- Risks/study notes: only start events populate global cookies because end events lack pid; reduction depends on both `context.package_uid` and `context.timeline`; malformed start submessages are silently ignored rather than erroring.

## `sources/perfetto/src/trace_redaction/collect_frame_cookies.h`
- Purpose: declares cookie collection, reduction, and frame-event filtering primitives.
- Important symbols: `CollectFrameCookies`, `ReduceFrameCookies`, `FilterFrameEvents`.
- Dependencies: `trace_redaction_framework.h`, `protozero::Field`, `TracePacket` pbzero.
- Integration role: supplies a three-stage pipeline around frame-timeline redaction.
- Risks/study notes: header declares private `OnTimelineEvent(...)` but the implementation does not define/use it; that looks like stale API surface.

## `sources/perfetto/src/trace_redaction/collect_frame_cookies_integrationtest.cc`
- Purpose: validates that redaction of a real trace retains only frame timeline data for one target package/pid.
- Important symbols: trace fixture setup using `trace-redaction-api-capture.pftrace`, SQL queries against `actual_frame_timeline_slice` and `expected_frame_timeline_slice`.
- Dependencies: `TraceProcessor`, integration fixture, status matchers.
- Integration role: cross-checks packet-level cookie filtering via higher-level trace-processor tables after redaction.
- Risks/study notes: verifies both actual and expected frame tracks and overlapping timelines; does not expose which exact primitives were composed by default redactor configuration.

## `sources/perfetto/src/trace_redaction/collect_frame_cookies_unittest.cc`
- Purpose: unit-tests cookie extraction, reduction through timeline/package membership, and final packet filtering for start/end frame events.
- Important symbols: helpers for each frame subtype, `CollectCookies`, parameterized tests over `FrameCookieType`.
- Dependencies: generated frame timeline and trace packet protos, `ProcessThreadTimeline`, status matchers.
- Integration role: documents semantics that start events establish pid association, end events are retained only by cookie membership.
- Risks/study notes: visible typos in comments/test names (`amd`, `hnas`, `coookie`); two end-event tests are mistakenly declared with fixture `TransformStartCookiesTest` instead of `TransformEndFrameCookiesTest`, which is easy to miss when extending coverage.

## `sources/perfetto/src/trace_redaction/collect_system_info.cc`
- Purpose: collects coarse system metadata from traces and derives a synthetic process/thread pool.
- Important symbols: `CollectSystemInfo::Begin/Collect/OnFtraceEvents`, `BuildSyntheticThreads::Build`.
- Dependencies: `Context.system_info`, `SyntheticProcess`, `FtraceEventBundle` cpu field.
- Integration role: builds the per-CPU synthetic thread mapping later used by thread-merging transforms and process-tree augmentation.
- Risks/study notes: current collection logic only inspects `ftrace_events.cpu`; missing `cpu` is treated as an error; `BuildSyntheticThreads` allocates one synthetic tgid plus one tid per CPU count.

## `sources/perfetto/src/trace_redaction/collect_system_info.h`
- Purpose: declares collection of system info and synthesis of replacement thread identities.
- Important symbols: `CollectSystemInfo`, `BuildSyntheticThreads`.
- Dependencies: `trace_redaction_framework.h`.
- Integration role: collector/build primitives feeding redaction modes that collapse non-package threads into synthetic placeholders.
- Risks/study notes: comments reference `BuildThreadMap`, which is not visible in this subset and suggests older naming/design residue.

## `sources/perfetto/src/trace_redaction/collect_system_info_unittest.cc`
- Purpose: tests CPU-count inference from ftrace bundles and synthetic-thread allocation behavior.
- Important symbols: `AppendFtraceEvent`, `AppendSchedSwitch`, `SystemInfoTest`, `BuildSyntheticProcessTest`.
- Dependencies: generated ftrace/trace protos, status macros/matchers.
- Integration role: confirms that reserving CPU `N` implies `N+1` logical CPUs and therefore `N+1` synthetic tids.
- Risks/study notes: tests only the CPU path, not any other future `system_info` inputs.

## `sources/perfetto/src/trace_redaction/collect_timeline_events.cc`
- Purpose: converts process-tree and selected ftrace lifecycle events into `ProcessThreadTimeline` open/close events.
- Important symbols: local `MarkOpen/MarkClose`, `AppendEvents` overloads, `CollectTimelineEvents::Begin/Collect/End`.
- Dependencies: `ProcessThreadTimeline`, `NormalizeUid`, pbzero `ProcessTree`, `FtraceEventBundle`, `SchedProcessFreeFtraceEvent`, `TaskNewtaskFtraceEvent`.
- Integration role: foundational collector for pid-to-package connectivity queries used across many filters/modifiers.
- Risks/study notes: process-tree packets are treated as “already existed by packet timestamp”; only `task_newtask` and `sched_process_free` alter lifetimes from ftrace; sorting is mandatory before reads.

## `sources/perfetto/src/trace_redaction/collect_timeline_events.h`
- Purpose: declares the timeline-building collector.
- Important symbols: `class CollectTimelineEvents`.
- Dependencies: `trace_redaction_framework.h`, `TracePacket` pbzero.
- Integration role: pipeline stage that materializes later `PidConnectsToUid` queries.
- Risks/study notes: header scope is narrow and intentionally hides the specific event parsing helpers implemented in the `.cc`.

## `sources/perfetto/src/trace_redaction/collect_timeline_events_unittest.cc`
- Purpose: validates timeline creation from process-tree opens, thread opens, task creation, and process-free closure.
- Important symbols: tests for `GetOpeningEvent` presence/absence after lifecycle events.
- Dependencies: generated process-tree/ftrace/task/sched protos, status matchers.
- Integration role: proves the timeline semantics expected by downstream filters, especially inclusive close-time handling.
- Risks/study notes: tests exercise `GetOpeningEvent` rather than `PidConnectsToUid`, so parent/uid connectivity is covered elsewhere.

## `sources/perfetto/src/trace_redaction/drop_empty_ftrace_events.cc`
- Purpose: removes ftrace events whose only remaining fields are `pid` and `timestamp`.
- Important symbols: local `IsFtraceEventEmpty`, `OnFtraceEventBundle`, `DropEmptyFtraceEvents::Transform`.
- Dependencies: `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`.
- Integration role: cleanup pass after other redactions so structurally empty events do not survive.
- Risks/study notes: intentionally does not remove an empty `ftrace_events` bundle itself; bundle-level cleanup must happen elsewhere.

## `sources/perfetto/src/trace_redaction/drop_empty_ftrace_events.h`
- Purpose: declares the empty-ftrace-event cleanup transform.
- Important symbols: `class DropEmptyFtraceEvents final`.
- Dependencies: `trace_redaction_framework.h`, Perfetto status.
- Integration role: post-processing transform in ftrace pipelines.
- Risks/study notes: private declaration `OnPackageList(...)` is unrelated to implementation and references `protos::pbzero::PackagesList` without including its definition here; this looks like stale/copied API surface.

## `sources/perfetto/src/trace_redaction/drop_empty_ftrace_events_unittest.cc`
- Purpose: tests retention of non-empty events, dropping of empty individual events, and resulting empty bundle contents.
- Important symbols: `DropsNothing`, `DropsEvent`, `DropsFtraceEvents`.
- Dependencies: generated trace/ftrace protos, gtest.
- Integration role: codifies the exact “empty” definition used after prior field-pruning transforms.
- Risks/study notes: final test expects `ftrace_events().event_size()==0`, confirming this transform alone does not remove the bundle.

## `sources/perfetto/src/trace_redaction/filter_sched_waking_events_integrationtest.cc`
- Purpose: end-to-end validation that sched-waking events are retained only for package-connected threads in a real trace.
- Important symbols: redactor setup with `FindPackageUid`, `CollectTimelineEvents`, `RedactSchedEvents`, `ClearComms`, `ConnectedToPackage`; expected pid/name map.
- Dependencies: integration fixture, pbzero trace/ftrace decoders, flat hash map.
- Integration role: exercises timeline-based wake-target filtering plus comm clearing on realistic data.
- Risks/study notes: test only asserts waking target pid membership, not comm redaction details.

## `sources/perfetto/src/trace_redaction/filter_sched_waking_events_unittest.cc`
- Purpose: unit-tests sched-waking filtering preconditions and wake-event retention/drop decisions.
- Important symbols: helper constructors for sched_switch and sched_waking events; tests for null packet, missing timeline/package, included/excluded wake target.
- Dependencies: `RedactSchedEvents`, generated ftrace/trace protos, `ProcessThreadTimeline`.
- Integration role: documents that non-waking events pass through untouched while sched-waking is filtered by target-package connectivity.
- Risks/study notes: setup uses both modifier and waking-filter; some comments are inconsistent (“Do not keep the packet” while describing target relationships), so the assertions matter more than prose.

## `sources/perfetto/src/trace_redaction/filter_task_rename_integrationtest.cc`
- Purpose: integration test that task-rename ftrace events not connected to the target package are removed.
- Important symbols: redactor setup with `FindPackageUid`, `CollectTimelineEvents`, `RedactProcessEvents`, `ConnectedToPackage`, `DoNothing`; `GetRenamedPids`.
- Dependencies: integration fixture, pbzero trace/ftrace decoders.
- Integration role: confirms process-event redaction composes correctly with timeline-based membership.
- Risks/study notes: test expects all rename events disappear for the sample trace, so it validates a strict-case trace rather than mixed retention.

## `sources/perfetto/src/trace_redaction/filtering.cc`
- Purpose: concrete implementations of simple pid/event filters used by transforms.
- Important symbols: `PidFilter::~PidFilter`, `ConnectedToPackage::Includes`, `AllowAll::Includes`, `MatchesPid`.
- Dependencies: `Context.timeline`, `Context.package_uid`.
- Integration role: supplies reusable policy objects for packet transforms such as sched/process/perf filtering.
- Risks/study notes: `ConnectedToPackage` relies on `PERFETTO_DCHECK` rather than runtime validation, so callers must establish timeline/package invariants first.

## `sources/perfetto/src/trace_redaction/filtering.h`
- Purpose: declares abstract filter interfaces and common filter implementations.
- Important symbols: `PidFilter`, `FtraceEventFilter`, `ConnectedToPackage`, `AllowAll`, `MatchesPid`.
- Dependencies: `trace_redaction_framework.h`.
- Integration role: shared strategy layer between collectors/builders and concrete transforms.
- Risks/study notes: include guard appears after an `#include <cstdint>`; harmless but atypical.

## `sources/perfetto/src/trace_redaction/find_package_uid.cc`
- Purpose: scans `packages_list` packets to resolve `Context.package_name` into normalized `Context.package_uid`.
- Important symbols: `FindPackageUid::Begin/Collect/End`.
- Dependencies: `base::StringView::CaseInsensitiveEq`, `NormalizeUid`, `PackagesList`/`TracePacket` pbzero.
- Integration role: early collector prerequisite for package-scoped filters, timeline queries, and package-list pruning.
- Risks/study notes: skips entries missing `name` or with falsy `uid`; the check uses `!info.uid()` rather than `!info.has_uid()`, so uid `0` is treated as absent.

## `sources/perfetto/src/trace_redaction/find_package_uid.h`
- Purpose: declares the package-name-to-uid collector.
- Important symbols: `class FindPackageUid final`.
- Dependencies: `trace_redaction_framework.h`, `TracePacket` pbzero.
- Integration role: setup stage for most package-specific redaction flows.
- Risks/study notes: comment mentions returning `kStop`/`kContinue`, but the implementation returns `base::Status`; comment is stale relative to current interface.

## `sources/perfetto/src/trace_redaction/find_package_uid_unittest.cc`
- Purpose: tests successful uid resolution, skipping non-package packets, missing-package errors, and precondition failures.
- Important symbols: helpers creating package-list and process-tree packets.
- Dependencies: generated package/process/trace protos, status matchers.
- Integration role: confirms normalized uid storage and collector lifecycle behavior.
- Risks/study notes: good negative coverage; no explicit case-insensitivity test despite implementation supporting it.

## `sources/perfetto/src/trace_redaction/frame_cookie.h`
- Purpose: plain data carrier for frame-cookie attribution.
- Important symbols: `struct FrameCookie { ts, pid, cookie; }`.
- Dependencies: only fixed-width integer types.
- Integration role: shared record format between cookie collection, reduction, and filtering stages.
- Risks/study notes: no namespace is declared in this file, so the struct lives in the global namespace despite surrounding subsystem code using `perfetto::trace_redaction`.

## `sources/perfetto/src/trace_redaction/main.cc`
- Purpose: CLI entrypoint for running trace redaction on an input trace for a target package.
- Important symbols: internal `Main(input, output, package_name)`, process-priority lowering on Android builds, `main(argc, argv)`.
- Dependencies: `TraceRedactor::CreateInstance`, `Context`, build flags, logging.
- Integration role: packaging boundary between redaction library and executable tool.
- Risks/study notes: accepts exactly three arguments after program name; Android-only `setpriority` return value is ignored; `verify_integrity.h` is included but not used in this file.

## `sources/perfetto/src/trace_redaction/merge_threads.cc`
- Purpose: rewrites non-package thread ids to synthetic per-CPU tids and clears comm where applicable.
- Important symbols: `MergeThreadsPids::Modify`.
- Dependencies: `Context.timeline`, `Context.package_uid`, `Context.synthetic_process`.
- Integration role: modifier used by sched/ftrace redaction to collapse unrelated threads while preserving target-package identities and special pid `0`.
- Risks/study notes: assumes `context.timeline/package_uid/synthetic_process` are valid; pid `0` is intentionally preserved because remapping idle/system threads would break semantics.

## `sources/perfetto/src/trace_redaction/merge_threads.h`
- Purpose: declares the pid-remapping modifier for non-package threads.
- Important symbols: `class MergeThreadsPids : public PidCommModifier`.
- Dependencies: `redact_sched_events.h`, `trace_redaction_framework.h`.
- Integration role: plug-in modifier for transforms that rewrite pid/comm fields.
- Risks/study notes: comment says “synthetic pid” though implementation chooses synthetic tids based on CPU.

## `sources/perfetto/src/trace_redaction/modify.cc`
- Purpose: implements generic modifier interfaces plus concrete “clear comm” and “do nothing” behaviors.
- Important symbols: destructors for `PidCommModifier` and `FtraceEventModifier`, `ClearComms::Modify`, both `DoNothing::Modify` overloads.
- Dependencies: `proto_util`, `Context.timeline`, `Context.package_uid`.
- Integration role: reusable mutation layer for sched/process/ftrace transforms.
- Risks/study notes: `ClearComms` only blanks `comm` for non-package pids and leaves pid untouched; `DoNothing` for `FtraceEventModifier` serializes the field directly, which is important because that interface owns rewriting.

## `sources/perfetto/src/trace_redaction/modify.h`
- Purpose: declares modifier interfaces for pid/comm fields and whole ftrace events.
- Important symbols: `PidCommModifier`, `FtraceEventModifier`, `ClearComms`, `DoNothing`.
- Dependencies: `trace_redaction_framework.h`, ftrace bundle pbzero.
- Integration role: strategy hooks used by redaction transforms to either mutate or pass through events.
- Risks/study notes: `DoNothing` intentionally serves as a non-null object for two separate modifier interfaces, simplifying pipeline assembly.

## `sources/perfetto/src/trace_redaction/populate_allow_lists.cc`
- Purpose: populates allowlist bitmasks controlling broad-phase packet/ftrace retention.
- Important symbols: `PopulateAllowlists::Build`, `context->packet_mask`, `context->ftrace_mask`.
- Dependencies: `TracePacket` and `FtraceEvent` pbzero field-number constants.
- Integration role: configuration/build stage required before `BroadphasePacketFilter`.
- Risks/study notes: policy is hard-coded; comments explicitly note unsupported attribution for DMA/ION-related events and a TODO for `sched_blocked_reason`, so the mask embodies current redaction tradeoffs.

## `sources/perfetto/src/trace_redaction/populate_allow_lists.h`
- Purpose: declares allowlist population build primitive.
- Important symbols: `class PopulateAllowlists final`.
- Dependencies: Perfetto status, `trace_redaction_framework.h`.
- Integration role: one-shot builder of structural redaction policy in `Context`.
- Risks/study notes: comments allow future context-driven customization, but current implementation is fixed.

## `sources/perfetto/src/trace_redaction/process_thread_timeline.cc`
- Purpose: maintains pid-scoped open/close event history and answers package-connectivity and active-span queries.
- Important symbols: `Append`, `Sort`, `GetOpeningEvent`, `PidConnectsToUid`, `QueryLeftMax`, `kMaxSearchDepth`.
- Dependencies: only STL and Perfetto logging.
- Integration role: central lookup structure used by many redaction decisions (`ConnectedToPackage`, frame cookies, comm clearing, thread merging, perf pruning).
- Risks/study notes: events are sorted only by pid, not time; within a pid island, queries linearly scan for best timestamp; parent-walk connectivity is bounded by `kMaxSearchDepth=10`, so deep ancestry chains can fail closed.

## `sources/perfetto/src/trace_redaction/process_thread_timeline.h`
- Purpose: declares the timeline data structure and event model.
- Important symbols: nested `Event` with `Type`, `Open/Close` factories, sentinel `kUnknownPid/kUnknownUid`, `Mode`.
- Dependencies: STL containers/limits.
- Integration role: low-level model for package/thread lifetime reasoning across the subsystem.
- Risks/study notes: read/write mode is enforced only by `PERFETTO_DCHECK`; callers must remember to `Sort()` after appends before querying.

## `sources/perfetto/src/trace_redaction/process_thread_timeline_integrationtest.cc`
- Purpose: validates package connectivity against a real trace for known package threads and known unrelated audio-service threads.
- Important symbols: `ProcessThreadTimelineIntegrationTest`, hard-coded pid sets, `PidConnectsToUid`.
- Dependencies: integration fixture, `FindPackageUid`, `CollectTimelineEvents`.
- Integration role: proves that collector-generated timeline information matches trace-processor-derived expectations on realistic data.
- Risks/study notes: uses a single “safe” timestamp because all examined threads span the trace; this does not test reuse or dynamic lifetime boundaries in the integration trace.

## `sources/perfetto/src/trace_redaction/process_thread_timeline_unittest.cc`
- Purpose: unit-tests timeline queries for reused pids, zero-duration lifetimes, and direct/indirect uid connectivity.
- Important symbols: `QueryLeftMax` span tests, `PidConnectsToUid` tests.
- Dependencies: gtest only.
- Integration role: establishes the exact interval semantics used everywhere else, especially inclusive close-time behavior and parent traversal.
- Risks/study notes: strong spec-level coverage; does not test `kMaxSearchDepth` exhaustion.

## `sources/perfetto/src/trace_redaction/proto_util.cc`
- Purpose: reserializes decoded proto fields into pbzero messages without schema-specific logic.
- Important symbols: `proto_util::AppendField`, `AppendFields`.
- Dependencies: `protozero::Field`, `protozero::Message`, wire-type enum.
- Integration role: common building block for most transforms that copy untouched fields while rewriting selected ones.
- Risks/study notes: `AppendField` is effectively a local fork of protozero field serialization logic; unknown wire types are fatal.

## `sources/perfetto/src/trace_redaction/proto_util.h`
- Purpose: declares generic field-copy helpers for protozero-based transforms.
- Important symbols: `AppendField`, `AppendFields`.
- Dependencies: protozero field/message headers.
- Integration role: small shared utility layer reducing repetitive packet-copy code across transforms.
- Risks/study notes: `AppendFields` copies raw embedded-message bytes wholesale, so callers must only use it when structural preservation is intended.

## `sources/perfetto/src/trace_redaction/proto_util_unittest.cc`
- Purpose: verifies that `AppendField` round-trips many protobuf field types/values exactly.
- Important symbols: `Reserialize`, large parameterized suites over numeric, fixed, floating, string, and bytes fields.
- Dependencies: generated `TestConfig_DummyFields`, protozero heap buffer, gtest.
- Integration role: protects the serialization helper used by nearly every transform from wire-format regressions.
- Risks/study notes: broad type-domain coverage is a key safety net because a subtle bug here would corrupt many unrelated transforms.

## `sources/perfetto/src/trace_redaction/prune_package_list.cc`
- Purpose: rewrites `packages_list` so only entries matching the target normalized uid remain.
- Important symbols: `PrunePackageList::Transform`, `OnPackageList`.
- Dependencies: `Context.package_uid`, `NormalizeUid`, `proto_util`, `PackagesList` pbzero.
- Integration role: reduces obvious package metadata leakage while retaining all duplicate entries sharing the selected uid.
- Risks/study notes: packet is preserved even if package list becomes sparse; implementation first probes for the field and otherwise no-ops; unused `trace_packet_decoder` local suggests leftover code.

## `sources/perfetto/src/trace_redaction/prune_package_list.h`
- Purpose: declares the package-list pruning transform.
- Important symbols: `class PrunePackageList final`, private `OnPackageList`.
- Dependencies: `trace_redaction_framework.h`, Perfetto status.
- Integration role: package-metadata cleanup stage after uid discovery.
- Risks/study notes: contract explicitly errors if `package_uid` is unset.

## `sources/perfetto/src/trace_redaction/prune_package_list_integrationtest.cc`
- Purpose: integration tests package-list pruning on real traces, including shared-uid cases across multiple package names and duplicated package lists.
- Important symbols: `GetPackageInfo`, `GetPackageNames`, tests for single package retention and all shared-uid instances.
- Dependencies: `FindPackageUid`, `PrunePackageList`, integration fixture, pbzero/gen package protos.
- Integration role: validates that uid-based pruning aligns with real Android package-list duplication patterns.
- Risks/study notes: intentionally retains all names sharing a uid because later redaction logic only has uid-level attribution.

## `sources/perfetto/src/trace_redaction/prune_package_list_unittest.cc`
- Purpose: tests error on missing uid, no-op on packets without package lists, and selective removal inside package lists.
- Important symbols: helpers to create packets, `RemovesPackagesInfoFromPackageList`.
- Dependencies: generated package/process/trace protos, gtest.
- Integration role: clarifies that transform mutates packet contents rather than dropping whole packets.
- Risks/study notes: `NoopWhenThereIsNoPackageList` comment says buffer “should have changed” while assertion checks equality; assertions reflect intended behavior.

## `sources/perfetto/src/trace_redaction/prune_perf_events.cc`
- Purpose: removes `perf_sample` entries not belonging to the target package, converting sample timestamps into trace time when necessary.
- Important symbols: `PrunePerfEvents::Transform`, `OnPerfSample`, `filter_`, handling of `timestamp_clock_id` override vs per-sequence defaults.
- Dependencies: `RedactorClockConverter`, `ClockId`, `proto_util`, `PerfSample`/`TracePacket` pbzero, `PidFilter`.
- Integration role: perf-specific transform bridging clock normalization with package connectivity filtering.
- Risks/study notes: retains perf service packets without pid only for `kernel_records_lost` and `producer_event`; `filter_` is dereferenced without null-check in `OnPerfSample`, so pipeline assembly must always install one.

## `sources/perfetto/src/trace_redaction/prune_perf_events.h`
- Purpose: declares perf-sample pruning transform with pluggable pid filter.
- Important symbols: `class PrunePerfEvents`, `emplace_filter`, private `OnPerfSample`.
- Dependencies: `filtering.h`, `trace_redaction_framework.h`, `TracePacket` pbzero.
- Integration role: specialized transform for profiling data sources.
- Risks/study notes: absence of a default filter means misconfigured instances can crash/assert rather than fail gracefully.

## `sources/perfetto/src/trace_redaction/prune_perf_events_integrationtest.cc`
- Purpose: integration test that redacted traces keep only perf samples for the target process.
- Important symbols: fixture using `trace-redaction-perf-sample.pftrace`, SQL queries over `perf_sample`, `thread`, `process`.
- Dependencies: `TraceProcessor`, redactor default config, integration fixture.
- Integration role: verifies end-to-end interaction among clock collection, timeline/package resolution, and perf pruning.
- Risks/study notes: one test is disabled due to a known timeline bug (`b/446994151`), which is a visible signal that current pruning may under-retain valid target samples.

## `sources/perfetto/src/trace_redaction/redact_ftrace_events.cc`
- Purpose: generic ftrace-event transform that filters events and then optionally rewrites retained event pids.
- Important symbols: `FilterFtraceUsingSuspendResume`, `FilterRss`, `RedactFtraceEvents::Transform`, `OnFtraceEvents`, `OnFtraceEvent`.
- Dependencies: `FtraceEventFilter`, `PidCommModifier`, `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`, `SuspendResume`.
- Integration role: reusable engine for multiple ftrace redaction policies; filter decides event retention, modifier rewrites pid after retention.
- Risks/study notes: requires both `filter_` and `modifier_` to be installed; `OnFtraceEvent` assumes timestamp and pid fields exist via `PERFETTO_DCHECK`; modifier currently only rewrites pid, not nested payload pids.

## `sources/perfetto/src/trace_redaction/redact_ftrace_events.h`
- Purpose: declares reusable ftrace-event filtering/modification transform and two concrete event filters.
- Important symbols: `FilterFtraceUsingSuspendResume`, `FilterRss`, `RedactFtraceEvents`, `emplace_ftrace_filter`, `emplace_post_filter_modifier`.
- Dependencies: ftrace bundle pbzero, `redact_sched_events.h`, `trace_redaction_framework.h`.
- Integration role: configurable redaction primitive for event-level ftrace cleanup.
- Risks/study notes: comments emphasize only one filter and one modifier are supported at a time, so composition requires wrapper filters/modifiers or multiple transform passes.
