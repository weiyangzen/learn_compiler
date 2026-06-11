## `sources/babeltrace/tests/Makefile.am`
- Purpose: automake manifest for the `tests/` subtree; it packages non-built test assets in `EXTRA_DIST`, defines internal test libraries/programs, and wires the Python test entrypoint in `check-local`.
- Important configuration: `AM_CPPFLAGS` always includes `tests/utils`, then conditionally uses vendored or system `Catch2` and `fmt` via `ENABLE_VENDOR_CATCH2`/`ENABLE_VENDOR_FMT`. Shared link sets are centralized in `COMMON_TEST_LDADD`, `LIB_COMMON_TEST_LDADD`, and `GEN_TRACE_LDADD`.
- Build graph: creates helper libs `utils/libtestcommon.la`, `lib/utils/liblib-utils.la`, optional vendored `utils/catch2/libcatch2.la`, plus many `noinst_PROGRAMS` covering C++ common tests, core library tests, plugin tests, CTF writer tests, parameter validation, trace generators, and optional debug-info binaries.
- Integration role: this file is the test harness hub joining Python pytest suites, compiled unit tests, plugin modules built as libtool modules (`-module -avoid-version`), and generated test traces. `lib_test_plugins_CPPFLAGS` and `lib_test_plugin_init_fail_CPPFLAGS` inject build-dir plugin paths into tests.
- Dependencies visible here: internal libraries under `src/`, `ELFUTILS_LIBS` for debug-info tests, `bt-pytest` plus `utils/env.sh` for Python execution, and many packaged `.expect`/`.json`/binary artifacts in `EXTRA_DIST`.
- Risks/study notes: `EXTRA_DIST` is very large and manually curated, so drift is easy; feature-gated tests (`DEV_MODE`, `ENABLE_DEBUG_INFO`, vendored/system deps) mean coverage depends on configure flags; `check-local` assumes environment setup scripts and pytest wrapper exist and are correct.

## `sources/babeltrace/tests/REUSE.toml`
- Purpose: declares REUSE/SPDX metadata for test assets that are otherwise hard to annotate file-by-file.
- Important configuration: four `[[annotations]]` blocks apply aggregate licensing to `common-data/**`, debug-info binary fixtures, trace expectation/metafile extensions (`**.expect`, `**.mp`, `**.mctf`), and plugin JSON fixtures.
- Dependencies/integration: complements source-level SPDX headers by covering packaged fixture trees used by the test suite.
- Risks/study notes: path-based aggregate annotations are concise but easy to miss when adding new fixture locations or extensions; everything here is marked `CC0-1.0`, so mismatches with actual third-party fixture provenance would matter.

## `sources/babeltrace/tests/bindings/python/bt2/conftest.py`
- Purpose: shared pytest fixtures for Python `bt2` binding tests.
- Important symbols: fixtures `stream_beginning_msg`, `const_stream_beginning_msg`, `stream_end_msg`, `pkt_beginning_msg`, `const_pkt_beginning_msg`, `pkt_end_msg`, `ev_msg`, `const_ev_msg`, and `def_tc`.
- Dependencies: imports `bt2`, `pytest`, `typing`, and a local `utils` module at fixture call time. The fixtures are thin wrappers over helper constructors such as `utils.ev_msg()` and `utils.def_tc()`.
- Integration role: standardizes mutable vs const message objects and provides a fresh default trace class for many tests.
- Risks/study notes: this file assumes `utils` exposes correctly typed helper factories; heavy use of private `bt2` classes like `_EventMessageConst` means tests intentionally track internal binding surfaces, which may be more brittle than public API tests.

## `sources/babeltrace/tests/bindings/python/bt2/test_clock_class.py`
- Purpose: validates Python binding behavior for clock class creation and properties across MIP 0 and MIP 1.
- Important symbols: helper `_raises_in_comp_init()` and parametrized suite `TestClkClsAllMips`; repeated use of `comp_self._create_clock_class(...)` inside `utils.run_in_component_init(...)`.
- Coverage: default attributes, type validation for `name`/`description`/`frequency`/`precision`/`offset`/`origin`, origin exclusivity rules, cycle-to-ns conversion and overflow, user attributes, plus MIP-specific fields such as `uuid` for MIP 0 and `namespace`/`uid`/`accuracy`/custom `ClockOrigin` for MIP 1.
- Dependencies: `bt2`, `pytest`, `uuid`, local `utils`, and `bt2.value.MapValue`. Tests rely on component-init context to exercise creation rules.
- Integration role: this is effectively a compatibility matrix for clock class API semantics across message interchange protocol versions.
- Risks/study notes: assertions include exact exception types and often exact message substrings, so wording changes in validation paths can break tests without semantic regressions; MIP gating logic is a critical study point because fields intentionally change meaning/defaults between versions.

