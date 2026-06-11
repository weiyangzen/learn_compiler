## `sources/babeltrace/tests/lib/test-bt-values.cpp`
- Purpose/key symbols: Catch2 coverage for the C++ `bt2::Value` wrappers: `NullValue`, scalar value types, `StringValue`, `ArrayValue`, `MapValue`, `createValue()`, equality operators, and deep `copy()`. Helpers `testScalarValue()` and `testScalarValueEquality()` remove repetition across scalar types.
- Dependencies/integration: Exercises both high-level wrappers from `cpp-common/bt2/value.hpp` and low-level C APIs like `bt_value_array_set_element_by_index()` and `bt_value_map_extend()`, so it validates wrapper/C API interop and ownership bridging through `libObjPtr()`.
- Risks/study notes: Assertions emphasize type tags, mutation, container insertion/overwrite, iteration (`MapValue::forEach()`), and deep-copy identity separation. Good file to study wrapper ergonomics and reference semantics, but it only checks visible behaviors, not failure paths or allocator edge cases.

## `sources/babeltrace/tests/lib/test-fields.cpp`
- Purpose/key symbols: Minimal regression tests for `bt2::StringField::clear()`, using `StringFieldRunIn` plus `StringFieldFixture` to materialize a real payload string field in a graph execution context.
- Dependencies/integration: Relies on `utils/run-in.hpp` to create a source component, trace class, event class, event message, and payload field before calling the lambda under test.
- Risks/study notes: Focus is narrow: only value reset and length reset after `clear()`. Good example of how field APIs are only valid once bound to instantiated trace IR objects.

## `sources/babeltrace/tests/lib/test-graph-topo.cpp`
- Purpose/key symbols: Verifies graph topology callback ordering and error behavior. Main symbols are `CurrentTest`, `EventType`, `Event`, `events`, `TestSource`, `TestSink`, listener callbacks, and helpers `hasEvent()`/`eventPos()`.
- Dependencies/integration: Mixes C++ user component classes (`UserSourceComponent`, `UserSinkComponent`) with C graph listeners (`bt_graph_add_*_listener`). `graph->connectPorts()` is the integration point whose side effects are observed.
- Risks/study notes: Important for ordering guarantees: graph port-added listeners can fire around component `_inputPortConnected`/`_outputPortConnected` hooks, and a source may add a new port from inside a connection callback. Error tests confirm partial callback execution before exceptions propagate.

## `sources/babeltrace/tests/lib/test-mip.cpp`
- Purpose/key symbols: Template-driven tests for `bt_get_greatest_operative_mip_version()`. `TestSink<LowerV, UpperV, WithErrorV>` advertises supported MIP ranges or throws, while `testCommon()` asserts status and chosen version.
- Dependencies/integration: Uses component descriptor sets and C++ component-class factories from `component-class-dev.hpp`; the tested API is pure C but fed with generated C++ sink classes.
- Risks/study notes: Encodes interval-intersection behavior, no-match behavior, and error propagation from `_getSupportedMipVersions()`. Useful as the smallest reference for supported-MIP negotiation.

## `sources/babeltrace/tests/lib/test-plugin-init-fail.cpp`
- Purpose/key symbols: Confirms `bt2::findAllPluginsFromDir()` behavior when a plugin load/init fails, both in fail-fast and ignore-load-error modes.
- Dependencies/integration: Depends on plugin-loading wrappers, `bt_current_thread_take_error()`, and inspection of the error cause stack through `bt_error_*` plus `bt2c::CStringView`.
- Risks/study notes: The first test asserts the leaf cause message originates from the plugin’s init function, so error-cause ordering matters. This is a narrow but important contract for diagnostics.

## `sources/babeltrace/tests/lib/test-plugins.cpp`
- Purpose/key symbols: Broad plugin API smoke tests: file/dir discovery, environment-based search, plugin metadata, component-class discovery, query execution, and graph instantiation. Helpers `intEnvVar()` and `testPluginPath()` support fixture setup.
- Dependencies/integration: Uses `glib` env helpers, `fmt`, C++ plugin/query/graph wrappers, and test plugins under `PLUGINS_DIR`. The `SfsPluginFixture` caches a plugin set for repeated metadata/class tests.
- Risks/study notes: Confirms plugin initialize/finalize hooks via env vars, validates version/author/license/path metadata, and checks `BABELTRACE_PLUGIN_PATH` parsing. Directory count permits `.la` variance, so some platform/build variability is expected.

