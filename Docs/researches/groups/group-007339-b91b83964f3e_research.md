## `sources/lttng-tools/src/lib/lttng-ctl/channel.cpp`
- Purpose: client-side notification channel transport for sessiond; opens the Unix socket, performs protocol handshake, sends subscribe/unsubscribe commands, and delivers notifications or “dropped” markers.
- Key symbols: `receive_message()` fills `reception_payload` with header/payload/fds; `create_notification_from_current_message()` deserializes `lttng_notification`; `lttng_notification_channel_get_next_notification()` blocks on poll then returns one notification; `lttng_notification_channel_has_pending_notification()` is a non-blocking prefetch/queueing path; `receive_command_reply()` interleaves command replies with async notifications; `send_condition_command()` serializes conditions and passes attached fds.
- Dependencies/integration: tightly coupled to `lttcomm_*` Unix-socket helpers, `lttng_payload`, notification/condition serializers, `DEFAULT_*` protocol limits, and internal `lttng_notification_channel_message*` wire structs.
- Risks/study notes: comments explicitly note a protocol hazard: once `receive_message()` starts a short/incomplete frame can block indefinitely despite signal handling; queue coalesces dropped notifications by storing `notification == nullptr`; version compatibility is enforced only on major version during handshake.

## `sources/lttng-tools/src/lib/lttng-ctl/clear.cpp`
- Purpose: async handle for “clear session” completion against sessiond.
- Key symbols: `lttng_clear_handle` stores socket, poll set, receive buffer, state machine, and optional result code; `handle_state_transition()` currently accepts only an `lttcomm_lttng_msg` with no command header/data; `lttng_clear_handle_wait_for_completion()` polls until `END`, timeout, or error; `lttng_clear_session()` sends `LTTCOMM_SESSIOND_COMMAND_CLEAR_SESSION` and returns a live handle.
- Dependencies/integration: uses `connect_sessiond()`, `lttcomm_send_creds_unix_sock()`, `lttcomm_recv_unix_sock()`, `lttng_poll_*`, `lttng_dynamic_buffer`, and `lttcomm_session_msg/lttcomm_lttng_msg`.
- Risks/study notes: state enum has unused `COMMUNICATION_STATE_RECEIVE_COMMAND_HEADER`, suggesting shared pattern with richer async handles; success path rejects any nonzero `cmd_header_size`/`data_size`, so protocol expansion would require client changes.

## `sources/lttng-tools/src/lib/lttng-ctl/deprecated-symbols.cpp`
- Purpose: preserves previously exported but removed ABI symbols so old consumers can still link.
- Key symbols: exported size_t globals like `default_channel_subbuf_size`; exported `const char *const` config/MI symbol names initialized to `nullptr`; exported `thread_local struct log_time error_log_time`.
- Dependencies/integration: depends only on `LTTNG_EXPORT`; this is an ABI compatibility shim, not active logic.
- Risks/study notes: values are inert/null, so code that still dereferences them meaningfully is effectively unsupported; the file’s role is symbol preservation, not feature behavior.

## `sources/lttng-tools/src/lib/lttng-ctl/destruction-handle.cpp`
- Purpose: async session-destruction completion handle, including final error code, rotation state, and optional archive location payload.
- Key symbols: `lttng_destruction_handle` keeps optional `destruction_return_code`, `rotation_state`, `location`, and receive-state machinery; `handle_state_transition()` parses `lttcomm_lttng_msg`, then `lttcomm_session_destroy_command_header`, then optional serialized archive location; `lttng_destroy_session_ext()` sends `DESTROY_SESSION` and hands socket ownership to the handle.
- Dependencies/integration: built on the same poll/buffer/socket pattern as `clear.cpp`, plus `lttng_trace_archive_location_create_from_buffer()` and rotation enums.
- Risks/study notes: protocol guards are stronger than `clear.cpp` via `DEFAULT_MAX_TRACE_ARCHIVE_LOCATION_PAYLOAD_SIZE`; only `COMPLETED`, `ERROR`, and `NO_ROTATION` rotation states are accepted, so new wire enum values would break old clients.

