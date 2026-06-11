## `sources/perfetto/src/traced/probes/ftrace/ftrace_metadata.h`
Purpose: per-data-source scratch state while parsing ftrace events, especially PIDs, inode/device pairs, renamed tasks, kernel symbol addresses, and FD tuples. `FtraceMetadata::KernelAddr` uses address-only ordering/equality so `base::FlatSet` behaves like a deduplicating address map, with `index` assigned on first insert to preserve discovery order.

Important symbols/configuration: `AddInode` suppresses self-observation by caching `getpid()` and comparing against `last_seen_common_pid`; `AddPid` uses a `std::bitset<32768>` fast path for hot PID dedupe; `Clear` resets all accumulated metadata plus per-event state. Dependencies/integration: relies on `InodeBlockPair` from traced data source types and Perfetto logging checks, and is meant to be drained by data sources after `OnFtraceDataWrittenIntoDataSourceBuffers`. Risks/study notes: the static cached PID assumes no fork/exec behavior inside the process; the PID bitmap hardcodes an Android-typical PID max and falls back to `FlatSet` outside that range.

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.cc`
Purpose: implements rule-based filtering for `ftrace/print` payloads, including raw prefix matching and atrace-style `TYPE|pid|prefix...` matching. `PrefixMatches` is length-bounded via the caller’s `size`, while `AtraceMessageMatches` validates separators and a numeric PID segment before checking the trailing prefix.

Important symbols/configuration: `FtracePrintFilter` builds ordered `Rule`s from `FtraceConfig::PrintFilter`; first matching rule wins, default is allow. `FtracePrintFilterConfig::Create` introspects `ProtoTranslationTable` to find `ftrace/print`, confirms the `buf` field exists and uses `kCStringToString`, then caches event id, event size, and `buf` offset for cheap runtime checks. Risks/study notes: parse failures are fail-open (`IsEventInteresting` returns `true` on malformed/truncated events after logging `DFATAL`), which protects trace integrity but weakens filtering guarantees.

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter.h`
Purpose: declares the filter engine and the event-aware wrapper used by ftrace readers. `FtracePrintFilter::Rule` carries either plain prefix rules or atrace-message rules with split `before_pid_part`/`prefix` matching semantics.

Important symbols/configuration: `FtracePrintFilterConfig::Create` is the bridge from config proto plus translation table into a concrete runtime filter; `IsEventInteresting` is intentionally permissive on parse errors. Dependencies/integration: depends on `ProtoTranslationTable`, `Event`, and generated `FtraceConfig` types. Study note: the header codifies “allow on error” behavior as API contract, which callers must understand when reasoning about dropped versus retained `print` events.

## `sources/perfetto/src/traced/probes/ftrace/ftrace_print_filter_unittest.cc`
Purpose: exercises filter semantics across empty config, ordered rule precedence, size edge cases, wildcard empty-prefix rules, and atrace parsing failure modes. The tests make explicit that rule order matters and unmatched input is allowed.

Important coverage: atrace tests validate required `|pid|` structure, numeric PID enforcement, and matching only after the PID component. Risks/study notes: `AtraceRuleTypeDoesntMatch` contains two `set_type` calls and no `set_prefix`, so it mainly confirms non-matching behavior rather than validating intended field population; otherwise coverage is focused and behavior-driven.

## `sources/perfetto/src/traced/probes/ftrace/ftrace_stats.cc`
Purpose: serializes in-memory ftrace stats structures into pbzero trace protos. `FtraceStats::Write` emits per-CPU stats, setup errors, optional kprobe stats, symbol stats, and buffer sizes.

Important symbols/configuration: `FtraceCpuStats::Write` is a straight field mapping; `FtraceStats::Write` emits `kprobe_stats` only when hits or misses are non-zero, and omits empty error strings. Integration role: this is the final trace-output boundary for the stats structs defined in the companion header. Study note: serialization is intentionally sparse for optional/error fields.

## `sources/perfetto/src/traced/probes/ftrace/ftrace_stats.h`
Purpose: defines lightweight POD-like containers for aggregated ftrace statistics and setup failures. `FtraceCpuStats`, `FtraceKprobeStats`, `FtraceSetupErrors`, and `FtraceStats` separate runtime collection from proto serialization.