## `sources/babeltrace/tests/lib/test-remove-destruction-listener-in-destruction-listener.cpp`
- Purpose/key symbols: Regression test for removing destruction listeners from within another destruction listener on the same trace class or trace. Uses static `ListenerData` blocks and a `RunIn` subclass to set listeners up.
- Dependencies/integration: Directly exercises C destruction-listener APIs for `bt_trace_class` and `bt_trace`, but creation/lifetime are orchestrated through the `RunIn` harness.
- Risks/study notes: Covers three tricky cases: removing self, removing an already-called listener, and removing a not-yet-called listener. Expected result is that the removed future listener (`*Data5`) never runs.

## `sources/babeltrace/tests/lib/test-simple-sink.cpp`
- Purpose/key symbols: Tests the C “simple sink component” API. Core symbols are `TestData`, `simpleSinkInitFunc`, `simpleSinkConsumeFunc`, `simpleSinkFiniFunc`, `DummySource`, and `SimpleSinkTestFixture`.
- Dependencies/integration: Builds a real graph with a user C++ source and a C-level simple sink added via `bt_graph_add_simple_sink_component()`, then drives it with `bt_graph_run_once()`.
- Risks/study notes: Maps init/consume status codes to graph status codes, verifies the auto-created input port is named `in`, and checks finalization happens only on component destruction (`_graph.reset()`), not just after `END`.

## `sources/babeltrace/tests/lib/test-trace-ir-ref.cpp`
- Purpose/key symbols: Two reference-management tests: a C++ Trace IR ownership scenario (`getRefCount()`, `createTc1()`, `testExampleScenario()`) and a legacy CTF writer smoke test. It uses internal `bt_object.ref_count` inspection via `common/object-struct.h`.
- Dependencies/integration: Couples public C++ trace IR wrappers with private object-layout knowledge for the first half, then uses the old `babeltrace2-ctf-writer` C API for end-to-end trace generation in the second half.
- Risks/study notes: The refcount scenario validates parent/child retention rules when users hold `TraceClass`, `StreamClass`, or `EventClass` references independently. It is valuable for studying lifetime propagation, but it relies on internal structs, so it is tightly coupled to implementation details.

## `sources/babeltrace/tests/lib/utils/run-in.cpp`
- Purpose/key symbols: Implements a reusable “run code inside a graph lifecycle” harness. Key pieces are no-op virtual hooks on `RunIn`, `RunInSourceMsgIter`, `RunInSource`, and `runIn()`.
- Dependencies/integration: Uses generated source component classes, query execution, graph creation, plugin lookup (`utils` plugin, `dummy` sink), port data storage, and graph run semantics to invoke user hooks in query/init/message-iterator contexts.
- Risks/study notes: This is infrastructure used by multiple tests to obtain valid execution contexts without duplicating graph boilerplate. It assumes the `utils` plugin and `dummy` sink exist; missing plugin availability would break all dependent tests.

## `sources/babeltrace/tests/lib/utils/run-in.hpp`
- Purpose/key symbols: Declares the `RunIn` hook interface (`onQuery`, `onCompInit`, `onMsgIterInit`, `onMsgIterNext`) and the `runIn()` entry point.
- Dependencies/integration: Pulls in self-component/self-port/self-message-iterator wrapper types so test code can override lifecycle callbacks with type-safe C++ APIs.
- Risks/study notes: The header is intentionally small; its main role is to standardize graph-context test scaffolding. Study this before reading tests that subclass `RunIn`.

