## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

**Purpose:** ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. This chunk records exported C ABI symbols, C++ implementation types, struct layouts, enum values, and source/line metadata for several compilation units: `reclaim.cpp`, `rotate.cpp`, `save.cpp`, `snapshot.cpp`, `tracker.cpp`, and the start of vendored `fmt/format.cc`.

**Important symbols/configuration:**
- Reclaim API: `lttng_reclaim_channel_memory`, handle destroy/wait APIs, and reclaimed/pending subbuffer count getters. Public statuses include `OK`, `ERROR`, `INVALID_PARAMETER`, `RECLAMATION_IN_PROGRESS`, `NOT_SUPPORTED`, `SESSION_NOT_FOUND`, and `CHANNEL_NOT_FOUND`.
- Rotation API: `lttng_rotate_session`, rotation handle state/archive getters, schedule create/get/set/destroy/list/add/remove APIs. `lttng_rotation_schedule_type` exposes `UNKNOWN`, `SIZE_THRESHOLD`, and `PERIODIC`.
- Save API: `lttng_save_session_attr_*` create/destroy/get/set methods and `lttng_save_session`. `lttng_save_session_attr` layout includes fixed buffers for `session_name` and `configuration_url`, plus `overwrite`, `omit_name`, and `omit_output`.
- Snapshot API: output create/destroy/get/set methods, add/delete/list/record APIs. `lttng_snapshot_output` layout includes `id`, `max_size`, `name`, `ctrl_url`, and `data_url`.
- Tracker API: process attribute tracking by PID/VPID/UID/VUID/GID/VGID, tracking policy get/set, inclusion set access, typed value accessors, legacy `lttng_track_pid`, `lttng_untrack_pid`, and `lttng_list_tracker_pids`.
- ABI-relevant struct sizes visible here include `lttng_rotation_handle` at 2176 bits, `lttng_save_session_attr` at 34832 bits, and `lttng_snapshot_output` at 67672 bits.

**Dependencies:**
- Public LTTng headers: `reclaim.h`, `rotation.h`, `rotate-internal.hpp`, `save-internal.hpp`, `snapshot-internal.hpp`, `tracker.h`, and `tracker.hpp`.
- C/C++ runtime and platform ABI: glibc `epoll_event`, `uid_t`, `gid_t`, `intmax_t`, C++ ABI RTTI classes, and libstdc++ containers/function machinery.
- Internal/common C++ helpers: `lttng::poller`, `file_descriptor`, stream descriptor classes.
- Vendored dependencies visible in ABI: `fmt::v11` and `nonstd::optional_lite::optional`.

**Integration role:** This file acts as a binary/API contract snapshot. It ties exported `lttng_*` symbols to exact parameter and return types, enum integer values, handle opacity, and internal struct layouts. ABI comparison tooling can use it to detect incompatible changes in public functions, enum values, struct size/layout, and exported C++ symbols pulled into the library.

**Risks:**
- Public ABI is sensitive to enum value changes, especially negative status codes. One visible oddity is `LTTNG_ROTATION_STATUS_SCHEDULE_ALREADY_SET` and `LTTNG_ROTATION_STATUS_SCHEDULE_NOT_SET` both using `-3`; that may be intentional but is ABI-significant.
- Several APIs expose pointer ownership patterns through create/destroy pairs and out-parameters. Changing pointer constness, handle opacity, or output parameter types would be ABI-breaking.
- Large fixed-size structs such as save/snapshot attributes embed buffer sizing into ABI; changing internal buffer constants would alter layout.
- The ABI XML includes many libstdc++ implementation details from C++ templates. Compiler/libstdc++ upgrades can create noisy ABI diffs even when exported C APIs are unchanged.
- This is a partial chunk: it starts mid-declaration and ends mid-`fmt` declaration, so conclusions are limited to visible declarations.

**Study notes:**
- Treat `function-decl` entries with `elf-symbol-id` as the main exported ABI surface.
- For compatibility review, prioritize public `lttng_*` functions, public enums, and structs under `include/lttng/*`; most `std::*`, `__gnu_cxx::*`, and `fmt::*` entries are implementation spillover.
- Opaque handle types such as `lttng_reclaim_handle`, `lttng_rotation_immediate_descriptor`, and tracker/value handles are represented mostly as declarations plus pointers, which is preferable for ABI stability.
- The XML preserves exact field offsets and sizes; this is useful for detecting silent ABI drift in internal-but-exported structs.