Important symbols/configuration: `kernel_symbols_parsed`, `kernel_symbols_mem_kb`, per-CPU buffer sizes, and kprobe hit/miss counters are top-level summary fields; each struct exposes a `Write` method only where serialization is needed. Integration role: used by tracing control/reporting paths to summarize ftrace health. Risk/study note: fields are largely unvalidated raw counters, so correctness depends on upstream collectors.

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.cc`
Purpose: builds predefined atrace-like category-to-tracepoint maps for ftrace configuration, with accessibility filtering on top. Most helpers create `base::FlatSet<GroupAndName>` per category by mixing “all events in group from translation table” with hardcoded vendor/kernel event names.

Important symbols/configuration: `GeneratePredefinedTracePoints` defines categories like `gfx`, `sched`, `freq`, `memory`, etc.; `GenerateMemoryTracePoints` switches between synthetic `rss_stat_throttled` and `kmem/rss_stat` based on `Tracefs::SupportsRssStatThrottled`; `GetAccessiblePredefinedTracePoints` uses either `format` readability or `enable` writability depending on whether generic `set_event` is available. Integration role: this is the category expansion layer used to turn user-facing atrace categories into concrete ftrace events. Risks/study notes: the file is intentionally partly hardcoded and can drift from Android’s `atrace.cpp`; accessibility filtering is conservative but only as accurate as `Tracefs` capability probes.

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints.h`
Purpose: declares APIs for retrieving full predefined tracepoint maps and runtime-accessible subsets. Dependencies are minimal: `ProtoTranslationTable` for discovered event groups and `Tracefs` for runtime capability checks.

Integration role: public surface for category expansion within ftrace setup paths. Study note: returning full `std::map<std::string, base::FlatSet<GroupAndName>>` keeps the API data-oriented and easy to snapshot in tests.

## `sources/perfetto/src/traced/probes/ftrace/predefined_tracepoints_unittest.cc`
Purpose: verifies accessibility filtering behavior under both per-event `enable` probing and generic `set_event` probing. The tests use mocked `Tracefs` and `ProtoTranslationTable` to show that only readable/writable events survive and empty categories are dropped.

Important coverage: `gfx` is populated from `GetEventsByGroup("mdss")`, while `freq` exercises hardcoded events. Study note: these tests validate the filter layer only, not the correctness or completeness of the hardcoded category catalogs.

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.cc`
Purpose: parses tracefs `printk_formats` text into an address-to-string mapping for symbolizing trace strings. It accepts duplicate lines, ignores malformed/empty-name entries, strips `:`/space/quotes, and stores only non-zero hex addresses.

Important symbols/configuration: `ParsePrintkFormats` uses `base::StringSplitter`, `StripPrefix/StripSuffix`, and `StringToUInt64(raw_address, 16)`. Integration role: feeds `ProtoTranslationTable` so runtime decoders can resolve kernel trace string addresses. Risk/study note: parsing is deliberately permissive and line-oriented, not schema-driven.

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser.h`
Purpose: defines `PrintkEntry` and `PrintkMap`, a thin `FlatSet`-backed lookup structure keyed by address. `PrintkMap::at` returns `base::StringView`, avoiding copies on lookups.

Important symbols/configuration: `PrintkEntry` compares only by `address`, so duplicate addresses dedupe naturally; `insert` stores the first/only string per address via the set. Risks/study notes: `empty()` returns `size_t` rather than `bool`, which works but is a mildly odd interface; insertion semantics depend on `FlatSet` behavior for equal keys.

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser_unittest.cc`
Purpose: validates zero-address dropping, duplicate-address tolerance, colon-containing names, large 64-bit address parsing, and robustness to malformed text. The tests show the parser accepts lightly malformed but salvageable forms like missing quotes or `0x3:"No gap"`.

Study notes: coverage confirms the parser is best-effort rather than strict; `AllZeros` explicitly establishes that address `0` is treated as unusable noise.

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table.cc`
Purpose: core translation logic from tracefs format metadata into Perfetto’s `Event`/`Field` tables, generic event descriptors, page header layout, compact scheduler fast-path validation, and printk string lookup. It contains the type-inference machinery (`InferFtraceType`) and the merge pipeline that aligns static proto schema fields with runtime tracefs fields.