## `sources/babeltrace/tests/param-validation/test-param-validation.cpp`
- Purpose/key symbols: Table-driven tests for parameter validation descriptors. `runTest()` parses parameter strings, runs `bt_param_validation_validate()`, and checks either success or substring-matched error text.
- Dependencies/integration: Combines `bt_param_parse()` output with descriptor builders from `plugins/common/param-validation/param-validation.h`, including nested map/array/string-choice/custom validation cases.
- Risks/study notes: Good coverage of error-path formatting, especially nested parameter paths like `carottes[1].poireau`. Since assertions match substrings, the tests protect message content but allow surrounding formatting drift.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bin-info-test.cpp`
- Purpose/key symbols: Native tests for debug-info binary lookup helpers. `TestConfig`, `build_id_to_bin()`, `load_config()`, and `subtest_*()` drive scenarios for ELF-only, bundled DWARF, build-ID DWARF, and debug-link DWARF.
- Dependencies/integration: Exercises `lttng-utils/debug-info/bin-info.hpp`, `bt_fd_cache`, GLib path helpers, and environment-provided architecture-specific addresses/offsets assembled by outer Python tests.
- Risks/study notes: Strongly ABI-sensitive: expected addresses, offsets, CRCs, and build IDs come from prebuilt test assets. It validates both symbol name lookup and source-location recovery, including failure on invalid addresses.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/Makefile`
- Purpose/key symbols: Produces four binary-layout variants of `libhello-so`: full DWARF, stripped ELF-only, split DWARF by build ID, and split DWARF by GNU debug link. `BUILD_ID_*`, `OBJS`, and the `objcopy` rules are the important configuration.
- Dependencies/integration: Requires a compiler, `objcopy`, `lttng-ust`, and the local source objects `tp.o`/`libhello.o`. Output layout is consumed by the debug-info and DWARF tests.
- Risks/study notes: This file defines the artifact semantics the tests assume, including fixed build ID bytes and debug-prefix remapping. The debug-link recipe mutates temporary files in place, so command correctness matters for reproducibility.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/libhello.c`
- Purpose/key symbols: Tiny shared-library payload exposing `foo()`, `bar()`, and `baz()`, each emitting LTTng tracepoints and a `printf()`.
- Dependencies/integration: Includes `tp.h` with `TRACEPOINT_DEFINE`; the generated symbol/debug layout is what debug-info tests inspect for function name and source-line mapping.
- Risks/study notes: Source line placement matters because tests assert exact line numbers for `printf` and tracepoint call sites. Even small edits can invalidate address/line expectations.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/libhello.h`
- Purpose/key symbols: Header declaring `foo()`, `bar()`, and `baz()`.
- Dependencies/integration: Used by `main.c`; otherwise simple interface glue for the test binary set.
- Risks/study notes: Low risk by itself; mainly exists so the generated binaries resemble a normal library/executable split.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/main.c`
- Purpose/key symbols: Minimal executable calling `foo()`, `bar()`, and `baz()` in sequence.
- Dependencies/integration: Depends on `libhello.h` and `tp.h`; primarily useful for building/running the sample library if needed.
- Risks/study notes: Not referenced directly by the visible tests, but it completes the sample program environment.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/tp.c`
- Purpose/key symbols: Instantiates LTTng tracepoint probe code via `TRACEPOINT_CREATE_PROBES` and `tp.h`.
- Dependencies/integration: Required companion translation unit for the tracepoint provider declared in `tp.h`.
- Risks/study notes: Standard LTTng UST pattern; changes here affect generated probe objects and potentially debug symbol layout.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/bins/tp.h`
- Purpose/key symbols: Declares tracepoint provider `my_provider` with two events, `my_first_tracepoint` and `my_other_tracepoint`, and their payload fields.
- Dependencies/integration: Uses `<lttng/tracepoint.h>` plus the standard `TRACEPOINT_INCLUDE`/header-multi-read pattern; included by both producer code and probe instantiation code.
- Risks/study notes: Event field names and macro expansion shape LTTng-generated code. Because line numbers are tested elsewhere, edits can have downstream effects beyond tracing semantics.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/dwarf-test.cpp`
- Purpose/key symbols: Tests low-level DWARF helpers with and without debug info. Uses `bt_dwarf_cu_*`, `bt_dwarf_die_*`, and libdw’s `dwarf_begin()/dwarf_end()`.
- Dependencies/integration: Reads architecture-specific sample binaries from `DWARF_DATA_DIR`; relies on GLib path construction and raw file descriptors.
- Risks/study notes: Checks both failure on stripped ELF and successful DIE traversal/tag/name extraction on full DWARF. The test is sensitive to the sample binary’s first CU/DIE layout.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_bin_info.py`
- Purpose/key symbols: Python parametrization wrapper for `bin-info-test.bin` across multiple architectures. `_ARCH_PARAMS` supplies arch-specific addresses/offsets/CRC values; `_run_bin_info_test()` injects them via env vars.
- Dependencies/integration: Uses `bt_tests_utils` to locate built Catch2 binaries and execute named test cases against per-arch test asset directories.
- Risks/study notes: Hard-coded arch data is part of the ABI contract for the compiled samples. If binaries change, this mapping must be updated in lockstep.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_dwarf.py`
- Purpose/key symbols: Parametrized runner for `dwarf-test.bin` across supported architectures.
- Dependencies/integration: Uses `bt_tests_utils` and `DWARF_DATA_DIR` injection to feed the correct sample binary directory into the C++ test executable.
- Risks/study notes: Thin orchestration layer; failures usually indicate either missing built test binaries or drift in the DWARF sample artifacts.

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_succeed_debug_info.py`
- Purpose/key symbols: End-to-end tests for the `lttng-utils.debug-info` filter component. It compares `sink.text.details` output with and without the filter and checks one trace with explicit expected enriched output.
- Dependencies/integration: Uses Python `bt2` component classes, `bt_tests_utils.convert*`, temporary files, MIP-version parametrization, and the `lttng-utils` plugin’s `debug-info` filter.
- Risks/study notes: The comparison tests assert the filter is transparent when traces lack debug-info fields. The explicit trace test hard-codes an x86-64 target-prefix, so coverage is architecture-focused rather than generic.

## `sources/babeltrace/tests/plugins/flt.utils.muxer/test_clock_compat.py`
- Purpose/key symbols: Systematic compatibility matrix for muxer clock-class handling across MIP 0 and 1. Key symbols are `_MsgType`, `_TestSourceData`, `_TestSourceIter`, `_run_graph()`, `_should_skip()`, and many clock-class factory helpers.
- Dependencies/integration: Builds synthetic Python source components, connects them to the real muxer and dummy sink, and inspects raised `bt2._Error` causes for compatibility diagnostics.
- Risks/study notes: Encodes subtle ordering assumptions: first source must win the muxer ordering, so some combinations are skipped when message shape would force the opposite. Error-message prefixes are part of the asserted API contract.

## `sources/babeltrace/tests/plugins/flt.utils.muxer/test_succeed_muxer.py`
- Purpose/key symbols: Success-path ordering tests for muxer output. A shared `_MsgIter` plus many specialized source components (`_BasicTsOrderingSrc`, `_DiffEcIdSrc`, `_MultiMsgIterOrderingSrc`, etc.) generate deterministic tie-break scenarios.
- Dependencies/integration: Uses `bt2` Python source components and `btu.convert_sink_text_details_test()` against `.expect` files for output verification.
- Risks/study notes: Valuable for understanding muxer deterministic ordering keys: timestamps first, then properties like event class ID/name, stream class ID/name, stream ID/name, trace name, and packet/message type. The expectations are implementation-specific, not just semantic.

## `sources/babeltrace/tests/plugins/flt.utils.trimmer/test_succeed_trimmer.py`
- Purpose/key symbols: Exhaustive trimming-output matrix for the `flt.utils.trimmer` filter. `_Src` and `_MsgIter` generate streams with optional packet messages and optional stream message clock snapshots; `_EXPECTED` captures exact resulting detail output.
- Dependencies/integration: Uses `bt2` Python trace IR generation, `sink.text.details`, and optionally the trimmer component with `begin`/`end` params.
- Risks/study notes: This file documents trimmer semantics in detail, including synthesized stream/packet boundary timestamps and behavior when stream messages have unknown clock snapshots. `_EXPECTED` is effectively executable specification data.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-double.c`
- Purpose/key symbols: Generates a tiny CTF writer trace containing one event with a 64-bit floating-point payload field `dbl`.
- Dependencies/integration: Uses the legacy `babeltrace2-ctf-writer` API, big-endian byte order, and `common/assert.h`; consumed by sink round-trip tests.
- Risks/study notes: Exponent/mantissa digits are explicitly set to 11/53, so this tests double encoding rather than generic float support.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/gen-trace-float.c`
- Purpose/key symbols: Same pattern as `gen-trace-double.c`, but generates a 32-bit floating-point payload field `flt` with value `-28.4751`.
- Dependencies/integration: Same old CTF writer dependency chain; used as generated input for sink round-trip coverage.
- Risks/study notes: Explicit 8/24 exponent/mantissa settings make this a focused float-encoding test asset.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/succeed/test_succeed_sink_ctf.py`
- Purpose/key symbols: End-to-end success tests for `sink.ctf.fs`, covering generated float/double traces plus existing metadata-variant traces, and both CTF 1.8 and 2 output.
- Dependencies/integration: Uses generator binaries when `is_generated` is true, then converts with `sink.ctf.fs`, then reads back with `sink.text.details` against expectation files.
- Risks/study notes: This validates round-trip readability and metadata emission, not raw binary layout. The parameter matrix shows which cases are generated vs. preexisting fixtures.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_assume_single_trace.py`
- Purpose/key symbols: Verifies `assume-single-trace=True` output layout. `_MySrc` emits a single trace/stream/event, and the fixture converts it once for multiple assertions.
- Dependencies/integration: Uses Python source components, `sink.ctf.fs`, and `btu.tcmi_events()` for read-back.
- Risks/study notes: The main contract is directory shape: direct `metadata` plus stream file at the target path, not a nested per-trace directory.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_create_lttng_index.py`
- Purpose/key symbols: Detailed tests for `create-lttng-index` behavior and on-disk `.idx` layout. Key pieces are `_parse_index_file()`, `_IdxHeader`, `_IdxEntry`, synthetic `_Src`, `_convert()`, and mode tests for `always`/`auto`/`never`.
- Dependencies/integration: Uses `struct` to parse the binary index format, `sink.ctf.fs` for writing, `src.ctf.fs`/`btu.tcmi_events()` for read-back, and trace environment `tracer_name` to trigger LTTng auto-detection.
- Risks/study notes: Strong ABI coverage: magic, version, entry size, per-packet contiguity, bit/byte conversions, synthetic single-packet indexing for non-packetized streams, and fallback behavior when the index is corrupted.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_stream_names.py`
- Purpose/key symbols: Confirms output stream file naming and deduplication. `_MsgIter` creates three streams, including duplicates and one named `metadata`.
- Dependencies/integration: Converts with `sink.ctf.fs` and inspects filesystem outputs plus read-back via `btu.tcmi_events()`.
- Risks/study notes: Important filesystem-safety behavior: stream data files must not collide with each other or with the reserved metadata filename.

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_tc_workaround.py`
- Purpose/key symbols: Verifies the Trace Compass `cpu_id` metadata workaround under different `ctf-version` and `create-lttng-index` settings. `_Src` creates a packet context field with member `cpu_id`.
- Dependencies/integration: Uses `sink.ctf.fs` output metadata bytes as the test oracle, not round-tripped events.
- Risks/study notes: The distinction between escaped `_cpu_id` and unescaped `cpu_id` is asserted bytewise. This is a narrow compatibility contract for downstream tooling, especially in CTF 1.8.