## `sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.cpp`
- Purpose: converts legacy `lttng_event` descriptions into newer `lttng_event_rule` objects across kernel, UST, and agent/logging domains.
- Key symbols: `create_log_level_rule_from_lttng_event()` maps legacy loglevel modes; `create_user_or_agent_event_rule_from_lttng_event<...>()` is a template for domains with name/loglevel/filter setters; `create_kernel_event_rule_from_lttng_event()` handles tracepoints, kprobes/function probes, syscalls, and uprobes; public `lttng::ctl::create_event_rule_from_lttng_event()` dispatches by domain and applies UST exclusions.
- Dependencies/integration: uses many event-rule factory/setter APIs, kernel probe location helpers, `lttng_event_get_userspace_probe_location()`, `fmt`, and exception-based error reporting (`LTTNG_THROW_*`).
- Risks/study notes: kernel `LTTNG_EVENT_ALL` is deliberately unsupported here and must be expanded by callers; exclusions are rejected outside UST; kprobe/function conversion changes semantics by setting instrumentation site explicitly.

## `sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.hpp`
- Purpose: declaration surface for legacy-event to event-rule conversion.
- Key symbols: `lttng::ctl::create_event_rule_from_lttng_event(...)`.
- Dependencies/integration: includes internal event-rule smart-pointer type (`event_rule_uptr`), `c_string_view`, `vendor/optional.hpp`, and public `lttng.h`; consumed by `lttng-ctl.cpp`.
- Risks/study notes: header exposes C++-only API in the control library internals; callers must handle exceptions thrown by the implementation.

## `sources/lttng-tools/src/lib/lttng-ctl/event.cpp`
- Purpose: allocation/destruction helpers and accessors for `lttng_event` and its “extended” payload.
- Key symbols: `lttng_event_create()/destroy()` manage `lttng_event_extended`; getters expose filter expression, exclusions, and userspace probe location; setter `lttng_event_set_userspace_probe_location()` transfers ownership after destroying any existing probe location.
- Dependencies/integration: depends on `lttng/event-internal.hpp`, `lttng/userspace-probe-internal.hpp`, and negative `LTTNG_ERR_*` return conventions.
- Risks/study notes: several getters tolerate `extended.ptr == nullptr` because the base struct is reused elsewhere; ownership rules are important because probe locations are destroyed/replaced in-place.

## `sources/lttng-tools/src/lib/lttng-ctl/liblttng-ctl.map`
- Purpose: linker version-script fragment hiding local C++ mangled symbols.
- Key symbols/config: `local: _Z*;`.
- Dependencies/integration: relevant to shared-library symbol export; complements `LTTNG_EXPORT` and deprecated-symbol preservation.
- Risks/study notes: only mangled `_Z*` names are forced local here; C symbols remain governed elsewhere, so ABI review must consider both this map and headers/export macros.

## `sources/lttng-tools/src/lib/lttng-ctl/load.cpp`
- Purpose: public API for configuring and executing “load session” operations from saved configuration.
- Key symbols: `lttng_load_session_attr_*` create/destroy/get/set accessors; `reset_load_session_attr_urls()` centralizes override cleanup; `validate_attr()` rejects ambiguous “override session name while loading multiple sessions”; `lttng_load_session()` delegates to `config_load_session()`.
- Dependencies/integration: uses URI parsing/formatting helpers, `config_load_session_override_attr`, default control/data ports, and session config subsystem rather than raw sessiond RPC.
- Risks/study notes: override URL setters allocate/canonicalize strings in multiple forms (`raw_*` vs parsed values); `set_override_session_name()` leaks prior `session_name` if called repeatedly because it overwrites without freeing existing content.

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-health.cpp`
- Purpose: health-query client for sessiond, consumerd, and relayd health sockets.
- Key symbols: `lttng_health` stores component type, bitmask state, per-thread status array, socket path, and consumerd subtype; `set_health_socket_path()` resolves socket names from defaults and run directory; `lttng_health_query()` sends `HEALTH_CMD_CHECK`, reads bitmask reply, and updates thread states; `lttng_health_thread_name()` maps indexes to human-readable thread labels.
- Dependencies/integration: depends on component-specific health enums from `bin/.../health-*.hpp`, run-directory helpers, defaults, and simple Unix-socket send/recv.
- Risks/study notes: initial state is “all bits in error”; relayd path must be provided externally instead of derived; name mapping uses exhaustive `switch` + `abort()`, so enum drift is fatal in debug/runtime.

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-helper.hpp`
- Purpose: small internal control-library header for sessiond request helpers and shared utility declarations.
- Key symbols: `lttng_ctl_copy_lttng_domain()`, `lttng_ctl_ask_sessiond_fds_varlen()`, `lttng_ctl_ask_sessiond_payload()`, inline convenience wrappers, `lttng_check_in_tracing_group()`, `connect_sessiond()`.
- Dependencies/integration: foundational header for most `lttng-ctl` translation units; couples library code to `sessiond-comm` message/payload types.
- Risks/study notes: helper API exposes two reply styles: raw payload/cmd-header buffers and structured `lttng_payload`; understanding which callers expect fds matters for ABI/protocol work.

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.cpp`
- Purpose: main liblttng-ctl implementation: sessiond connection management, RPC transport, session/channel/event/session/trigger APIs, and many legacy wrappers.
- Key symbols: global connection state (`sessiond_socket`, `sessiond_sock_path`, `connected`, `tracing_group`); transport helpers `send_session_msg/varlen/fds`, `recv_*`, `lttng_ctl_ask_sessiond_*`; session lifecycle (`lttng_create_session*`, `_lttng_stop_tracing`, `lttng_destroy_session*`); event/channel ops (`lttng_enable_event_with_exclusions`, `lttng_disable_event_ext`, `lttng_enable_channel`, list APIs); trigger/error-query APIs; numerous channel-attribute getters/setters.
- Dependencies/integration: central glue to `sessiond-comm`, payload/buffer types, filter parser/bytecode generation, event-rule conversion, session descriptors, trigger serialization, userspace probe fd passing, and default config helpers.
- Risks/study notes: this file mixes legacy `lttng_event` serialization with newer `lttng_event_rule` serialization in one payload; `_lttng_stop_tracing()` busy-waits with `usleep`; global connection state means helper calls are not obviously thread-safe; there is duplicated `LTTNG_EVENT_ALL` handling in enable-event paths, worth tracing carefully during refactors.

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.pc.in`
- Purpose: pkg-config template for consumers of liblttng-ctl.
- Key symbols/config: exports `Libs: -L${libdir} -llttng-ctl` and `Cflags: -I${includedir}`; `Requires` fields are empty.
- Dependencies/integration: build/install metadata, not runtime logic.
- Risks/study notes: empty `Requires.private` means transitive link dependencies must be handled by the library itself or by installed `.la`/linker metadata.

