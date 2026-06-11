## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

**Purpose:** Generated ABI reference XML for `lib/lttng-ctl` on 64-bit Linux. This chunk records type layouts, enum values, exported function signatures, symbol names, source paths, and hashes for several `lttng-tools` translation units.

**Important symbols/configuration:** The visible ABI instructions are `address-size='64'` and `language='LANG_C_plus_plus_11'`. Covered units include `tracker.cpp`, `trigger.cpp`, `unix.cpp`, `uri.cpp`, `userspace-probe.cpp`, `utils.cpp`, and the start of `src/lib/lttng-ctl/channel.cpp`.

Visible exported LTTng C API includes:
- Trigger API: `lttng_trigger_create`, getters for condition/action/name/owner UID, `lttng_trigger_destroy`, `lttng_triggers_get_at_index`, `lttng_triggers_get_count`, `lttng_triggers_destroy`.
- Userspace probe API: lookup method create/destroy/type functions, location create/destroy/getters, binary FD accessors, instrumentation type get/set.
- Notification channel API: `lttng_notification_channel_create`, `get_next_notification`, `has_pending_notification`, `subscribe`, `unsubscribe`, `destroy`.

Visible ABI enums include:
- `lttng_trigger_status`
- `lttng_userspace_probe_location_status`
- `lttng_userspace_probe_location_function_instrumentation_type`
- `lttng_notification_channel_status`
- large `lttng_error_code`
- `lttng_condition_type`

**Dependencies:** The ABI captures dependencies on GCC/libstdc++ 15 (`std::vector`, `std::array`, `std::unique_ptr`, `std::chrono`, `std::runtime_error`), glibc/POSIX structs (`FILE`, `pthread_mutex_t`, `addrinfo`, `sockaddr`, `__dirstream`), C++ ABI RTTI classes under `__cxxabiv1`, Userspace RCU (`urcu_ref`, `cds_list_head`), vendored `fmt::v11`, and LTTng internal headers such as condition, trigger, notification, payload, credentials, and meta-helper headers.

**Integration role:** This file likely serves as the canonical ABI snapshot used by ABI comparison tooling. It binds public symbol names and internal/public struct layout details to a specific platform/compiler environment, allowing later builds to detect ABI drift in `liblttng-ctl`.

**Risks:** The XML includes many absolute build paths and system-header-derived layouts, so ABI diffs may be noisy across build hosts, compiler versions, glibc versions, or include path changes. Publicly exported C functions are especially sensitive: parameter type changes, enum value changes, return type changes, or symbol removals would be ABI breaks. Internal struct layouts visible here, such as `lttng_notification_channel`, `lttng_trigger`, and callback tables in `lttng_condition`, may also create compatibility pressure if consumers depend on them indirectly.

**Study notes:** Treat type IDs as local XML references, not stable semantic names. Focus ABI review on exported `function-decl` entries with `elf-symbol-id`, enum numeric values, struct sizes/layout offsets, and typedef chains that cross public headers. Large STL and system-library sections are mostly dependency surface, but they can still affect ABI noise and reproducibility.