## `sources/babeltrace/tests/plugins/sink.text.details/test_succeed_details.py`
- Purpose/key symbols: Parametrized golden-output tests for `sink.text.details` across option combinations, CTF versions, and MIP versions. `_find_expect_file()` resolves the most specific expectation file available.
- Dependencies/integration: Uses auto source component specs on sample traces and normalizes stream names away because `src.ctf.fs` embeds absolute paths.
- Risks/study notes: Good map of supported rendering toggles (`compact`, `with-data`, `with-metadata`, `with-time`, etc.). The test matrix explicitly excludes invalid CTF2/MIP0 combinations.

## `sources/babeltrace/tests/plugins/sink.text.pretty/test_enum.py`
- Purpose/key symbols: Validates pretty-printer formatting of enumeration fields, including plain enums, overlapping mappings, negative values, and bit-flag display. `_Src` builds enum field classes from mapping dictionaries supplied through `obj`.
- Dependencies/integration: Uses `sink.text.pretty` with `print-enum-flags=True`, writes output to a temp file, and normalizes token order with `sorted_enum_output()` because mapping insertion order is not semantically important.
- Risks/study notes: This is the clearest spec for enum rendering behavior, including `<unknown>`, multiple labels for same value, and mixed range/bit-flag cases.

## `sources/babeltrace/tests/plugins/sink.text.pretty/test_pretty.py`
- Purpose/key symbols: Two focused tests for `sink.text.pretty`: unconnected-port failure and pretty-printing of bit-array fields from a real CTF2 trace.
- Dependencies/integration: Uses direct `bt2.Graph()` setup for the configuration error path and `btu.convert()` for the success path.
- Risks/study notes: The first test locks down an error message on graph run with a disconnected sink input port. The second uses a golden file, so output formatting stability matters.

