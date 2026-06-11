## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_component_class.i.hpp`
- Purpose: main SWIG/C++ bridge for Python-defined component classes and message iterators. It maps native `bt_component_class *` to Python classes with `bt_cc_ptr_to_py_cls`, creates native source/filter/sink classes, delegates lifecycle/query/port/message-iterator callbacks into Python, and translates Python exceptions back to Babeltrace status codes.
- Important symbols: `register_cc_ptr_to_py_cls()`, `lookup_cc_ptr_to_py_cls()`, `py_exc_to_status_clear()`, `component_class_init()`, `component_class_query()`, `component_class_message_iterator_init()`, `create_message_iterator_class()`, and the three `bt_bt2_component_class_*_create()` factories. The wrappers use SWIG pointer objects and store live Python objects with `bt_self_component_set_data()` / `bt_self_message_iterator_set_data()`.
- Dependencies/integration: depends on GLib `GHashTable`, Python C API, SWIG types, Babeltrace component/message-iterator APIs, and logging/error helpers from `native_bt_log_and_append_error.hpp`. This is the core integration layer that lets Python user components behave like native plugin components.
- Risks/study notes: ownership is delicate: the hash table does not own keys/values, port user data is manually `Py_DECREF`’d on finalize, and many paths assume `PyErr_Occurred()` invariants are cleared before returning. `bt_bt2_is_python_component_class()` calls `g_hash_table_contains()` without a null-table guard, so callers must ensure registration already happened.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_error.i.hpp`
- Purpose: converts native `bt_error` / `bt_error_cause` objects to Python strings using Babeltrace formatting helpers.
- Important symbols/deps: `bt_bt2_format_bt_error_cause()` and `bt_bt2_format_bt_error()` call `format_bt_error_*()` with width `80`, current Python bindings log level, and no color, then wrap the result with `PyString_FromString`.
- Integration/risks: thin presentation layer for Python exceptions or debugging; assumes formatter always returns non-null and frees returned GLib strings with `g_free()`.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_graph.i.hpp`
- Purpose: SWIG bridge for graph listeners and `Graph.add_component()` helpers. It adapts native port-added callbacks into Python callables and normalizes Python `None` to native `NULL` for initialize-method data.
- Important symbols: `port_added_listener()`, the four typed listener adapters, `bt_bt2_graph_add_port_added_listener()`, and the three `bt_bt2_graph_add_*_component()` wrappers.
- Dependencies/integration: depends on SWIG pointer creation, Python C API, and Babeltrace graph listener registration APIs. One Python callback becomes four native listener registrations, returned as a 4-tuple of listener IDs.
- Risks/study notes: partial registration failure leaves cleanup to underlying APIs; on error the function returns `Py_None` rather than raising directly, so higher layers must treat that as failure.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_log_and_append_error.hpp`
- Purpose: central Python-exception to Babeltrace-error-chain conversion layer. It formats current Python exceptions, restores embedded native `bt_error` objects from `bt2._Error`, and appends causes to the current thread error.
- Important symbols: `restore_current_thread_error_and_append_exception_chain_recursive()`, `restore_bt_error_and_append_current_exception_chain()`, `log_exception_and_maybe_append_cause()`, `loge_exception_append_cause_clear()`, `logw_exception_clear()`, plus log-level helpers.
- Dependencies/integration: uses Python traceback/cause APIs, SWIG pointer conversion, GLib `GString`, and Babeltrace thread-error append macros. `native_bt_component_class.i.hpp` relies on this for callback error translation.
- Risks/study notes: exception-chain semantics are subtle; a raised `bt2._Error` is special because it owns a moved native `bt_error`. Any mismatch in `_ptr` or traceback normalization would corrupt native error reporting rather than just Python-side behavior.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_message_iterator.i.hpp`
- Purpose: small safety wrappers around native message-iterator creation/next APIs for Python bindings.
- Important symbols: `bt_bt2_message_iterator_create_from_message_iterator()`, `bt_bt2_message_iterator_create_from_sink_component()`, `bt_bt2_get_user_component_from_user_msg_iter()`, `create_pylist_from_messages()`, `get_msg_range_common()`, and `bt_bt2_self_component_port_input_get_msg_range()`.
- Integration/risks: ensures output pointers are nulled on failure so SWIG OUT typemaps do not wrap garbage. `get_msg_range_common()` returns `(status, list-or-None)` instead of raising; caller logic must inspect status.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_mip.i.hpp`
- Purpose: one-line wrapper to pass optional Python initialize-method data into `bt_component_descriptor_set_add_descriptor_with_initialize_method_data()`.
- Important symbols/deps: `bt_bt2_component_descriptor_set_add_descriptor_with_initialize_method_data()` only converts `Py_None` to `NULL`.
- Integration/risks: pure ABI glue; correctness depends on higher layers keeping any non-`None` Python object alive.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_plugin.i.hpp`
- Purpose: defensive wrappers for plugin discovery/version APIs so SWIG never receives uninitialized output pointers.
- Important symbols: `bt_bt2_plugin_get_version()`, `bt_bt2_plugin_find()`, `bt_bt2_plugin_find_all()`, `bt_bt2_plugin_find_all_from_file()`, `bt_bt2_plugin_find_all_from_dir()`.
- Integration/risks: all wrappers set output pointers to `NULL` on non-success; `bt_bt2_plugin_get_version()` also nulls `extra` when version metadata is unavailable.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_query_exec.i.hpp`
- Purpose: wrapper around query executor creation with optional Python method-data.
- Important symbols/deps: `bt_bt2_query_executor_create()` forwards to `bt_query_executor_create_with_method_data()` after translating `Py_None` to `NULL`.
- Integration/risks: minimal glue; lifetime of non-null `py_obj` is handled in Python `QueryExecutor`, not here.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace.i.hpp`
- Purpose: bridge for trace destruction listeners from native callbacks into Python.
- Important symbols: `trace_destroyed_listener()` and `bt_bt2_trace_add_destruction_listener()`.
- Integration/risks: successful registration `Py_INCREF`s the callable so native callbacks can outlive the caller. Failure inside the listener is logged and cleared; failure to allocate the SWIG pointer aborts the process.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_trace_class.i.hpp`
- Purpose: same pattern as `native_bt_trace.i.hpp`, but for trace-class destruction listeners.
- Important symbols/deps: `trace_class_destroyed_listener()` and `bt_bt2_trace_class_add_destruction_listener()`.
- Integration/risks: listener callables are refcount-retained on successful registration; callback exceptions are downgraded to logged warnings.

## `sources/babeltrace/src/bindings/python/bt2/bt2/native_bt_value.i.hpp`
- Purpose: native helper to enumerate map keys into a Babeltrace array value for Python-side map iteration.
- Important symbols: `bt_value_map_get_keys_data`, `bt_value_map_get_keys_cb()`, and `bt_value_map_get_keys()`.
- Integration/risks: `value.py` uses this to build a stable key list iterator. On iteration failure it drops the partially built array with `BT_VALUE_PUT_REF_AND_RESET`.

## `sources/babeltrace/src/bindings/python/bt2/bt2/object.py`
- Purpose: foundational Python ownership model for wrapped native objects.
- Important symbols: `_BaseObject` stores `_ptr_internal`; `_SharedObject` owns a native ref and releases it in `__del__`; `_UniqueObject` does not own the native object directly but holds a ref on its owner instead.
- Dependencies/integration: nearly every Python wrapper subclasses one of these. `_create_from_ptr()` steals an existing reference, while `_create_from_ptr_and_get_ref()` acquires a new one.
- Risks/study notes: `__del__`-based lifetime control makes cycles important; the code assumes `_ptr_internal` is always initialized, hence the defensive `__new__()` path.

## `sources/babeltrace/src/bindings/python/bt2/bt2/packet.py`
- Purpose: Python wrappers for packet objects, exposing owning stream and optional packet context field.
- Important symbols: `_PacketConst` and mutable `_Packet`; they bind `packet_get_ref/put_ref`, `packet_borrow_stream[_const]`, and `packet_borrow_context_field[_const]`.
- Integration/risks: context fields are created as unique objects tied to packet lifetime via owner refs. `context_field` can be absent and returns `None`.

## `sources/babeltrace/src/bindings/python/bt2/bt2/plugin.py`
- Purpose: high-level Python API for plugins and their component-class collections, plus discovery helpers.
- Important symbols: `_PluginVersion`, `_PluginComponentClasses` mapping/iterator hierarchy, `_Plugin`, `_PluginSet`, and top-level `find_plugins_in_path()`, `find_plugins()`, `find_plugin()`.
- Dependencies/integration: wraps native plugin discovery wrappers from `native_bt_plugin.i.hpp`; component class lookups create generic component-class wrappers through `bt2_component`.
- Risks/study notes: collections are lazy and name-based; `version` returns `None` when metadata is unavailable. Discovery treats native `NOT_FOUND` as `None`, while other failures go through `_handle_func_status()`.

## `sources/babeltrace/src/bindings/python/bt2/bt2/port.py`
- Purpose: Python wrappers for const ports and self-component ports, including connection lookup and user data access.
- Important symbols: `_PortConst`, `_InputPortConst`, `_OutputPortConst`, `_UserComponentPort`, `_UserComponentInputPort`, `_UserComponentOutputPort`, plus `_PORT_TYPE_TO_PYCLS` mappings.
- Dependencies/integration: uses native cast helpers like `port_input_as_port_const` and `self_component_port_*_as_self_component_port`; `user_data` exposes the Python object stored by native component code.
- Risks/study notes: port type dispatch is runtime-based and raises `TypeError` on unknown enum values; user data lifetime depends on the manual decref paths in native component finalizers.

## `sources/babeltrace/src/bindings/python/bt2/bt2/py_plugin.py`
- Purpose: Python plugin authoring support. It marks user component classes for export, records plugin metadata, and loads plugin modules by path for the native plugin system.
- Important symbols: `plugin_component_class()`, `register_plugin()`, `_PluginInfo`, `_try_load_plugin_module()`, and `_plugin_infos` cache.
- Dependencies/integration: uses `inspect` to find classes with `_bt_plugin_component_class`, hashes the plugin file path into a unique module name, and stores component class native addresses in `plugin_info.comp_class_addrs`.
- Risks/study notes: module loading mutates `sys.modules` directly; duplicate loads are cached by path. `addr` collection assumes component classes already expose a native class object.

## `sources/babeltrace/src/bindings/python/bt2/bt2/query_executor.py`
- Purpose: public Python query executor wrapper plus an internal private-query-executor proxy.
- Important symbols: `_QueryExecutorCommon`, `QueryExecutor`, `_PrivateQueryExecutor`. `QueryExecutor.__init__()` accepts either a component-class object or user component class type, converts params to a `bt2` value, validates Python method-data against `bt2_is_python_component_class()`, and keeps `_method_obj` alive.
- Dependencies/integration: wraps `bt_bt2_query_executor_create()` from the SWIG helper and native query APIs; `TraceCollectionMessageIterator` uses this for stream-intersection discovery.
- Risks/study notes: a Python `method_obj` is only valid for Python component classes. `_PrivateQueryExecutor` can be invalidated and then raises on use.

## `sources/babeltrace/src/bindings/python/bt2/bt2/stream.py`
- Purpose: Python wrappers for streams, including mutable creation of packets and user attributes.
- Important symbols: `_StreamConst` exposes `cls`, `name`, `id`, `trace`; `_Stream` adds `create_packet()`, `_set_name()`, and user-attribute mutation.
- Dependencies/integration: depends on `stream_class`, `trace`, `packet`, and `user_attributes` mixins; packet creation uses `native_bt.packet_create()`.
- Risks/study notes: `create_packet()` explicitly checks `self.cls.supports_packets` before calling native code, keeping policy on the Python side as well as native side.

## `sources/babeltrace/src/bindings/python/bt2/bt2/stream_class.py`
- Purpose: Python wrappers for stream classes and their event-class collections, plus mutable stream-class configuration and event-class creation.
- Important symbols: `_StreamClassConst` is a mapping from event-class ID to event class and exposes MIP-gated metadata (`namespace`, `uid`, default clock, packet/event context FCs). `_StreamClass` adds `create_event_class()` and many `_set_*` mutators plus `_validate_create_params()`.
- Dependencies/integration: relies on `bt2_utils` MIP checks, `event_class`, `field_class`, `clock_class`, and `user_attributes`; `trace_class.py` uses this to build stream classes.
- Risks/study notes: many consistency rules are enforced in Python before native creation, especially around packet support, discarded events/packets, and clock snapshots. MIP version materially changes which properties are legal.

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace.py`
- Purpose: Python wrappers for traces and mutable trace environments, plus destruction listener support and stream creation.
- Important symbols: `_TraceEnvironmentConst` / `_TraceEnvironment`, `_TraceConst`, `_Trace`, and `_trace_destruction_listener_from_native()`.
- Dependencies/integration: uses `stream`, `trace_class`, `user_attributes`, native destruction-listener bridge, and MIP checks for `namespace`/`uid` versus MIP-0 `uuid`.
- Risks/study notes: `environment` is mapping-like but deletion is unsupported; stream creation enforces automatic/manual stream ID policy before calling native constructors.

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace_class.py`
- Purpose: large mutable API for creating traces, stream classes, field locations, and many field-class variants from a trace class.
- Important symbols: `_TraceClassConst` exposes mapping semantics over stream classes, graph MIP version, automatic stream-class ID mode, and destruction listeners. `_TraceClass` adds `__call__()` to instantiate traces, `create_stream_class()`, `create_field_location()`, `_check_and_wrap_field_class()`, and a long family of `create_*_field_class()` methods.
- Dependencies/integration: central constructor layer for `field_class`, `stream_class`, `clock_class`, `field_location`, and integer range sets; the exposed API is heavily MIP-sensitive and often routes to different native constructors for MIP 0 vs MIP >= 1.
- Risks/study notes: this file contains substantial compatibility logic and deprecation shims. The main study axis is how MIP changes representation rules for dynamic arrays, options, variants, blobs, UUID/UID-like metadata, and selector/length references.

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace_collection_message_iterator.py`
- Purpose: orchestrates a whole graph for multi-source trace collection, optional auto-discovery, optional stream-intersection trimming, optional user filter chain, and a proxy sink that feeds a Python iterator.
- Important symbols: `ComponentSpec`, `AutoSourceComponentSpec`, `source_component_specs_from_auto_source_component_specs()`, `_TraceCollectionMessageIteratorProxySink`, and `TraceCollectionMessageIterator`.
- Dependencies/integration: uses plugins, graphs, query executors, component descriptors, message iterators, and MIP negotiation. `_build_graph()` computes the greatest operative MIP, creates a muxer/trimmer chain from the `"utils"` plugin, instantiates source/filter components, auto-connects source output ports, and ends with a sink component that stores one consumed message in a shared list.
- Risks/study notes: stream intersection depends on a query object named `"babeltrace.trace-infos"` and on specific `"utils"` plugin classes (`muxer`, `trimmer`). Port auto-connection uses weakrefs to avoid GC cycles. This file is the best place to study high-level composition of the lower-level graph/component APIs.