## `sources/lttng-tools/src/lib/lttng-ctl/reclaim.cpp`
- Purpose: client API for channel memory reclamation, including immediate result reporting plus asynchronous completion waiting over a persistent sessiond socket.
- Key symbols: `lttng_reclaim_handle` stores initial `lttng_reclaim_channel_memory_return`, RAII `stream_descriptor`, and optional async status; `lttng_reclaim_channel_memory()` sends `RECLAIM_CHANNEL_MEMORY`, validates returned payload size, and leaves socket open in the handle; `lttng_reclaim_handle_wait_for_completion()` uses `lttng::poller` to wait for `lttng_reclaim_channel_memory_async_completion`.
- Dependencies/integration: uses `connect_sessiond()`, raw `lttcomm_*` I/O, `common/poller.hpp`, `stream_descriptor`, reclaim-specific internal/public headers, and optional status caching.
- Risks/study notes: newer API style than older handle files: C++ RAII, exceptions, no manual state machine; async protocol assumes a fixed completion struct rather than generic `lttcomm_lttng_msg`, so wire compatibility is strict.

## `sources/lttng-tools/src/lib/lttng-ctl/rotate.cpp`
- Purpose: session rotation control/query API, including immediate rotate requests, polling rotation state, archive-location retrieval, and schedule management.
- Key symbols: `ask_rotation_info()` requests `ROTATION_GET_INFO`; `lttng_rotation_handle_get_state()` caches archive location on completed rotations; `lttng_rotate_session()` allocates a handle from returned `rotation_id`; `lttng_rotation_update_schedule()` adds/removes size-threshold or periodic schedules; schedule create/get/set/destroy helpers model two concrete schedule types.
- Dependencies/integration: built on `lttng_ctl_ask_sessiond()`, `lttcomm_session_msg`, `lttng_trace_archive_location_*`, rotation-specific internal structs, and `container_of`.
- Risks/study notes: schedule API pretends to support arbitrary multiple schedules, but implementation comments admit sessiond currently supports one per type; archive location is cached because sessiond may later expire it.

## `sources/lttng-tools/src/lib/lttng-ctl/save.cpp`
- Purpose: public API for “save session configuration” attributes and command submission.
- Key symbols: `lttng_save_session_attr_*` getters/setters and `lttng_save_session()` which copies the full attr struct into `lsm.u.save_session.attr`.
- Dependencies/integration: uses raw `LTTCOMM_SESSIOND_COMMAND_SAVE_SESSION` RPC and `uri_parse_str_urls()` validation for local-path output URLs.
- Risks/study notes: unlike load, save does not normalize to parsed override structs; it copies the struct by value into the command, so ABI/layout changes to `lttng_save_session_attr` are wire-sensitive.