Important symbols/configuration: `GuessFtracePageHeaderSpec` hardcodes fallback header layouts with kernel-bitness inference from `uname`; `MergeFieldInfo` infers `FtraceFieldType`, copies offsets/sizes, and selects translation strategy; `Create` reads page header, event formats, special-cases unreadable `ftrace/print`, rewrites `funcgraph_*` `func` fields as symbol addresses, prunes unresolved events, validates compact sched formats, and loads `printk_formats`. Dynamic paths: `CreateGenericEventInternal` creates on-the-fly generic/kprobe events plus pb descriptors, storing them in `generic_evt_pb_descriptors_`. Risks/study notes: lots of behavior is permissive-by-design to survive kernel variation; regex-based type inference and fallback layouts are brittle points, but heavily tested.

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table.h`
Purpose: declares the data model and public API for ftrace format translation. `GroupAndName` is the canonical event key; `ProtoTranslationTable` stores ID-indexed events, name/group lookup maps, common fields, header spec, compact sched metadata, and dynamic generic-event descriptor state.

Important symbols/configuration: `kGenericEvtProtoMinPbFieldId` reserves a high proto field-id range for runtime-created events; `CreateGenericEvent`/`CreateKprobeEvent` extend the table after startup; `LookupTraceString` consults parsed `printk_formats`; `EventFilter` is a compact enable-bitset abstraction for CPU readers. Integration role: central lookup/metadata service used by ftrace setup and decoding paths. Study note: the class mixes immutable startup metadata with mutable dynamic-probe state, so lifecycle assumptions matter.

## `sources/perfetto/src/traced/probes/ftrace/proto_translation_table_unittest.cc`
Purpose: broad behavioral coverage for translation-table construction, format inference, generic event generation, compact sched validation, function-graph special-casing, and event-filter logic. It tests against real tracefs snapshots and mocks.

Important coverage: confirms `ftrace/print` fallback decoding, field-strategy selection, header-page size handling for 32/64-bit variants, dynamic descriptor generation for generic events, and kprobe create/remove/recreate flows. Study notes: this is the main executable specification for `ProtoTranslationTable`; if researching edge cases, start here alongside `InferFtraceType` tests.

## `sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.cc`
Purpose: test utility layer for building cached `ProtoTranslationTable`s from fixture directories and converting `xxd` dumps into binary pages. `GetTable` memoizes both `Tracefs` and tables in `base::NoDestructor` maps.

Important symbols/configuration: `GetTable` falls back to `base::GetTestDataPath` for OSS fuzz cwd issues; `PageFromXxd` parses colon-prefixed hex lines into a page-sized buffer initialized with `0xfa`. Risks/study notes: the cache intentionally breaks strict test isolation; `PageFromXxd` assumes a specific `xxd` layout and uses `PERFETTO_CHECK` heavily.

## `sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.h`
Purpose: declares shared test helpers and the `ExamplePage` fixture descriptor. Integration role: consumed by CPU reader/ftrace parser tests to avoid rebuilding translation tables and to materialize raw page buffers from text fixtures.

Study note: `ExamplePage` is only metadata; the interesting behavior lives in the `.cc` helpers.

## `sources/perfetto/src/traced/probes/ftrace/test/explorer.html`
Purpose: dual-purpose shell script plus HTML/JS tool for browsing and diffing tracefs format files across test fixture directories. The bash preamble opens a local web server, while the embedded app uses Mithril and `diff` to lazily fetch directory listings and render per-event diffs.

Important symbols/configuration: it scans `test/data/*/events/*/*/format`, indexes by event name, and lets the user compare two device snapshots. Risks/study notes: this is developer tooling, not production code; it depends on directory listing HTML formats from Python’s `http.server`, so parsing is heuristic and brittle.

## `sources/perfetto/src/traced/probes/ftrace/test/test_messages.proto`
Purpose: small proto schema used by tests that validate ftrace proto generation and field translation. `FakeFtraceEvent` mirrors a minimal ftrace envelope with common fields and a `oneof event`, while `FakeAllFieldsFtraceEvent` covers representative uint/pid/dev/inode/string field shapes.

Integration role: supports generator/parser tests where concrete field-number and type expectations matter. Study note: field ids `500+` on string fields likely exercise nontrivial proto mappings and ordering.

## `sources/perfetto/src/traced/probes/ftrace/test/test_proto_gen.py`
Purpose: smoke-test harness for the ftrace proto generator. It runs the generator on a format file, then invokes `protoc` against the generated proto into a temp directory.

Important symbols/configuration: strict `argv` contract is `ftrace_proto_gen`, `protoc`, `format`; `subprocess.check_call` is used for fail-fast behavior. Integration role: validates generator output is syntactically acceptable to `protoc`, not semantic runtime correctness.

## `sources/perfetto/src/traced/probes/ftrace/tracefs.cc`
Purpose: concrete wrapper around tracefs/sysfs operations for enabling events, managing triggers, reading metadata, controlling tracing state, and accessing per-CPU buffers. It centralizes all kernel-facing file I/O and capability probing for the ftrace probe stack.

Important symbols/configuration: mount-point discovery via `kTracingPaths`; event enable/disable with fallback to `set_event`; kprobe creation/removal via `kprobe_events`; synthetic trigger management for `rss_stat_throttled` and `suspend_resume_minimal`; CPU buffer sizing, clock management, tracing toggles, and offline-CPU-aware `ClearTrace`. Dependencies/integration: used by translation-table construction, predefined/vendor tracepoint discovery, controller/reset logic, and readers. Risks/study notes: behavior is inherently race-prone with other tracefs users; many methods are best-effort and depend on kernel/file permissions; trigger strings are kernel-interface-sensitive.

## `sources/perfetto/src/traced/probes/ftrace/tracefs.h`
Purpose: declares the tracefs abstraction and test seams. The API spans event control, kprobes, tracers, function filters, event triggers, clock/cpumask/buffer configuration, raw pipe access, and filesystem capability checks.

Important symbols/configuration: `kKretprobeDefaultMaxactives` is surfaced as a compile-time string constant; many methods are `virtual` specifically for testing/mocking. Integration role: this is the main boundary between Perfetto ftrace logic and the kernel tracefs filesystem. Study note: protected virtual I/O methods make the class easy to mock but also expose many tiny behavior points to tests.

## `sources/perfetto/src/traced/probes/ftrace/tracefs_integrationtest.cc`
Purpose: end-to-end tests against a real tracefs instance, mostly disabled due to concurrency/race issues in CI and Android environments. It exercises event enablement, trace clearing, trace marker writes, clock switching, buffer sizing, state hard reset, and enabled-event enumeration.

Important coverage: `HardResetFtraceState` expectations document default buffer size/tracing/event state after reset. Study note: despite being disabled, these tests are useful documentation of intended real-kernel behavior.

## `sources/perfetto/src/traced/probes/ftrace/tracefs_unittest.cc`
Purpose: unit-tests pure logic inside `Tracefs`, especially clock parsing, per-CPU buffer page rounding, offline CPU parsing, and `ClearTrace` behavior. Uses a heavily mocked `Tracefs` to isolate file contents and side effects.

Important coverage: validates fast path when all CPUs are online, selective clearing for known offline CPUs, full fallback clearing when offline CPU discovery fails, and robust parsing of `/sys/devices/system/cpu/offline`. Study note: the tests clarify that `GetCpuBufferSizeInPages` tolerates root-instance strings like `7 (expanded: 1408)`.

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.cc`
Purpose: discovers vendor atrace categories either by interrogating the atrace HAL or by parsing the Android 14+ vendor category file. It converts discovered/enabled event names into `GroupAndName` lists and can filter them for tracefs accessibility.

