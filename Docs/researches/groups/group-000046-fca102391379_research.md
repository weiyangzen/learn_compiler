## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_console.cpp`
Implements Catch2’s plain-text streaming reporter plus local formatting helpers: `ConsoleAssertionPrinter`, `TablePrinter`, `Duration`, `makeRatio`, and `findMax`. It depends on `StreamingReporterBase`, config/test metadata, console colour/textflow utilities, and benchmark stats; it integrates by lazily printing run/test/section headers, formatting assertions and benchmark tables, and rendering totals bars. Risks/study notes: console width math and `findMax` balancing are formatting-sensitive, benchmark table emission relies on exact `ColumnBreak` sequencing, and assertion message printing intentionally filters `Info` in some cases.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_console.hpp`
Declares `ConsoleReporter`, a final `StreamingReporterBase` subclass with a `TablePrinter` and lazy header state. Important hooks are the standard Catch event overrides plus private header/totals helpers; this file is the public interface tying console output to the streaming event model. Risk is mostly contract-based: derived behavior lives entirely in the `.cpp`, so callers depend on correct event ordering and the two booleans tracking run/header emission.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_cumulative_base.cpp`
Builds the in-memory tree used by cumulative reporters: test run -> test cases -> nested sections -> stored assertions/benchmarks. Key symbols are `BySectionInfo`, `Detail::AssertionOrBenchmarkResult`, and the event handlers that populate `m_rootSection`, `m_sectionStack`, `m_deepestSection`, and `m_testCases`; integration role is to defer final rendering until `testRunEndedCumulative()`. Main risk is lifetime correctness: it eagerly materializes expanded assertion expressions because `AssertionResult` may reference temporary decomposed expressions.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_cumulative_base.hpp`
Defines `CumulativeReporterBase`, its generic `Node` wrapper, `SectionNode`, and the lightweight assertion-or-benchmark union using `Optional`. Dependencies are Catch reporter/common interfaces, move helpers, `unique_ptr`, and benchmark/assertion stat types; this is the storage and customization API for reporters like JUnit and SonarQube. Study note: the two flags `m_shouldStoreSuccesfulAssertions`/`m_shouldStoreFailedAssertions` are performance knobs, but reading expansions when disabled is explicitly UB.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_event_listener.cpp`
Provides empty default implementations for every `IEventListener` callback via `EventListenerBase`. Its role is purely ergonomic: listener authors can override only relevant events without implementing the whole interface. Risk is minimal; behavior is intentionally no-op everywhere.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_event_listener.hpp`
Declares `EventListenerBase` as a convenience base over `IEventListener`, exposing all overridable hooks for reporting, listing, and execution lifecycle. Integration role is extension support for third-party listeners registered with Catch. Study note: it uses inherited constructors, so listener instances are still config-bound like reporters.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_helpers.cpp`
Collects shared reporter utilities: duration formatting, duration filtering, filter serialization, list-formatters, `lineOfChars`, and totals printing. Dependencies include config enums, textflow, color, string helpers, `pluralise`, and errno guarding; integration role is common user-facing formatting reused by multiple reporters. Risks: `serializeFilters` assumes non-empty input (`filters.size() - 1`), and output compatibility is intentionally constrained by old Catch2 v2 formats.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_helpers.hpp`
Public declarations for the shared formatting/listing helpers and `lineOfChars`. It is a thin interface layer used by console, compact, XML-ish, and TeamCity-style reporters. Study note: comments explicitly frame backward-compatible CLI/reporter output as part of the contract.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_json.cpp`
Implements a streaming JSON reporter with manual writer-stack management around `JsonObjectWriter`/`JsonArrayWriter`. Important helpers are `writeSourceInfo`, `writeTags`, `writeProperties`, `writeCounts`, plus stack-state methods like `startArray`, `startObject`, `endArray`, `endObject`, and listing support; it integrates by serializing listings, test runs, partial runs, sections, and basic assertions. Risks: output is incomplete/TODO-heavy for assertions/benchmarks, correctness depends on strict stack invariants, and destructor asserts balanced top-level closure.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_json.hpp`
Declares `JsonReporter`, its writer-state enum, stack members, and all streaming/listing overrides. Dependencies are `catch_jsonwriter`, `Timer`, and `StreamingReporterBase`; this is the reporter’s state machine interface. Study note: `m_testCaseTimer` exists but is unused in visible implementation, suggesting planned or leftover timing support.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_junit.cpp`
Implements a cumulative XML reporter shaped like Ant/JUnit output. Key logic includes timestamp generation, tag-derived class naming, duration normalization to 3 decimals, namespace marker rewriting, and tree traversal through `writeRun`, `writeTestCase`, `writeSection`, and `writeAssertion`; it depends on `CumulativeReporterBase`, `XmlWriter`, `Timer`, config/test metadata, and reporter helpers. Risks/study notes: it treats unexpected exceptions specially for `errors`, conflates section hierarchy into testcase names, and skips successful assertion storage for performance.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_junit.hpp`
Declares `JunitReporter` with `XmlWriter`, suite timer, suite stdout/err aggregation, exception count, and `m_okToFail`. Integration role is the cumulative reporter API for JUnit export. Study note: private helpers expose the actual serialization structure; public overrides are intentionally narrow.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_multi.cpp`
Implements `MultiReporter`, fan-out dispatch over listeners and reporters while merging their preference bits. Important behavior is ordered insertion (`addListener` before reporters), stdout replay in `testCasePartialEnded` when some reporters do not capture output, and assertion filtering based on global/default preferences. Risk is coordination: event order and `shouldRedirectStdOut` semantics must remain consistent across heterogeneous reporter stacks.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_multi.hpp`
Declares `MultiReporter` as an `IEventListener` multiplexor holding `m_reporterLikes`, `m_haveNoncapturingReporters`, and `m_insertedListeners`. This is the orchestration interface for combining multiple output consumers under one Catch listener endpoint. Study note: constructor forces `shouldReportAllAssertionStarts = false`, so start events stay opt-in through children.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_registrars.cpp`
Contains the non-template registration backends `registerReporterImpl` and `registerListenerImpl`. Integration role is centralizing registry-hub interaction and shielding static/global registration from throwing by converting reporter registration failures into startup exceptions. Risk is mostly startup-time only; listener registration lacks the same try/catch wrapper visible for reporters.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_registrars.hpp`
Defines reporter/listener registration templates, description-detection machinery (`has_description`), and the `CATCH_REGISTER_REPORTER`/`CATCH_REGISTER_LISTENER` macros. Dependencies include reporter factory interfaces, `unique_ptr`, unique-name macros, and `void_t`; this is the template ABI surface third-party reporters use. Risks/study notes: listener descriptions are optional via SFINAE, and registration is compiled out under `CATCH_CONFIG_DISABLE`.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_sonarqube.cpp`
Implements SonarQube Generic Test Data XML output atop `CumulativeReporterBase`. It groups test cases by source file, writes nested sections as `<testCase>` entries with millisecond durations, and maps failed/skipped assertions to SonarQube result elements using `XmlWriter`; dependencies include config/test metadata, string helpers, reusable streams, and shared reporter helpers. Risk: `okToFail` downgrades all non-OK assertions to `<skipped>`, which is policy-heavy and may hide failures from some consumers.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_sonarqube.hpp`
Declares `SonarQubeReporter` inline-heavy, including constructor, description, and `testRunEndedCumulative`. Integration role is a compact cumulative exporter with one `XmlWriter` member and helper methods for run/file/testcase/section/assertion emission. Study note: like JUnit, it disables successful assertion expansion storage for speed.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_streaming_base.cpp`
Minimal implementation for `StreamingReporterBase`: stores current run info on start and clears `currentTestCaseInfo` on run end. It is the common state carrier for reporters that serialize events incrementally instead of building a tree. Risk is low; correctness depends on derived classes honoring base calls.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_streaming_base.hpp`
Defines the default no-op/stack-maintaining streaming reporter base over `ReporterBase`. Important state is `currentTestRunInfo`, `currentTestCaseInfo`, and `m_sectionStack`; integration role is providing safe defaults and section/test tracking for console/XML/TAP/TeamCity/JSON reporters. Study note: derived overrides that skip base calls can break section stack and current test pointers.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_tap.cpp`
Implements TAP output with a custom `TapAssertionPrinter` that maps Catch result kinds to `ok`/`not ok`, TODO/SKIP markers, expressions, and messages. It depends on streaming reporter state, color helpers, test metadata, config/test spec, and shared helpers; integration role is a line-oriented harness-friendly reporter. Risks: every assertion increments the TAP plan counter, so semantics are assertion-based rather than testcase-based.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_tap.hpp`
Declares `TAPReporter`, a thin `StreamingReporterBase` subclass with only a `counter` member and a few overrides. Constructor preference `shouldReportAllAssertions = true` is central because TAP needs a line per assertion. Study note: it intentionally remains simple and delegates almost all formatting to the local printer in the `.cpp`.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_teamcity.cpp`
Implements TeamCity service-message output with escaping rules for `|`, quotes, newlines, and brackets. Key behavior: starts/finishes suites and tests, converts failed/skipped assertions into `testFailed`/`testIgnored`, emits captured stdout/err, and prints section headers only once per section path using `m_headerPrintedForThisSection`; dependencies include timer, textflow, shared helpers, and string manipulation. Risk is CI-protocol correctness: escaping and message text composition must stay exact or TeamCity parsing breaks.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_teamcity.hpp`
Declares `TeamCityReporter` with a per-test `Timer` and section-header suppression flag. Integration role is the streaming event contract for TeamCity service messages. Study note: `sectionStarting` resets header emission before delegating to the base stack logic.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_xml.cpp`
Implements Catch2’s native XML reporter. Important symbols are `m_xml`, `m_sectionDepth`, `writeSourceInfo`, assertion result-kind serialization, benchmark XML emission, and listing serializers; it depends on config/test spec, version info, list/string helpers, and `StreamingReporterBase`. Risks: section nesting relies on `m_sectionDepth` discipline, XML shape mixes expression container tags with result-kind tags, and benchmark failures/endings must keep element balancing correct.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_xml.hpp`
Declares `XmlReporter`, its timer, `XmlWriter`, section-depth state, and all major streaming/listing hooks. This is the interface for the native XML export path and optional stylesheet hook via `getStylesheetRef()`. Study note: it is non-final, unlike several other reporters, likely to allow stylesheet-specialized subclasses.

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporters_all.hpp`
Convenience umbrella header including all reporter-related Catch2 headers and concrete reporters. Its integration role is developer ergonomics at the cost of compilation time, explicitly documented in comments. Risk is maintenance drift: every added reporter/internal header must be mirrored here.

