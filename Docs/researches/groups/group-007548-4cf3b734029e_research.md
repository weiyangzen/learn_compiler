## `sources/perfetto/src/traced/probes/ftrace/cpu_reader_unittest.cc`
Purpose: exhaustive unit/regression coverage for `CpuReader`, the ftrace ring-buffer page parser and event-to-proto encoder. The file validates low-level binary decoding, page-header parsing, page payload walking, event filtering, packet splitting, metadata extraction, compact sched encoding, generic-event fallback, kprobe handling, frozen-buffer reads, and clock snapshot propagation.

Important symbols/configuration:
- `ConfigForTesting` / `EmptyConfig`: construct `FtraceDataSourceConfig` with controlled filters, compact-sched mode, print filtering, kprobe map, syscall-FD tracking, and optional generic descriptor emission.
- `WithinOneMicrosecond`: timestamp matcher used throughout for ABI-level timestamp checks.
- `MockTracefs`: mock `Tracefs` surface for translation-table and CPU-count interactions.
- `ProtoProvider`, `BundleProvider`, `BinaryWriter`: local test harnesses for generating raw binary event payloads and decoding resulting protobuf bundles.
- `CpuReaderParsePagePayloadTest`: fixture owning `TraceWriterForTesting`, `FtraceMetadata`, `CompactSchedBuffer`, descriptor cache, and `CpuReader::Bundler`.
- Large `ExamplePage` fixtures model real/synthetic ftrace pages, including malformed pages and kernel-version-specific layouts.

Dependencies:
- Core parser/config classes: `cpu_reader.h`, `proto_translation_table.h`, `ftrace_config_muxer.h`, `compact_sched.h`, `event_info.h`, `tracefs.h`.
- Test support and output plumbing: `cpu_reader_support.h`, `TraceWriterForTesting`, gtest/gmock.
- Generated proto APIs for concrete ftrace events, compact sched, generic events, stats, and test-only fake protos.

Integration role:
- Serves as the main behavioral spec for `CpuReader`’s ABI contract with kernel ftrace pages and Perfetto trace packets.
- Confirms integration between translation tables and runtime config filtering.
- Verifies that metadata side channels (`pids`, renamed tasks, fds, inode/device pairs) are populated while parsing.
- Exercises both compile-time proto-backed events and runtime-created generic/self-describing events.

Risks:
- Heavy reliance on hand-authored hex fixtures makes maintenance expensive; parser changes can require broad fixture updates.
- Many assertions encode kernel ABI quirks and historical bugs; refactors can silently regress compatibility if these tests are weakened.
- Some behavior is platform-conditional (`PERFETTO_OS_APPLE`), so parity across hosts is intentionally uneven.
- A few helpers are subtly low-level (`BinaryWriter::WriteFixedString`, absolute timestamp fixture decoding), so misreading endianness/layout would cause misleading failures.

Study notes:
- Good entry points are `ParseSinglePrint`, `ParseSixSchedSwitch`, `ParseAbsoluteTimestamp`, `ProcessPagesForDataSourceError`, and the generic-event tests; together they show the parser pipeline from page header to emitted bundle.
- Compact sched mode buffers sched fields into `CompactSchedBuffer` instead of emitting normal per-event payloads.
- Lost-events markers split bundles and update `previous_bundle_end_timestamp`; this is explicitly tested.
- Generic events support two encodings: legacy `GenericFtraceEvent` payloads and self-describing unknown proto fields plus serialized descriptors.

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.cc`
Purpose: parse per-CPU ftrace stats text from `tracefs` into structured `FtraceCpuStats`/`FtraceStats`.

Important symbols/configuration:
- `ExtractInt`, `ExtractDouble`: minimal helpers that scan for `:` and parse the suffix with `atoi` / `strtod`.
- `DumpCpuStats(std::string, FtraceCpuStats*)`: line-based parser for keys `entries`, `overrun`, `commit overrun`, `bytes`, `oldest event ts`, `now ts`, `dropped events`, and `read events`.
- `DumpAllCpuStats(Tracefs*, FtraceStats*)`: enumerates `Tracefs::NumberOfCpus()`, reads each CPU’s stats text with `ReadCpuStats`, and fills `stats->cpu_stats`.

Dependencies:
- `base::StringSplitter` and `base::StartsWith` for simple text parsing.
- `Tracefs` as the source of per-CPU stats text.
- `FtraceStats` / `FtraceCpuStats` as output structs.

Integration role:
- Bridges textual kernel tracefs stats into Perfetto’s structured stats collection path, likely for diagnostics/health reporting around ftrace buffers.

Risks:
- Parsing is intentionally loose and silent: unknown/malformed lines are ignored, missing `:` returns zero, and `atoi`/`strtod` provide no error reporting.
- Prefix matching order matters; current order correctly checks `"commit overrun"` after `"overrun"` because the latter does not prefix the former, but future keys could collide.
- `DumpAllCpuStats` aborts on the first CPU read failure, so partial stats are not preserved as a success case.

Study notes:
- The parser expects the exact tracefs textual format but tolerates arbitrary spacing after `:`.
- This code is small but operationally important because all counters default to zero on parse failure of individual lines.

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser.h`
Purpose: public declaration surface for CPU stats parsing helpers.

Important symbols/configuration:
- Forward declarations for `Tracefs`, `FtraceStats`, `FtraceCpuStats`.
- APIs:
  - `bool DumpCpuStats(std::string text, FtraceCpuStats*)`
  - `bool DumpAllCpuStats(Tracefs*, FtraceStats*)`

Dependencies:
- Only `<string>` in the header; concrete struct/class definitions are intentionally deferred to implementation users.

Integration role:
- Keeps the parser interface lightweight and avoids pulling ftrace implementation details into dependents.

Risks:
- Raw-pointer API implies caller-owned storage and no null-safety enforcement in the declaration.
- The names say “Dump” but behavior is parse/fill, so semantics are slightly non-obvious without implementation context.

Study notes:
- This header is intentionally thin; most of the real contract is embodied by the accepted tracefs keys in `cpu_stats_parser.cc` and by the unit test.

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser_unittest.cc`
Purpose: unit coverage for `DumpCpuStats` against representative tracefs stats text.

Important symbols/configuration:
- Single test `CpuStatsParserTest.DumpCpu`.
- Fixture text covers all supported keys, including irregular whitespace around `dropped events`.

Dependencies:
- `cpu_stats_parser.h` and `ftrace_stats.h`.
- gtest assertions, including `EXPECT_DOUBLE_EQ` for timestamp fields.

Integration role:
- Locks down the accepted textual format and confirms that integer/double extraction works for typical tracefs output.

Risks:
- Coverage is narrow: no malformed input cases, no `DumpAllCpuStats`, and no missing-key behavior verification.
- Because only one golden example is tested, future changes to accepted labels/order are not strongly constrained.

Study notes:
- The whitespace-tolerant `dropped events` line is the most informative assertion here; it confirms parsing depends only on locating `:` and not on exact spacing.