## `sources/lttng-tools/src/lib/lttng-ctl/snapshot.cpp`
- Purpose: snapshot output management and snapshot recording API.
- Key symbols: session commands `lttng_snapshot_add_output/del_output/list_output/record`; iterator-style `lttng_snapshot_output_list_get_next()`; `lttng_snapshot_output_*` allocation/get/set helpers, including URI-validated local/network setters.
- Dependencies/integration: uses `lttng_ctl_ask_sessiond()`, snapshot internal/public structs, and URI parsing to validate destination formats before copying strings into the output object.
- Risks/study notes: `record()` ignores `wait` despite API signature; list iteration returns pointers into internal array owned by the list; network/local URL setters validate shape but mostly store raw strings.

## `sources/lttng-tools/src/lib/lttng-ctl/tracker.cpp`
- Purpose: process-attribute tracker client API for inclusion sets and tracking policies across kernel/UST domains.
- Key symbols: `lttng_process_attr_tracker_handle` caches session/domain/attr and optional inclusion set; `lttng_session_get_tracker_handle()` validates tracker existence via a policy query; macro-generated add/remove functions cover pid/vpid/uid/vuid/gid/vgid and string/integral forms; `lttng_process_attr_tracker_handle_get_inclusion_set()` deserializes returned value sets; compatibility wrappers `lttng_track_pid/untrack_pid/list_tracker_pids` map old PID-tracker API to the generic tracker machinery.
- Dependencies/integration: depends on sessiond tracker commands, `common/tracker.hpp` serialization/deserialization, and `lttng_process_attr_values` helper APIs.
- Risks/study notes: macro expansion hides many protocol variants but all use the same wire command families; old PID wrappers translate domain to process vs virtual-process IDs, so behavior differs between kernel and UST.

## `sources/lttng-tools/src/lib/tpp/Makefile.am`
- Purpose: Automake definitions for installing multiple tracepoint probe-provider shared libraries plus matching pkg-config files.
- Key symbols/config: builds `libtpp-client.la`, `libtpp-common.la`, `libtpp-consumerd.la`, `libtpp-relayd.la`, `libtpp-sessiond.la`; all link with `$(UST_LIBS)`, use `$(UST_CFLAGS)`, and install under `$(lttnglibdir)`.
- Dependencies/integration: ties the TPP subtree to LTTng-UST probe generation and shared-library packaging.
- Risks/study notes: all providers are currently skeletal; build plumbing is present even though headers define no actual tracepoint events yet.

## `sources/lttng-tools/src/lib/tpp/client.cpp`
- Purpose: probe-definition translation unit for the `lttng_client` tracepoint provider.
- Key symbols: defines `LTTNG_UST_TRACEPOINT_CREATE_PROBES` then includes `client.hpp`.
- Dependencies/integration: standard LTTng-UST pattern where one TU emits probe code from the provider header.
- Risks/study notes: with no `LTTNG_UST_TRACEPOINT_EVENT()` declarations in the header, this currently generates only provider scaffolding.

## `sources/lttng-tools/src/lib/tpp/client.hpp`
- Purpose: tracepoint provider header for client-side TPP probes.
- Key symbols/config: sets `LTTNG_UST_TRACEPOINT_PROVIDER lttng_client`; sets self-include path; includes `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>`.
- Dependencies/integration: consumed by `client.cpp`; intended site for future `LTTNG_UST_TRACEPOINT_EVENT*` macros.
- Risks/study notes: file is deliberately empty of events; provider/include macro correctness matters for generated symbol names and multiple-read behavior.

## `sources/lttng-tools/src/lib/tpp/common.cpp`
- Purpose: probe-definition TU for the `lttng_common` tracepoint provider.
- Key symbols: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, include of `common.hpp`.
- Dependencies/integration: same UST codegen pattern as other TPP provider `.cpp` files.
- Risks/study notes: currently only scaffolding.