## `sources/babeltrace/tests/utils/common.c`
Defines `recursive_rmdir()` for test cleanup using `nftw()` with depth-first physical traversal. Key helper `nftw_recursive_rmdir` deletes regular files with `unlink()` and directories on postorder `FTW_DP`; dependencies are POSIX filesystem APIs. Risks: return values from `unlink`, `rmdir`, and `nftw` are ignored, so test helpers may silently fail.

## `sources/babeltrace/tests/utils/common.h`
C header exposing `recursive_rmdir(const char *path)`. It is the shared declaration for C-side test utilities. Study note: no C++ guards are present, so visible intended use is C or compatible C++ translation units.

## `sources/babeltrace/tests/utils/common.hpp`
Small C++ test helper exposing `forEachMipVersion(FuncT&&)` over `0..bt2::getMaximalMipVersion()`. Dependency is `cpp-common/bt2/mip.hpp`; integration role is parameterizing tests across all supported MIP versions. Risk is minimal and bounded to the external maximum version API.

## `sources/babeltrace/tests/utils/env.sh.in`
Generated shell environment bootstrap for running Python/pytest-based tests in-tree or out-of-tree. Important functions/config are OS detection, library search path setup, Windows `PYTHONHOME`, ASan/UBSan `LD_PRELOAD`, vendor pytest selection by Python minor version, plugin path exports, `bt-python-env`/`bt-python`/`bt-pytest`, and reversible state via `bt-deactivate`; it integrates test binaries, Python bindings, plugins, and sanitizers into a sourced shell environment. Risks: heavy use of `eval`, OS-conditional path semantics, and templated build substitutions mean portability bugs or stale build config can break all Python test execution.