Important symbols/configuration: HAL discovery toggles categories one at a time around `Tracefs::ReadEnabledEvents`; file parsing treats non-indented lines as category names and indented `group/event` lines as members; `ParseEventLine` validates path structure and returns `base::Status`. Risks/study notes: HAL-based discovery is stateful and temporarily clears/enables events, so it assumes exclusive enough access; file parsing is intentionally strict about malformed entries.

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.h`
Purpose: public API for vendor tracepoint discovery, plus the Android vendor file path constant `kCategoriesFile`. It exposes separate HAL-based, file-based, and file-plus-accessibility-filtered flows.

Integration role: used when expanding vendor atrace categories into concrete ftrace events. Study note: the split APIs make it clear that file-based discovery is now a first-class path, not just a test aid.

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints_unittest.cc`
Purpose: validates vendor category discovery from both HAL and file inputs, including malformed-file diagnostics and accessibility filtering. The tests treat the vendor file grammar as part of the contract.

Important coverage: catches missing category headers, missing slashes, empty groups, extra slashes, empty names, whitespace variants, and tracefs writability filtering. Study note: these tests are the best place to learn the expected vendor file format.

## `sources/perfetto/src/traced/probes/initial_display_state/BUILD.gn`
Purpose: GN build definition for the `android.polled_state` probe and its unit tests. The source set depends on tracing core, probe infrastructure, Android config/trace protos, and common probe helpers.

