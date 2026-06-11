## `sources/babeltrace/tests/bindings/python/bt2/test_integer_range_set.py`
- Purpose and role: parameterized API-contract tests for `bt2.{Signed,Unsigned}IntegerRange` and `{Signed,Unsigned}IntegerRangeSet`, including const wrappers reached indirectly through enumeration field mappings; `_IntRangeInfo`, `_PARAMS`, `_const_sint_range()`, and `_const_uint_range()` factor signed/unsigned coverage through shared cases.
- Risks and study notes: this file pins 64-bit bound checking, strict type validation, `lower <= upper`, single-value range construction, cross-const equality, order-insensitive set equality, and immutable const-set behavior (`add` missing, `discard` explicitly unimplemented), so changes here affect both Python ergonomics and binding-side validation rules.

## `sources/babeltrace/tests/bindings/python/bt2/test_interrupter.py`
- Purpose and role: minimal contract test for `bt2.Interrupter`, covering default unset state, `is_set`, truthiness, `set()`, and `reset()` via a reusable fixture.
- Risks and study notes: the file treats boolean conversion as part of the public API, so any change to `__bool__`/state synchronization would break both direct and indirect interruption flows used elsewhere (`QueryExecutor`, iterators).

## `sources/babeltrace/tests/bindings/python/bt2/test_message.py`
- Purpose and role: broad message-model coverage for stream, packet, event, inactivity, discarded-events, and discarded-packets messages using `_create_all_msgs()` with a custom source iterator; it verifies both no-clock and default-clock-class paths, plus optional stream beginning/end clock snapshots.
- Risks and study notes: this file encodes many configuration invariants from `create_stream_class()` into message behavior: missing clock classes must raise on snapshot access, discarded counts cannot be zero, discarded message snapshots must be present or absent consistently, and begin/end snapshot ordering is validated, so it is a key integration point between stream-class config and const downstream message views.

## `sources/babeltrace/tests/bindings/python/bt2/test_message_iterator.py`
- Purpose and role: lifecycle and capability tests for `_UserMessageIterator`, including initialization context, upstream iterator creation from filters/sinks, config object typing, `can_seek_forward`, iterator finalization, message reuse, Python-error translation into `bt2._Error`, and seeking APIs (`seek_beginning`, `seek_ns_from_origin`).
- Risks and study notes: `_setup_seek_test()` and `_can_seek_ns_from_origin_test()` document pairing requirements for `_user_can_*`/`_user_seek_*` hooks and fallback capability logic; the `TryAgain` and reference-cycle tests are specifically guarding Python/C lifetime and refcount bugs, not just functional correctness.

## `sources/babeltrace/tests/bindings/python/bt2/test_mip.py`
- Purpose and role: tests MIP negotiation helpers, mainly `bt2.get_greatest_operative_mip_version()` across component descriptors and `bt2.get_maximal_mip_version()`.
- Risks and study notes: the supported-version intersection rules are explicit here (`[0,1]` ∩ `[0,2]` => `0`, disjoint => `None`), and the file also fixes argument validation for empty descriptor lists, descriptor typing, and logging-level typing.

## `sources/babeltrace/tests/bindings/python/bt2/test_mip1.py`
- Purpose and role: MIP-1-specific field coverage using the `trace-ir-test` plugin’s `AllFields` source and a sink that captures the first event payload field; tests blob, bit-array, option, and variant field-class metadata and const field wrappers.
- Risks and study notes: this file depends on the external test plugin and on field/message lifetime behavior called out in the fixture comment; it is the visible contract for blob media types, static lengths, length-field locations, active bit-array flags, selector locations, and unnamed variant options.

## `sources/babeltrace/tests/bindings/python/bt2/test_package.py`
- Purpose and role: namespace smoke test asserting a large list of public names exists in `dir(bt2)`, covering value types, fields, message types, component classes, iterators, helpers, and top-level functions.
- Risks and study notes: this is a brittle but intentional API-surface lock; renames, export pruning, or underscored-class reshuffling will fail here even if runtime behavior is unchanged.

## `sources/babeltrace/tests/bindings/python/bt2/test_packet.py`
- Purpose and role: packet-object tests built from `_create_pkt()`, covering `packet.stream`, packet context-field presence/typing, const packet exposure via beginning messages, and the no-packet-context case.
- Risks and study notes: packet behavior is coupled to stream-class configuration (`supports_packets=True`, optional packet context FC), so this file is a compact integration check that packet wrappers and const packet views expose the same structure expected by message tests.

## `sources/babeltrace/tests/bindings/python/bt2/test_plugin.py`
- Purpose and role: plugin discovery and metadata tests for `find_plugins_in_path()` and `find_plugin()`, including plugin-set iteration/indexing, directory vs shared-object scanning, and metadata/component-class properties.
- Risks and study notes: this file is build- and environment-sensitive because it depends on `build_root_dir`, platform-specific library extensions, and bundled plugin metadata (`ctf` version, author, descriptions, component-class counts).