## `sources/babeltrace/tests/plugins/src.ctf.fs/field/conftest.py`
- Purpose/key symbols: Custom pytest collector for `.mp` field tests plus helpers to materialize CTF metadata/data and stringify decoded payload fields. Major symbols are `_field_to_str()`, `_make_ctf_*_metadata()`, `_make_ctf_data()`, `_FieldTestItem` subclasses, and `pytest_collect_file()`.
- Dependencies/integration: Bridges `moultipart`, `normand`, `bt2`, and `bt_tests_utils`. It synthesizes temporary traces, then either compares decoded payload text or validates leaf error-cause messages.
- Risks/study notes: This file is effectively a mini test framework for field decoding. `_field_to_str()` embeds formatting policy for many field kinds, so failures may reflect either decoder behavior or this normalization layer.

## `sources/babeltrace/tests/plugins/src.ctf.fs/succeed/gen-trace-simple.c`
- Purpose/key symbols: Generates a simple big-endian CTF writer trace with 25 events, each carrying a signed 8-bit integer field `first` and string field `second`.
- Dependencies/integration: Uses the legacy CTF writer API and is consumed by source-plugin success tests.
- Risks/study notes: Produces a nontrivial event sequence with increasing timestamps, making it useful for validating basic event decoding and ordering.