Important symbols/configuration: production sources are `initial_display_state_data_source.{cc,h}`; tests link generated C++ trace protos and tracing test support. Integration role: wires this probe into the Perfetto build graph as an optional traced probe component.

## `sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source.cc`
Purpose: emits `initial_display_state` packets by reading Android system properties for screen state and brightness, optionally on a polling schedule. Construction decodes `AndroidPolledStateConfig`, enforcing a minimum poll interval of 100 ms if polling is enabled.

Important symbols/configuration: `Start` immediately calls `Tick`; `Tick` aligns periodic execution to wall-clock boundaries and then calls `WriteState`; `WriteState` writes boot-time timestamps, reads `debug.tracing.screen_state` and `debug.tracing.screen_brightness`, converts them to int/double, conditionally populates the packet, finalizes, and flushes every write. Risks/study notes: this is Android-only in practice, with non-Android builds logging an error and returning `nullopt`; aggressive flushing trades space for reliability in slow-writing/discard-buffer scenarios.

## `sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source.h`
Purpose: declares the data source implementation and its test seam for property reading. Key state is the task runner, trace writer, polling interval, and `WeakPtrFactory` used to schedule recurring ticks safely.

Integration role: subclass of `ProbesDataSource` with `Start`/`Flush` overrides for traced-probes lifecycle management. Study note: `ReadProperty` is virtual solely to enable deterministic unit tests.

## `sources/perfetto/src/traced/probes/initial_display_state/initial_display_state_data_source_unittest.cc`
Purpose: validates successful property capture, partial parse failure, and full read failure. The tests override `ReadProperty` and inspect `TraceWriterForTesting` output packets.

Important coverage: confirms invalid brightness strings are simply omitted while valid display-state integers still serialize, and that no `initial_display_state` submessage is emitted if both reads fail. Study note: this locks in the datasource’s permissive partial-population behavior.

## `sources/perfetto/src/traced/probes/journald/BUILD.gn`
Purpose: GN build definition for the Linux journald probe added in 2026. It links probe infrastructure, Linux config/trace protos, and `dl` because the implementation loads `libsystemd` dynamically.

Important symbols/configuration: separates runtime source set from test-only unit-test set; no direct systemd header dependency is encoded here because the implementation avoids compile-time linkage. Integration role: makes `linux.systemd_journald` an optional traced probe on supported Linux builds.

## `sources/perfetto/src/traced/probes/journald/journald_data_source.cc`
Purpose: implements a journald-backed probe that dynamically loads `libsystemd`, tails local journal entries, filters by priority/identifier/unit, and writes them as trace packets. It avoids compile-time `sd-journal.h` dependency by locally declaring function-pointer typedefs and a small `sd_id128_t`.

Important symbols/configuration: `LoadSdJournalApi` `dlopen`s `libsystemd.so.0` and resolves required symbols; `Start` opens the journal, constructs match/disjunction/conjunction filters from `SystemdJournaldConfig`, seeks to tail, registers an fd watch, and drains races before returning; `ReadJournalEntries` iterates entries, sets monotonic timestamps, enumerates fields, and extracts known keys like `MESSAGE`, `SYSLOG_IDENTIFIER`, `_PID`, `_SYSTEMD_UNIT`, etc. Risks/study notes: failure paths mostly log and disable the datasource; the loaded library handle is never explicitly `dlclose`d; `Flush` emits stats by reusing the `journald_event` packet type, so consumers must distinguish normal event fields from stats fields.

## `sources/perfetto/src/traced/probes/journald/journald_data_source.h`
Purpose: declares the journald datasource, configuration-derived filters, and simple `Stats` counters. It forward-declares `sd_journal` and hides the dynamically loaded API behind a private `SdJournalApi` struct.

Integration role: standard `ProbesDataSource` subclass with fd-watch-driven ingestion and explicit `Flush`. Study note: the header exposes `stats()` for tests/inspection but keeps all journald API details private.

## `sources/perfetto/src/traced/probes/journald/journald_data_source_unittest.cc`
Purpose: lightweight constructor/descriptor/flush safety tests for the journald datasource. The tests mainly assert “does not crash” properties when no journal is started or only config parsing occurs.

Important coverage: default stats are zero, `Flush` before `Start` still invokes the callback, config raw parsing accepts min-priority and filter lists, and the static descriptor name is correct. Study note: behavior under live journal input is not unit-tested here.

## `sources/perfetto/src/traced/probes/main.cc`
Purpose: trivial traced-probes entry point. It delegates `main(argc, argv)` directly to `perfetto::ProbesMain`.

