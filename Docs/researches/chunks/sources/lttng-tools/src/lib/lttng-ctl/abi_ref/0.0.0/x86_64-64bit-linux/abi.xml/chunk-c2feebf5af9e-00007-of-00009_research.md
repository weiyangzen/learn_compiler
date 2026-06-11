## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is a partial ABI reference for `liblttng-ctl` on `x86_64-64bit-linux`. It records exported symbols, C struct/union layouts, enum values, pointer types, and some libstdc++ template instantiations for translation units including `event.cpp`, `load.cpp`, `lttng-ctl-health.cpp`, and part of `lttng-ctl.cpp`.

Important visible ABI surfaces:

- `event.cpp` exports event object helpers:
  - `lttng_event_create`, `lttng_event_destroy`
  - filter/exclusion accessors: `lttng_event_get_filter_expression`, `lttng_event_get_exclusion_name_count`, `lttng_event_get_exclusion_name`
  - userspace probe accessors: `lttng_event_get_userspace_probe_location`, `lttng_event_set_userspace_probe_location`
- Event ABI includes `lttng_event`, `lttng_event_attr_u`, `lttng_event_probe_attr`, `lttng_event_function_attr`, and userspace probe location structs/callback typedefs.
- `load.cpp` exports load-session attribute lifecycle, getters/setters, and `lttng_load_session`.
  - `lttng_load_session_attr` is ABI-visible with fixed-size `session_name`, `input_url`, `overwrite`, raw override URL pointers, and an opaque `config_load_session_override_attr *`.
- `lttng-ctl-health.cpp` exposes opaque health handles:
  - `lttng_health_create_sessiond`, `lttng_health_create_consumerd`, `lttng_health_create_relayd`
  - query/accessor functions for health state, thread count, thread state, and thread name.
- `lttng-ctl.cpp` exposes the main control API surface:
  - handle/session/channel/event lifecycle and control functions
  - listing APIs for sessions, domains, channels, events, tracepoints, fields, syscalls, triggers
  - session creation/destruction/start/stop/data-pending/metadata regeneration
  - channel policy/timer/blocking-timeout accessors
  - trigger registration/unregistration and error query execution
  - data stream info set lookup.

Key ABI-relevant types include `lttng_channel`, `lttng_channel_attr`, `lttng_domain`, `lttng_event_context`, `lttng_event_field`, `lttng_handle`, and `lttng_session`. The XML captures exact sizes and member offsets, so changes to padding, enum values, array lengths, pointer members, or public function signatures would affect ABI compatibility.

Dependencies visible in the chunk include public LTTng headers under `include/lttng/*`, internal headers such as `userspace-probe-internal.hpp`, `load-internal.hpp`, `trigger-internal.hpp`, `stream-info.hpp`, and C++ runtime/vendor types from libstdc++ 15, `fmt`, and `optional_lite`. Many C++ template declarations appear because the ABI dump includes implementation details from C++ translation units, but the exported API symbols shown are mostly C-style `lttng_*` functions.

Risks/study notes:

- This file is reference data, not executable logic; its value is in detecting ABI drift.
- Fixed-size public structs such as `lttng_event`, `lttng_channel`, `lttng_session`, and `lttng_load_session_attr` are high-risk ABI areas.
- Several APIs expose opaque pointers, reducing layout exposure, but the dump still records internal dependencies for compiled objects.
- Enum numeric values are part of the ABI contract; adding values is less risky than changing existing values.
- The chunk is partial, so symbol coverage is incomplete and should not be treated as the full ABI surface of `abi.xml`.