## `sources/babeltrace/tests/bindings/python/bt2/test_clock_offset.py`
- Purpose: unit tests for the `bt2.ClockOffset` value type.
- Important symbols: direct construction via positional and keyword args, property checks for `seconds`/`cycles`, and equality/inequality behavior.
- Dependencies: only `bt2` and `pytest`.
- Integration role: covers a small foundational type reused by clock class and clock snapshot APIs.
- Risks/study notes: tests are intentionally narrow; they verify type validation and comparison semantics, including that comparing to unrelated types returns false instead of raising.

## `sources/babeltrace/tests/bindings/python/bt2/test_clock_snapshot.py`
- Purpose: exercises event default clock snapshot objects, including their associated clock class and nanoseconds-from-origin conversion.
- Important symbols: module-scoped fixture `cs_setup`, custom `MyIter` and `MySrc`, and the produced namespace containing `clk_cls`, `msg`, and `msg_clk_overflow`.
- Dependencies: `bt2`, `pytest`, `types`, local `utils`, and `bt2.clock_class` for concrete const-type checks.
- Integration role: builds a minimal graph/source component pipeline to create real event messages, then inspects `default_clock_snapshot` from const event messages.
- Risks/study notes: relies on graph/message iteration helpers outside this file; overflow behavior is explicitly tested via `2**63`, so arithmetic range handling is part of the binding contract; note the distinction between snapshot numeric comparisons and object identity for the clock class.

## `sources/babeltrace/tests/bindings/python/bt2/test_component.py`
- Purpose: tests runtime component-instance properties for user and generic component objects.
- Important symbols: `_create_comp()` helper, inline user component classes, and reusable `_MySink`.
- Coverage: instance `name`, `logging_level`, `_graph_mip_version`, `cls`, `addr`, finalization via `_user_finalize`, and the type of configuration objects passed to source/filter/sink constructors.
- Dependencies: `bt2` and `bt2.component` internals.
- Integration role: checks the bridge between Python-defined component classes and instantiated components inside a graph.
- Risks/study notes: finalization test depends on object destruction timing after `del`; the file intentionally reaches into private configuration types and `_graph_mip_version`, so it is more of an internal ABI test than a pure public API test.

## `sources/babeltrace/tests/bindings/python/bt2/test_component_class.py`
- Purpose: validates Python user component class definition rules, class metadata extraction, query behavior, and const component-class wrappers.
- Important symbols: `TestClassDef`, `TestUser`, `TestUserQuery`, and `TestConst`.
- Coverage: incomplete-class detection (`_IncompleteUserClass`), default/custom class names, docstring-derived `description` and `help`, class `addr`/equality, `_user_query` behavior including logging level propagation and return-type validation, and `QueryExecutor` against both Python classes and const component-class handles.
- Dependencies: `bt2`, `pytest`, `bt2.QueryExecutor`.
- Integration role: this file checks metaclass-like class registration behavior and the query interface that lets component classes answer discovery/configuration requests.
- Risks/study notes: docstring parsing expectations are exact enough that formatting changes matter; several tests distinguish between user Python classes and const component-class objects, which is a key conceptual split in the binding API.

## `sources/babeltrace/tests/bindings/python/bt2/test_component_descriptor.py`
- Purpose: tests `bt2.ComponentDescriptor`, which packages a component class with params and optional object payload.
- Important symbols: `_DummySink`, fixture `comp_descr`, and invalid-construction tests.
- Dependencies: `bt2`, `pytest`, and an external fixture `dmesg_comp_cls`.
- Integration role: validates argument typing and the rule that `obj` is only valid for Python component classes, not generic/non-Python component classes.
- Risks/study notes: coverage is intentionally constructor/attribute focused; because `dmesg_comp_cls` is external, this file’s non-Python-class path depends on unseen fixture setup.

## `sources/babeltrace/tests/bindings/python/bt2/test_connection.py`
- Purpose: verifies graph connection objects and their upstream/downstream port accessors.
- Important symbols: `_MySrc`, `_MySink`, `conn_env` fixture bundle.
- Dependencies: `bt2`, `pytest`, and internal modules `bt2.port` / `bt2.connection`.
- Integration role: exercises `Graph.connect_ports()` enough to confirm a returned `_ConnectionConst` references the expected input/output ports.
- Risks/study notes: very focused coverage; it checks types and address equality, not broader connection lifecycle behavior.

## `sources/babeltrace/tests/bindings/python/bt2/test_error.py`
- Purpose: validates how Python binding exceptions map to `bt2._Error` and its cause chain.
- Important symbols: failing source/message-iterator/query classes, `_run_failing_graph()`, and `_check_common_cause()`.
- Coverage: current-thread error stealing, error length/iteration/indexing, exception chaining (`raise ... from e`), specific cause subclasses (`_ComponentErrorCause`, `_ComponentClassErrorCause`, `_MessageIteratorErrorCause`), and string rendering.
- Dependencies: `bt2`, `pytest`, and `bt2.native_bt.current_thread_take_error()`.
- Integration role: this file is a cross-layer contract test between Python exceptions and the underlying native error stack/cause model.
- Risks/study notes: cause ordering and exact count are partly asserted, so internal error-stack construction changes can be disruptive; the tests intentionally depend on private cause classes and native error ownership semantics.

