## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is a partial ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records ABI-visible declarations by compilation unit using `<abi-instr>` entries, including exported C API symbols, public data symbols, enum values, struct layouts, typedefs, pointer/reference types, and C++ library implementation details.

Purpose: preserve a baseline ABI for compatibility checks. The visible entries cover parts of session rotation conditions, session configuration XML names, endpoints, error queries, event expressions, event field values, event rules, evaluation, dynamic arrays, and eventfd/file descriptor types.

Important visible ABI symbols include:

- Session rotation condition/evaluation APIs:
  - `lttng_condition_session_rotation_ongoing_create`
  - `lttng_condition_session_rotation_completed_create`
  - `lttng_condition_session_rotation_get_session_name`
  - `lttng_condition_session_rotation_set_session_name`
  - `lttng_evaluation_session_rotation_get_id`
  - `lttng_evaluation_session_rotation_completed_get_location`
- Session config constants from `config/session-config.cpp` and `config-session-abi.hpp`, such as `config_element_session`, `config_element_channels`, `config_event_type_syscall`, `config_event_context_cpu_id`, `config_xml_encoding`, `config_xml_true`, and many XML element/value name globals.
- Endpoint ABI:
  - `enum lttng_endpoint_type`
  - `struct lttng_endpoint { type }`
  - exported endpoint objects `lttng_session_daemon_notification_endpoint` and `lttng_session_daemon_command_endpoint`
- Error query APIs:
  - `lttng_error_query_trigger_create`
  - `lttng_error_query_condition_create`
  - `lttng_error_query_action_create`
  - `lttng_error_query_destroy`
  - result accessors for count, indexed result, type, name, description, and counter value
- Event expression APIs:
  - constructors for payload field, channel context field, app-specific context field, and array element expressions
  - getters for expression type, field names, provider/type names, array parent/index
  - `lttng_event_expr_is_equal`
  - `lttng_event_expr_destroy`
- Event field value APIs:
  - type getter
  - unsigned/signed integer, real, string, array length, and array element accessors
- Event rule APIs:
  - generic `lttng_event_rule_get_type` and `lttng_event_rule_destroy`
  - JUL, log4j, log4j2, Python logging rule constructors and setters/getters for name pattern, filter, and log-level rule
  - kernel kprobe/uprobe constructors and location/event-name accessors
  - kernel syscall constructor, name/filter accessors, and emission-site getter
  - kernel tracepoint constructor and name/filter accessors
  - user tracepoint constructor, name/filter/log-level accessors, and name-pattern exclusion APIs

Important ABI data and layouts visible:

- `enum lttng_error_query_result_status`, `lttng_error_query_result_type`, and `lttng_error_query_results_status` expose fixed integer status values.
- `enum lttng_event_expr_status`, `lttng_event_field_value_status`, and `lttng_event_rule_status` define public return/status contracts.
- `enum lttng_event_rule_kernel_syscall_emission_site` defines public syscall event-site values.
- `enum lttng_kernel_probe_location_type` and `struct lttng_kernel_probe_location` are ABI-relevant. The struct layout includes function-pointer callbacks `equal`, `serialize`, `hash`, and `mi_serialize`.
- `struct lttng_log_level_rule` is visible with fields `type` and `level`, total size 64 bits.
- `struct _xmlBuffer` from libxml2 appears because `config/session-config.cpp` uses libxml2 buffer ownership through `std::unique_ptr` and `lttng::memory::create_deleter_class`.

Dependencies visible in the ABI:

- System C++ ABI and standard library implementation details from GCC 15 headers, including `std::runtime_error`, `std::unique_ptr`, `std::tuple`, iterators, iostream types, and `__cxxabiv1` RTTI classes.
- libxml2 types and globals, including `_xmlBuffer`, `xmlBufferAllocationScheme`, `xmlChar`, `xmlFree`, and `xmlFreeFunc`.
- Vendored `fmt::v11` template types appear in config and kernel probe/uprobe formatting paths.
- Internal LTTng headers are ABI-relevant here: `mi-lttng.hpp`, `config-session-abi.hpp`, `endpoint-internal.hpp`, `kernel-probe-internal.hpp`, `log-level-rule-internal.hpp`, and `event-rule/*.h`.

Integration role: this file is not runtime code; it is a binary-interface contract used by ABI comparison tooling. Changes to exported function signatures, enum values, struct sizes/layouts, callback typedefs, or exported global variables in the implementation headers/source will surface as diffs against this XML.

Risks and review notes:

- This artifact embeds absolute build paths such as `/home/kstewart/src/efficios/...` and compiler/system header paths. That can make ABI baselines sensitive to build environment changes.
- C++ standard library and `fmt` template internals add noise; reviewers should distinguish public LTTng ABI changes from incidental compiler/library representation changes.
- Public global string symbols from `mi-lttng.hpp` and `config-session-abi.hpp` are ABI-visible. Renaming/removing them is not just an internal cleanup.
- Enum integer values are part of the ABI/API contract; adding values is usually less risky than renumbering existing ones.
- Struct layout entries such as `lttng_endpoint`, `lttng_kernel_probe_location`, and `lttng_log_level_rule` are ABI-sensitive to field order, size, and alignment.
- The chunk begins and ends mid-file, so notes are limited to the visible ABI declarations only.