## `sources/babeltrace/tests/bindings/python/bt2/test_port.py`
- Purpose and role: exhaustive port-container tests for user components and generic const components, covering add semantics, duplicate-name errors, dict-like lookup/iteration/length, basic properties (`name`, `connection`, `is_connected`), and `user_data` lifetime.
- Risks and study notes: `TestSelfPortUserData` is especially important because it validates retention and eventual release of arbitrary Python `user_data`; those assertions rely on destructor/refcount timing, making this file sensitive to ownership changes in the bindings.

## `sources/babeltrace/tests/bindings/python/bt2/test_query_executor.py`
- Purpose and role: tests `bt2.QueryExecutor` end to end: default interrupter, query param/value conversion, `method_obj` passing and lifetime, logging level, interruption aggregation, error mapping, and invalidation of the private query executor after callback return.
- Risks and study notes: the file distinguishes wrapped generic errors (`bt2._Error`) from pass-through control exceptions (`UnknownObject`, `TryAgain`), and it explicitly forbids Python `method_obj` for non-Python component classes, so it fixes both interop and lifetime semantics.

## `sources/babeltrace/tests/bindings/python/bt2/test_stream.py`
- Purpose and role: stream creation/property tests using a reusable `stream_env`, covering default name/user-attributes state, Unicode names, user-attribute typing, backrefs to stream class and trace, const stream views, and invalid ID typing.
- Risks and study notes: stream creation semantics here depend on stream-class auto-ID policy, and const-stream expectations are shared with stream-beginning message fixtures from `utils`.

## `sources/babeltrace/tests/bindings/python/bt2/test_stream_class.py`
- Purpose and role: comprehensive stream-class configuration matrix for names, packet/event context field classes, default clock class, user attributes, automatic IDs, packet support, discarded-event/discarded-packet support, and event-class container behavior.
- Risks and study notes: this file encodes a lot of policy coupling, especially around “support X” flags versus “have default clock snapshots for X”; invalid combinations are expected to fail early, so it acts as a core specification for stream-class constructor validation.

## `sources/babeltrace/tests/bindings/python/bt2/test_trace.py`
- Purpose and role: trace-object tests covering name/UUID/environment/user attributes, const trace views, stream container access, and destruction-listener behavior across retained references from streams and stream classes.
- Risks and study notes: the environment mapping is treated as a typed value container, not a plain dict, and the destruction-listener tests are explicitly about object-lifetime ordering; they will be sensitive to changes in reference ownership or delayed finalization.

## `sources/babeltrace/tests/bindings/python/bt2/test_trace_class.py`
- Purpose and role: trace-class creation and container/listener tests using `utils.run_in_component_init()`, covering user attributes, automatic stream-class IDs, explicit-ID mode, mapping/iteration over stream classes, const access, and destruction listeners.
- Risks and study notes: `_assert_raises_in_component_init()` only captures exception types, so the emphasis is “which kind of failure occurs during component init”; listener removal tests also fix handle/object identity rules.

## `sources/babeltrace/tests/bindings/python/bt2/test_trace_collection_message_iterator.py`
- Purpose and role: high-level integration tests for `TraceCollectionMessageIterator`, `ComponentSpec`, and `AutoSourceComponentSpec`, covering named plugin lookup, spec coercions from strings, time-window filtering, stream intersection mode, custom filters, multi-trace inputs, and auto-source grouping/override behavior.
- Risks and study notes: this is one of the most environment-heavy files because it depends on sample trace directories and temporary `BABELTRACE_PLUGIN_PATH` mutation; the exact message counts and stream names are effectively the observable contract for auto-discovery, grouping, and parameter/object/log-level propagation.

## `sources/babeltrace/tests/bindings/python/bt2/test_value.py`
- Purpose and role: exhaustive value-wrapper contract tests for `create_value()`, const-value creation via queries, numeric wrappers (`BoolValue`, signed/unsigned integer, real), and container/string wrappers (`StringValue`, `ArrayValue`, `MapValue`), including operator parity with raw Python values.
- Risks and study notes: `_TestNumeric` defines a large operator matrix that effectively specifies Python-like coercion, comparison, and immutability behavior for const wrappers; copy/deepcopy are intentionally unsupported, and mutation/type-conversion rules here are central to most higher-level tests that pass Python data through `bt2`.

## `sources/babeltrace/tests/bindings/python/bt2/utils.py`
- Purpose and role: shared scaffolding for the suite: `run_in_component_init()`, `def_tc()`, `_get_all_msg_types()`, `TestOutputPortMessageIterator`, `create_const_field()`, `create_const_fc()`, and `run_in_message_iterator_next()` let tests manufacture graphs, messages, const fields/classes, and controlled init/`__next__()` execution contexts.
- Risks and study notes: the comments around `res_bound` are important because these helpers deliberately break lingering closure references to keep destruction tests meaningful; many other files depend on the lifetime and const-conversion behavior encoded here, so helper changes would have wide ripple effects.