## `sources/babeltrace/tests/bindings/python/bt2/test_event.py`
- Purpose: exercises event/message objects, including field access across payload, specific context, common context, packet context, stream linkage, and default clock snapshots.
- Important symbols: `_const_ev_msg()` builder, helper mutators `_ec_payload_fc_cfg`, `_ec_fc_cfg`, `_pkt_fc_cfg`, and expected field-name lists.
- Dependencies: `bt2`, `pytest`, `types`, local `utils`, and internal modules for field/stream/event-class/clock-snapshot types.
- Integration role: constructs miniature source components and real event messages to verify the Python event facade over trace/stream/packet metadata and field lookup rules.
- Risks/study notes: `event.__getitem__`, iteration order, and merged field namespace semantics are central; tests assume a specific field resolution order across payload, specific context, common context, and packet context; absence of a default clock class must raise `ValueError`.

## `sources/babeltrace/tests/bindings/python/bt2/test_event_class.py`
- Purpose: tests creation and const access of event classes from stream classes.
- Important symbols: fixtures `sc` and `const_ec`, plus use of `sc.create_event_class(...)`.
- Coverage: default creation, explicit/invalid IDs, specific context and payload field classes, name, `emf_uri`, `log_level`, user attributes, and back-reference to `stream_class`.
- Dependencies: `bt2`, `pytest`, local `utils`, and internal value/field-class/event-class/stream-class modules.
- Integration role: validates event-class metadata assembly and how a mutable event class becomes a const event class when observed through a generated event message.
- Risks/study notes: several tests assert `len(sc) == 0` after failed creation, so failure atomicity is part of the expected behavior; const-vs-mutable type conversions are a recurring theme.

## `sources/babeltrace/tests/bindings/python/bt2/test_field.py`
- Purpose: large behavioral test suite for field instances across scalar, enum, real, string, array, structure, option, and variant types.
- Important symbols: `_create_stream()`, `_create_field()`, reusable base classes `_TestNumeric`, `_TestInt`, `_TestReal`, `_TestArrayField`, and specialized suites such as `TestBitArray`, `TestBool`, `TestStaticArray`, `TestStruct`, `TestOpt`, `TestVar`.
- Dependencies: `bt2`, `pytest`, local `utils`, and stdlib modules `copy`, `math`, `operator`, `functools`, `itertools`, `collections`.
- Integration role: this is the main operator/assignment semantics suite for binding field objects, checking that mutable fields behave like Python values where intended while preserving identity and const restrictions.
- Risks/study notes: the file is heavy on private concrete field classes and exact behavioral parity with Python builtins; notable study areas are numeric operator forwarding, range enforcement, const hashing semantics, sequence/mapping assignment rules, selector-driven option/variant state, and intentionally unordered string representations for enum labels and structure items.

## `sources/babeltrace/tests/bindings/python/bt2/test_field_class.py`
- Purpose: tests field class construction and metadata APIs across all major field class families.
- Important symbols: reusable bases `_TestBase`, `_TestInt`, `_TestEnum`, `_TestDynArray`, `_TestOpt`, `_TestVar`, plus many fixtures that return field-class factory callables.
- Coverage: user attributes, bit-array length validation, integer ranges/display bases, enum mappings and lookup by value, structure members, static/dynamic array element classes and field paths, option selector/range behavior, and variant option management with and without selectors.
- Dependencies: `bt2`, `pytest`, `functools`, local `utils`, and internal `bt2.value` / `bt2.field_class`.
- Integration role: complements `test_field.py` by validating schema-level objects rather than instantiated field values, especially cross-field references expressed as field paths.
- Risks/study notes: many tests use deprecated option-construction APIs under warning filters, so this file also preserves legacy API behavior; field path assertions are structural and exact, making them sensitive to changes in how paths are represented.

## `sources/babeltrace/tests/bindings/python/bt2/test_graph.py`
- Purpose: validates graph construction, component addition, port connection, interruption, run semantics, listeners, and error propagation.
- Important symbols: base iterator `_MyIter` and many inline source/sink classes specialized per scenario.
- Coverage: graph creation with MIP version checks, default interrupter, `add_component()` argument handling (`params`, `obj`, `logging_level`), `connect_ports()`, explicit interrupters, `run()`/`run_once()` behavior for `Stop`, `TryAgain`, runtime errors, listener callbacks, and failures during component init or listener execution.
- Dependencies: `bt2` and `pytest`; some tests depend on external fixture `dmesg_comp_cls`.
- Integration role: this is the core orchestration test file for the Python graph execution model, covering both control flow and component lifecycle hooks.
- Risks/study notes: run-loop tests encode specific message sequencing and interruption behavior; listener tests assume deterministic callback order for ports created during component init and connection-time hooks; several cases check conversion of Python exceptions into `bt2._Error`, which couples this file to the error machinery tested separately.