## `sources/babeltrace/src/bindings/python/bt2/bt2/user_attributes.py`
- Purpose: mixins for objects that expose Babeltrace user attributes as map values.
- Important symbols: `_WithUserAttrsBase`, `_WithUserAttrsConst`, `_WithUserAttrs`, and `_set_user_attributes()`.
- Dependencies/integration: wraps borrowed user-attribute pointers as `bt2_value` map objects; many wrappers such as traces, streams, stream classes, and trace classes inherit from these mixins.
- Risks/study notes: mutable setter converts arbitrary Python values through `bt2_value.create_value()` and then insists on a map type, so non-map user attributes fail early in Python.

## `sources/babeltrace/src/bindings/python/bt2/bt2/utils.py`
- Purpose: shared validation/error utility layer for the Python bindings.
- Important symbols: exception classes `UnknownObject`, `TryAgain`, `Stop`, `_OverflowError`; validators like `_check_bool/_check_str/_check_uint64`; MIP guards `_check_mip_ge/_check_mip_eq`; `_handle_func_status()`; `_ListenerHandle`.
- Dependencies/integration: maps native function status enums from `native_bt` to Python exceptions and is used throughout the Python layer.
- Risks/study notes: `_handle_func_status()` is a central semantic translation point; if native status values change, many APIs change behavior at once.