## `sources/lttng-tools/src/lib/tpp/common.hpp`
- Purpose: shared/common tracepoint provider header.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_common`, self-include macro, tracepoint headers.
- Dependencies/integration: intended reusable provider for tracepoints shared across binaries/libraries.
- Risks/study notes: no event declarations yet, so ABI surface is effectively just the provider namespace.

## `sources/lttng-tools/src/lib/tpp/consumerd.cpp`
- Purpose: probe-definition TU for the `lttng_consumerd` tracepoint provider.
- Key symbols: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, include of `consumerd.hpp`.
- Dependencies/integration: built into `libtpp-consumerd.la`.
- Risks/study notes: no events defined yet.

## `sources/lttng-tools/src/lib/tpp/consumerd.hpp`
- Purpose: tracepoint provider header for consumer daemon probes.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_consumerd`, include-path macro, standard UST tracepoint headers.
- Dependencies/integration: paired with `consumerd.cpp`; intended for consumer daemon instrumentation.
- Risks/study notes: empty event block means no actual probe points are exported yet.

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-client.pc.in`
- Purpose: pkg-config template for the client tracepoint provider library.
- Key symbols/config: `libdir=@lttnglibdir@`; `Libs: -L${libdir} -llttng-ust -llttng-ust-common`; include path only.
- Dependencies/integration: install metadata for downstream code using the client provider.
- Risks/study notes: it advertises UST libraries but not the provider library itself, implying usage may be header/probe oriented rather than normal link-by-name from this file alone.

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-common.pc.in`
- Purpose: pkg-config template for the common tracepoint provider.
- Key symbols/config: same structure as other TPP `.pc` templates with `Name: LTTng Common tracepoints`.
- Dependencies/integration: packaging metadata only.
- Risks/study notes: same caveat as above on whether downstreams must add the actual provider library separately.

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-consumerd.pc.in`
- Purpose: pkg-config template for consumerd tracepoints.
- Key symbols/config: points `libdir` at `@lttnglibdir@`, exports UST link flags.
- Dependencies/integration: install-time consumerd instrumentation metadata.
- Risks/study notes: metadata mirrors other providers; any divergence in real library naming/install location would break downstream discovery.

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-relayd.pc.in`
- Purpose: pkg-config template for relayd tracepoints.
- Key symbols/config: same UST-centric `Libs` and include flags.
- Dependencies/integration: packaging for relayd provider use.
- Risks/study notes: minimal file; correctness is mostly in substituted paths/variables.

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-sessiond.pc.in`
- Purpose: pkg-config template for sessiond tracepoints.
- Key symbols/config: same as sibling `.pc.in` files, with sessiond-specific `Name`/`Description`.
- Dependencies/integration: packaging metadata for sessiond probe consumers.
- Risks/study notes: no versioned requirements; install correctness depends on configure substitutions.

## `sources/lttng-tools/src/lib/tpp/relayd.cpp`
- Purpose: probe-definition TU for the `lttng_relayd` tracepoint provider.
- Key symbols: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, include of `relayd.hpp`.
- Dependencies/integration: built into `libtpp-relayd.la`.
- Risks/study notes: only scaffolding at present.

## `sources/lttng-tools/src/lib/tpp/relayd.hpp`
- Purpose: tracepoint provider header for relay daemon probes.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_relayd`, self-include macro, standard provider guard pattern.
- Dependencies/integration: paired with `relayd.cpp`.
- Risks/study notes: no declared events/loglevels yet.

## `sources/lttng-tools/src/lib/tpp/sessiond.cpp`
- Purpose: probe-definition TU for the `lttng_sessiond` tracepoint provider.
- Key symbols: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, include of `sessiond.hpp`.
- Dependencies/integration: built into `libtpp-sessiond.la`.
- Risks/study notes: currently emits provider scaffolding only.

## `sources/lttng-tools/src/lib/tpp/sessiond.hpp`
- Purpose: tracepoint provider header for session daemon probes.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_sessiond`, include-path macro, UST headers, multi-read guard.
- Dependencies/integration: paired with `sessiond.cpp`; intended as the declaration site for future sessiond tracepoints.
- Risks/study notes: empty event block means there is no current tracepoint ABI here beyond provider identity.

## `sources/lttng-tools/src/vendor/Makefile.am`
- Purpose: vendor subtree build metadata.
- Key symbols/config: `SUBDIRS = msgpack fmt`; ships `mint.hpp`, `nlohmann/json.hpp`, `optional.hpp`, `REUSE.toml`; builds `argpar/libargpar.la` as a noinst convenience library from `argpar.c/.h/.hpp`.
- Dependencies/integration: packages bundled third-party headers/sources and one in-tree static helper library.
- Risks/study notes: only `argpar` is compiled here; other vendor components appear header-only or built in subdirs, so dependency tracing must include those subdirectories separately.

## `sources/lttng-tools/src/vendor/REUSE.toml`
- Purpose: REUSE license metadata for vendored third-party code.
- Key symbols/config: aggregate annotations for `fmt/**`, `msgpack/**`, `optional.hpp` with SPDX copyright/license tags.
- Dependencies/integration: compliance/build-distribution metadata, not runtime logic.
- Risks/study notes: coverage is selective; only listed vendor paths are annotated here, so license audits should verify remaining vendored files separately.