## `sources/babeltrace/tests/plugins/src.ctf.fs/succeed/test_succeed_src_ctf.py`
- Purpose/key symbols: Success-path tests for `src.ctf.fs`, covering generated traces, many canned trace fixtures, packet-end quirks, clock-offset merge behavior, and `force-clock-class-origin-unix-epoch`. `_find_expect_file()` handles version/MIP-specific golden files.
- Dependencies/integration: Uses generator binaries, `mctf` chunk generation, `sink.text.details`, dummy sink, and `bt2.AutoSourceComponentSpec`.
- Risks/study notes: This file doubles as a behavior catalog for `src.ctf.fs`: supported CTF/MIP combos, packet-end correction, metadata trailing-byte warnings, and multi-trace origin normalization.

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_deterministic_ordering.py`
- Purpose/key symbols: Tests deterministic packet-copy selection when multiple input paths provide identical trace UUIDs with conflicting packet quality.
- Dependencies/integration: Uses `src.ctf.fs` with explicit `inputs` ordering and either dummy sink or `sink.text.details` output comparison.
- Risks/study notes: The critical assumption is implementation-specific lexicographic sorting of input paths; the tests explicitly document that and validate both error and success cases around corrupted-vs-clean packet copies.

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_fail_src_ctf.py`
- Purpose/key symbols: Negative tests for invalid traces and unsupported CTF2/MIP0 pairing. Each case asserts a representative leaf error message substring.
- Dependencies/integration: Uses `src.ctf.fs` plus dummy sink through `btu.convert()`.
- Risks/study notes: This file is a compact catalog of failure classes the source plugin should surface cleanly: invalid packet sizes, bad metadata syntax, invalid field-class structures, incomplete packets, and empty metadata.

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_metadata_info.py`
- Purpose/key symbols: Tests the `metadata-info` query object of `src.ctf.fs`, including wrong top-level param type, normal metadata text extraction, nonexistent path, and empty metadata failure.
- Dependencies/integration: Uses `bt2.QueryExecutor` directly against the `ctf` plugin’s `fs` source component class.
- Risks/study notes: CRLF normalization is explicitly handled before comparing expected metadata text, so the query result is treated as textual content rather than byte-for-byte metadata.

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_support_info.py`
- Purpose/key symbols: Tests the `babeltrace.support-info` query object, mainly the reported `group` identity for session-rotation traces and zero weight for unusable input.
- Dependencies/integration: Queries the `ctf.fs` component class directly and feeds directory inputs from both CTF versions.
- Risks/study notes: The expected group strings encode trace identity semantics, especially UUID-derived grouping across rotated session directories.

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_trace_info.py`
- Purpose/key symbols: Extensive tests for the `babeltrace.trace-infos` query object: clock-class offsets, parameter type validation, generated port-name formatting, missing ranges, tracefile rotation ranges, and LTTng-specific timestamp quirks.
- Dependencies/integration: Uses direct query execution against `ctf.fs`, regex matching for port names, and many sample traces.
- Risks/study notes: This is a high-value spec for metadata/query consumers. It asserts exact numeric ranges after offset application and after LTTng quirk fixups, so implementation changes here are externally visible.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/base-2.15.json`
- Purpose/key symbols: Static session-list fixture describing one live session named `trace-with-index`, using a CTF2-style sample path under `2/succeed/...`.
- Dependencies/integration: Intended as mock input data for `src.ctf.lttng-live` tests or fixtures that emulate a relay/session listing response.
- Risks/study notes: Schema is simple but semantically important: session `id`, host metadata, timer frequency, client count, and trace path are the fields consumers will parse.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/base.json`
- Purpose/key symbols: Same session fixture shape as `base-2.15.json`, but pointing at the CTF1 sample path under `1/succeed/...`.
- Dependencies/integration: Provides a version-specific baseline for live-session listing tests.
- Risks/study notes: The distinction from `base-2.15.json` is only the trace path versioning, implying tests likely reuse the same logical scenario across protocol/data-version variants.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/conftest.py`
- Purpose/key symbols: Defines a module-scoped pytest fixture `live_comp_cls()` returning the `ctf` plugin’s `lttng-live` source component class.
- Dependencies/integration: Pure Python `bt2.find_plugin("ctf").source_component_classes["lttng-live"]`.
- Risks/study notes: Thin fixture layer, but centralizes component-class lookup for live-plugin tests.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/inactivity-discarded-packet.json`
- Purpose/key symbols: Mock live-session fixture for a trace with indexed packets and a `beacons` map specifying `"stream_0": [80]`.
- Dependencies/integration: Designed to emulate live behavior around inactivity/beacon handling for a specific packet-sequence scenario.
- Risks/study notes: The `beacons` payload is the interesting part; downstream tests likely interpret those numbers as inactivity positions or notification points.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/invalid-metadata.json`
- Purpose/key symbols: Mock live-session listing containing a trace path to `1/live/invalid-metadata/`.
- Dependencies/integration: Serves as input data for negative live-source tests around metadata parsing failures.
- Risks/study notes: Minimal fixture; its utility depends entirely on the target trace contents referenced by `path`.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions-2.15.json`
- Purpose/key symbols: Multi-session fixture with two `multi-domains` entries and one `trace-with-index`, mixing CTF2-ish paths and a `1/succeed/trace-with-index/` path.
- Dependencies/integration: Models a session-list response containing multiple sessions/domains for live source testing.
- Risks/study notes: The mixed version-looking paths suggest tests care more about listing semantics than strict uniform path versioning.

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions.json`
- Purpose/key symbols: Non-2.15 counterpart to `list-sessions-2.15.json`, with all sample paths under `1/succeed/...`.
- Dependencies/integration: Another static session-list response fixture for live listing behavior.
- Risks/study notes: Like the other JSON fixtures, its structure defines the contract more than any code does; changes affect any parser assumptions in live-source tests.