## `sources/babeltrace/src/bindings/python/bt2/bt2/value.py`
- Purpose: full Python object model for Babeltrace values, covering scalar, array, and map types with Pythonic behavior and native refcount ownership.
- Important symbols: creation helpers (`create_value()`, `_create_from_ptr*()`), base classes (`_ValueConst`, `_Value`), numeric/integral/string/container subclasses, `ArrayValue`, `MapValue`, and type maps `_TYPE_TO_OBJ` / `_TYPE_TO_CONST_OBJ`.
- Dependencies/integration: wraps native `bt_value_*` APIs, uses `native_bt.value_map_get_keys()` from `native_bt_value.i.hpp`, and is widely reused for params, user attributes, query results, environments, and field metadata.
- Risks/study notes: `None` is mapped to native `bt_value_null`, but null const values are exposed to Python as `None`, not as a wrapper object. Many operators delegate directly to stored native values, making these wrappers feel like built-in Python numbers/strings/containers.

## `sources/babeltrace/src/bindings/python/bt2/bt2/version.py.in`
- Purpose: packaging template that injects `@PACKAGE_VERSION@` into `bt2.__version__`.
- Integration/risks: generated at build/configure time; no logic beyond build-time substitution.

## `sources/babeltrace/src/bindings/python/bt2/setup.py.in`
- Purpose: build/install script template for the `bt2` Python extension module.
- Important symbols/configuration: switches to `setuptools` for Python >= 3.12, monkeypatches install schemes on Python >= 3.10, overrides `sysconfig.get_config_vars()` for custom `LDSHARED`, handles MinGW path conversion, and defines `custom_build_ext` to force the C++ compiler/flags for shared-object builds.
- Dependencies/integration: builds `bt2._native_bt` from `bt2/native_bt.cpp` plus `logging.cpp`, links against `babeltrace2`, `glib-2.0`, and several in-tree static libraries. It also warns when the final install path is missing from `sys.path`.
- Risks/study notes: environment variables `CC`, `CXX`, `CPPFLAGS`, `CXXFLAGS`, and `LDFLAGS` are assumed present in key paths. The build behavior is intentionally distro/toolchain-specific, especially for Debian Python schemes and MinGW.

## `sources/babeltrace/src/cli/Makefile.am`
- Purpose: Automake definition for building the `babeltrace2` CLI and optionally embedding builtin plugins.
- Important symbols/configuration: `plugin_archive_builtin` macro uses `$(LD_WHOLE_ARCHIVE)` / `$(LD_NO_WHOLE_ARCHIVE)` so linker-retained plugin descriptor sections are not discarded. `ENABLE_BUILT_IN_PLUGINS`, `ENABLE_VENDOR_FMT`, `ENABLE_DEBUG_INFO`, and `BABELTRACE_BUILD_WITH_MINGW` control major link behavior.
- Dependencies/integration: CLI links core libs (`argpar`, `autodisc`, `param-parse`, `string-format`, `common`, `logging`) and either `libbabeltrace2.la` or `libbabeltrace2-builtin.la`. When builtin plugins are enabled, it also links plugin convenience archives and shared convenience libraries needed by those plugins.
- Risks/study notes: static embedding relies on linker semantics, especially `--whole-archive` and `--no-as-needed`; if those settings are wrong, the CLI may build but report no embedded plugins at runtime.
