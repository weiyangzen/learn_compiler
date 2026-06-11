## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is part of a generated ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records exported ELF symbols, C/C++ type layouts, enum values, pointer/reference types, and selected template instantiations as seen by ABI tooling. The visible sections are mostly `<abi-instr>` units for `clear.cpp`, `deprecated-symbols.cpp`, `destruction-handle.cpp`, and the beginning of `event-rule-convert.cpp`.

Important exported API symbols visible:

- `lttng_clear_handle_destroy`
- `lttng_clear_handle_wait_for_completion`
- `lttng_clear_handle_get_result`
- `lttng_clear_session`
- `lttng_destruction_handle_destroy`
- `lttng_destruction_handle_wait_for_completion`
- `lttng_destruction_handle_get_rotation_state`
- `lttng_destruction_handle_get_archive_location`
- `lttng_destruction_handle_get_result`
- `lttng_destroy_session_ext`

Important exported/deprecated data symbols visible:

- `default_channel_subbuf_size`
- `default_kernel_channel_subbuf_size`
- `default_metadata_subbuf_size`
- `default_ust_pid_channel_subbuf_size`
- `default_ust_uid_channel_subbuf_size`
- `error_log_time`
- Multiple config/MI string symbols such as `config_element_perf`, `config_element_pid_tracker`, and `mi_lttng_element_command_calibrate`

Key ABI types/configuration visible:

- `lttng_clear_handle_status` is a 32-bit enum with `OK`, `COMPLETED`, `TIMEOUT`, `INVALID`, and `ERROR`.
- `lttng_destruction_handle_status` mirrors the clear-handle status pattern.
- `lttng_rotation_state` is a 32-bit enum with `NO_ROTATION`, `ONGOING`, `COMPLETED`, `EXPIRED`, and `ERROR`.
- `lttng_trace_archive_location` has a visible 320-bit layout containing a refcount, a location type enum, and a union for local vs relay location data.
- `lttng_trace_archive_location_type` distinguishes `UNKNOWN`, `LOCAL`, and `RELAY`.
- `lttng_trace_archive_location_relay_protocol_type` currently exposes `TCP`.
- `lttng_domain_type`, `lttng_event_rule_type`, `lttng_log_level_rule_type`, and `lttng_event_rule_generate_exclusions_status` appear in the `event-rule-convert.cpp` ABI unit.
- `lttng_event_rule` is visible as an 832-bit struct containing a refcount, event rule type, and many callback function pointers: `validate`, `serialize`, `equal`, `destroy`, filter bytecode accessors/generators, exclusions generation, hashing, LTTng event generation, and MI serialization.

Dependencies and implementation surface visible:

- The ABI captures both public headers under `include/lttng/...` and internal headers such as `location-internal.hpp`, `event-rule-internal.hpp`, `exception.hpp`, `meta-helpers.hpp`, `string-utils/c-string-view.hpp`, and `sessiond-comm.hpp`.
- C++ standard library ABI details are heavily present: `std::basic_string`, `std::vector`, `std::unique_ptr`, `std::tuple`, allocators, iterators, and type traits.
- Vendored dependencies appear in ABI type references, notably `fmt::v11` and `nonstd::optional_lite`.
- The event-rule conversion unit depends on LTTng exception classes, RAII deleter helpers, `lttng::c_string_view`, optional values, bytecode/exclusion structures, and formatter specializations.

Integration role:

This file acts as a baseline for ABI comparison. It ties source-level declarations to exported ELF symbols and concrete binary layouts, allowing tooling to detect incompatible changes in public symbols, enum values, struct sizes/layouts, function signatures, and data symbols. The visible handle APIs are part of asynchronous session clear/destruction workflows; callers receive opaque handle pointers, wait for completion, then retrieve results or archive/rotation state.

Risks and maintenance notes:

- Because this is generated ABI data, changes in compiler version, libstdc++ version, include paths, or template instantiation visibility can create noisy diffs unrelated to intentional library ABI changes.
- Public enum numeric values are ABI-relevant. Reordering or renumbering status, rotation, domain, or event-rule enums would affect consumers.
- `lttng_trace_archive_location` and `lttng_event_rule` expose concrete internal layout in this ABI dump. Any field addition, removal, offset change, or callback signature change may be reported as ABI impact.
- Deprecated exported variables still matter for binary compatibility. Removing or changing their type would break existing consumers even if source code no longer uses them.
- Opaque handle structs are declaration-only here, which is good for ABI encapsulation; the stable contract is mostly the pointer-based function signatures and status enums.
- The chunk ends mid-`event-rule-convert.cpp`, so function exports from that unit are not fully visible and should not be assumed from this excerpt alone.

Study notes:

- Treat `elf-symbol-id` as the practical exported symbol name for ABI compatibility.
- For C APIs implemented in C++, unmangled exported names like `lttng_clear_session` indicate C-compatible ABI entry points.
- The large amount of `std::` and `fmt::` metadata is support noise unless those types appear in exported signatures or public layouts.
- The most important human-reviewed parts in this chunk are exported functions/data symbols, enum values, and explicit struct layouts under LTTng headers.