## `sources/babeltrace/tests/utils/python/bt_plugin_trace_ir_test.py`
Defines a Python `bt2` source plugin named `trace-ir-test` that generates an event containing a wide cross-section of field classes and MIP-dependent features. Key symbols are helper `c()`, `AllFieldsIter`, and component class `AllFields`; dependencies are private/semi-private `bt2` field/component classes, `math`, and MIP/versioned field-location APIs. Integration role is schema/IR coverage testing; main risk is tight coupling to `bt2` internals (`_Field`, `_UserSourceComponent`, concrete private field classes) and duplicated MIP-0 vs MIP>0 construction branches.

## `sources/babeltrace/tests/utils/python/bt_tests_cli_utils.py`
Provides Python helpers for invoking the built `babeltrace2` CLI and asserting expected `sink.text.details` output. Important pieces are `cli_params_from_obj`, `CliParams`, `run_cli`, and `run_cli_sink_text_details_test`; dependencies are `pathlib`, `subprocess`, `textwrap`, environment-sensitive plugin path joining, and `bt_tests_utils.run`. Risks/study notes: CLI param serialization does not escape special characters in strings, and expectation rewrite behavior is gated by `BT_TESTS_WRITE_EXPECTED`.

## `sources/babeltrace/tests/utils/python/bt_tests_utils.py`
Core Python test utility module for OS detection, subprocess execution, bt2 graph construction, sink-based conversions, build-path mapping, event collection, and plugin/component lookup. Important symbols include `OsType`, `run`, `SinkComponentSpec`, `convert`, `convert_sink_text_details_test`, `build_dir_of_source_file`, `tcmi_events`, `CompClsType`, and `find_comp_cls_in_path`; it integrates the test harness with built executables, plugins, and direct `bt2` graph APIs. Risks: `run()` always captures and replays stderr, graph building assumes `utils.muxer` and one-port filter chaining, and there is duplicated CLI-param serialization logic matching `bt_tests_cli_utils.py`.

