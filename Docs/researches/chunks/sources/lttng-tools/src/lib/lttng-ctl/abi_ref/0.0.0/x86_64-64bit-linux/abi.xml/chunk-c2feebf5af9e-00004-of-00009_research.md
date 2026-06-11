## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is an ABI snapshot, not hand-written logic. It records exported symbols, type layouts, mangled names, source locations, and compilation-unit boundaries for the `lttng-tools/src/common` area on `x86_64-64bit-linux`. The dominant role is regression detection: tooling can diff this XML to catch ABI changes in `lttng-ctl` and related common code.

Visible high-value exported surface:
- MI/XML string globals from `mi-lttng.hpp`, especially rotation, trigger, userspace probe, stream-info, UID/PID/CPU, and memory-usage element names (`mi_lttng_element_*`, `mi_lttng_rotation_*`).
- Notification API from `notification.cpp`: `lttng_notification_destroy`, `lttng_notification_get_condition`, `lttng_notification_get_evaluation`, `lttng_notification_get_trigger`.
- Session descriptor API from `session-descriptor.cpp`: create/destroy plus local/network/snapshot/live variants, `lttng_session_descriptor_get_session_name`, `lttng_session_descriptor_set_trace_format`.
- Stream info API from `stream-info.cpp`: getters for CPU ID, memory usage, max memory usage, set counts/indexing, UID, app bitness, PID, and destroy.
- Other exported entry points/vars: `spawn_viewer`, `lttcomm_inet_tcp_timeout`.

Important dependencies visible in the ABI:
- Strong C++ ABI exposure: `std::*`, `__gnu_cxx::*`, `__cxxabiv1::*`, `fmt::v11::*`, and project C++ types like `lttng::file_descriptor`, `lttng::timerfd`, `lttng::binary_view<>`, `mint::*`.
- The snapshot is compiler/stdlib-specific: it embeds `/usr/include/c++/15` types and layouts, plus vendor `fmt` template instantiations.
- Multiple `abi-instr` blocks map symbols back to compilation units such as `mint.cpp`, `poller.cpp`, `random.cpp`, `runas.cpp`, `sessiond-comm/*.cpp`, `stream-info.cpp`, `time.cpp`, and `timerfd.cpp`.

Integration role:
- Serves as a frozen ABI reference for this architecture/configuration.
- Connects public C APIs to underlying C++ implementation types and template instantiations.
- Captures which “common” utilities leak into the library ABI versus remaining internal.

Risks:
- Any signature, enum, struct layout, symbol visibility, or exported global-name change will alter this file and may indicate ABI breakage.
- C++ template and standard-library types in the snapshot make ABI sensitive to compiler/libstdc++ upgrades, not just project code changes.
- Absolute source paths and header versions are build-environment specific; useful for provenance, noisy for cross-environment diffs.
- `fmt::v11` and other C++ implementation details appearing here suggest some public/visible symbols are not purely C-stable.

Study notes:
- Treat this as generated evidence of ABI, not source-of-truth behavior.
- For review, focus on exported `function-decl`, `var-decl`, public enums, and project-owned classes; most `std`/`__gnu_cxx` material is dependency fallout.
- The chunk shows a mixed API style: C-facing exported functions layered over C++ internals, which is a common ABI-hardening pattern but still vulnerable if C++ types leak through visibility.