Integration role: keeps executable startup logic centralized in the traced library rather than the binary wrapper. Study note: there is no argument preprocessing here.

## `sources/perfetto/src/traced/probes/metatrace/BUILD.gn`
Purpose: GN build definition for the metatrace datasource. It depends on tracing core and service because it bridges probe lifecycle with the service-side `MetatraceWriter`.

Integration role: packages `metatrace_data_source.{cc,h}` as a probe source set. Study note: there is no dedicated unittest target in this snippet.

## `sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.cc`
Purpose: wraps `MetatraceWriter` as a probe datasource so tracing sessions can capture Perfetto’s own metatrace events. `Start` allocates/enables the writer with `metatrace::TAG_ANY`; `Flush` delegates to `WriteAllAndFlushTraceWriter`.

Important symbols/configuration: descriptor name comes from `MetatraceWriter::kDataSourceName`; destructor disables metatracing. Integration role: bridge between probe lifecycle and tracing-service metatrace infrastructure. Risk/study note: destructor assumes `metatrace_writer_` was initialized before disable is called.

## `sources/perfetto/src/traced/probes/metatrace/metatrace_data_source.h`
Purpose: declares the small metatrace datasource wrapper. State is minimal: task runner, deferred `TraceWriter`, and owned `MetatraceWriter`.

Integration role: standard `ProbesDataSource` implementation used to expose service metatrace through the probes process. Study note: all interesting behavior is delegated to `MetatraceWriter`.

## `sources/perfetto/src/traced/probes/packages_list/BUILD.gn`
Purpose: GN build rules for both the `packages_list_parser` utility library and the `android.packages_list` datasource, plus unit tests. The datasource depends on Android config/trace protos, regex support, and common Android CPU-per-UID polling helpers.

Integration role: separates parsing logic from datasource logic to enable independent reuse and testing. Study note: unit tests cover both layers through a shared test target.

## `sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.cc`
Purpose: reads `/data/system/packages.list`, filters packages by exact names and/or regexes, and emits package metadata either once at startup or incrementally when UIDs show CPU activity. It supports an “only write on CPU use every N ms” mode backed by `AndroidCpuPerUidPoller`.

Important symbols/configuration: `ParsePackagesListStream` precompiles regex filters and inserts matching `Package`s into an `unordered_multimap<uint64_t, Package>` keyed by UID; config `only_write_on_cpu_use_every_ms` is clamped to at least 60 s, with `0` meaning write everything immediately. In polling mode, the first poll is ignored to avoid stale historical CPU usage, then newly seen UIDs trigger incremental packet emission. Risks/study notes: `packages_parse_error_` and `packages_read_error_` are set from filesystem parsing but the header shows no in-class initialization, so constructor/startup correctness depends on normal assignment before reads; `WriteIncrementalPacket` creates a packet but never explicitly finalizes or flushes it in the shown code, which deserves follow-up in surrounding writer semantics.

## `sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.h`
Purpose: declares the packages-list datasource, package-stream parser entry point, and incremental-state management. It stores filters, parsed packages keyed by UID, seen UIDs, poller, task runner, writer, and parse/read error flags.

Integration role: combines static package metadata with runtime CPU-per-UID evidence to reduce trace volume. Study note: `GetWeakPtr()` is declared but not defined or used in the visible `.cc`; scheduling instead directly uses `weak_factory_.GetWeakPtr()`.

## `sources/perfetto/src/traced/probes/packages_list/packages_list_parser.cc`
Purpose: parses one line of Android `packages.list` into a `Package` struct. It tokenizes by spaces and decodes selected positional fields: name, uid, debuggable, profileable-from-shell, version code, profileable, and installed-by.

Important symbols/configuration: parsing uses `strtoll` with end-pointer validation and logs per-field parse failures. Risks/study notes: the parser is positional and ignores missing trailing fields, so compatibility depends on file format stability; it mutates only the known indices and otherwise returns `true` even if some later optional fields are absent.

## `sources/perfetto/src/traced/probes/packages_list/packages_list_parser.h`
Purpose: declares the `Package` data structure and single-line parser. The struct models package metadata visible in the parser: name, uid, debuggability/profileability flags, version code, and installer.

Integration role: shared by standalone parsing logic and the datasource that emits package metadata packets. Study note: `profileable` is parsed but the datasource currently serializes only `profileable_from_shell`, not `profileable`, in the visible code.