## `sources/babeltrace/tests/utils/python/cli_params_to_string.py`
Test helper to print bt2 value objects deterministically, especially maps sorted by key and unsigned integers with a `u` suffix. It depends on concrete `bt2` value wrapper classes and is likely used in assertions/golden outputs around CLI parameter parsing. Risk is explicit type matching: unhandled bt2 value classes raise `TypeError`, so API expansion can break tests.

## `sources/babeltrace/tests/utils/python/mctf.py`
CLI/library for generating multi-file test traces from “moultipart” input, parsing non-metadata parts through `normand` and reformatting metadata, including CTF 2 JSON-array metadata into JSON text sequence form. Important symbols are `ErrorCause`, `Error`, `_normand_parse`, `_reformat_ctf_2_metadata`, `_generate_from_part`, `generate`, and the argparse-driven CLI; dependencies are `normand`, `moultipart`, JSON, and filesystem writes. Risks: it mutates parse state across parts via variables/labels, and error reporting relies on line-number translation from embedded parts.

## `sources/babeltrace/tests/utils/python/moultipart.py`
Parser for a simple multipart text format where parts start with `---` headers and accumulate following non-header lines. Key symbols are `Part`, `_try_parse_header`, and `parse`; it integrates with `mctf.py` as the outer document splitter. Risks/study notes: `parse()` calls `next(in_file)` immediately, so empty input raises `StopIteration` rather than a custom error, and header recognition is regex-based with intentionally simple syntax.

## `sources/babeltrace/tests/utils/python/tjson.py`
Typed JSON wrapper layer that preserves path information for better assertion errors. Important symbols are `Path`, `Val` subclasses (`NullVal`, `BoolVal`, `IntVal`, `FloatVal`, `StrVal`, `ArrayVal`, `ObjVal`), `wrap`, `loads`, and `load`; dependencies are standard `json`, `re`, and `typing` generics. Integration role is test-side JSON inspection with jq-like path strings; risks are deliberate strictness (`TypeError` on mismatches), no slice support for arrays, and only raw JSON types are supported.

## `sources/babeltrace/tests/utils/python/vendor/REUSE.toml`
REUSE licensing metadata for vendored pytest trees and their transitive packages across two bundled pytest versions. It configures SPDX copyright/license annotations by path glob, enabling license compliance for copied Python dependencies. Study note: this is build/legal metadata rather than runtime logic, but it is relevant to source provenance in the test utilities subtree.
