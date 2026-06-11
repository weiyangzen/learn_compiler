## `sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.cpp`
- Purpose: manages `relay_viewer_stream` lifetime, publication, file/index attachment, and tracefile rotation for relayd live viewers.
- Important symbols: `viewer_stream_create()` initializes seek position, duplicates path/channel names, opens index/data files from a `lttng_trace_chunk`, publishes into `viewer_streams_ht`, and special-cases metadata streams via `trace->viewer_metadata_stream`; `viewer_stream_rotate()` advances or resynchronizes `current_tracefile_id`/`index_sent_seqcount`; `viewer_stream_get_by_id()` and `viewer_stream_put()` implement RCU/refcount lookup.
- Dependencies: relay stream locking (`ASSERT_LOCKED(stream->lock)`), URCU (`urcu_ref`, `call_rcu`, read lock guard), relay hash table helpers, trace chunk/index/file helpers, and tracefile array sequencing APIs.
- Integration role: this is the relayd-side state bridge between a producer-side `relay_stream` and a viewer connection’s read cursor over index/data files, including rotation and overwrite catch-up behavior.
- Risks and study notes: publication/teardown is subtle because metadata streams are globally reachable through both the hash table and `viewer_metadata_stream`; error paths deliberately avoid `put` because the object is assumed unpublished. Rotation logic assumes overwrite semantics can force cursor resync to tail, so sequence counters are the key state to trace when debugging missing packets.

## `sources/lttng-tools/src/bin/lttng-relayd/viewer-stream.hpp`
- Purpose: declares the viewer-side stream state object and its management API.
- Important symbols: `relay_viewer_stream` stores back-reference `stream`, open data/index handles, trace chunk ref, rotation tracking (`last_seen_rotation_count`), cursor state (`current_tracefile_id`, `index_sent_seqcount`), metadata bookkeeping, and hash/RCU nodes.
- Dependencies: `ctf-trace.hpp`, `lttng-viewer-abi.hpp`, `stream.hpp`, URCU/refcount fields, and LTTng hash table node types.
- Integration role: documents the concurrency model: updates are protected by the associated relay stream lock, while teardown/publication can come from either viewer or producer side.
- Risks and study notes: the header comment is the key lifetime contract. Note the API exposes rotation and tail-sync helpers but not file opening directly, which keeps cursor management centralized in the `.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/Makefile.am`
- Purpose: defines how `lttng-sessiond` and its internal common library are built under Automake.
- Important configuration: `liblttng-sessiond-common.la` aggregates most sessiond implementation units; `HAVE_LIBLTTNG_UST_CTL` gates UST-specific sources and libs; `EMBED_HELP` adds generated manpage includes; `INSTRUMENT_LTTNG_SESSIOND` adjusts link/CXX flags for UST instrumentation.
- Dependencies: extensive linkage against internal common libraries (`libcommon-gpl`, `librelayd`, `libhealth`, etc.), `URCU_LIBS`, `KMOD_LIBS`, and optionally `UST_CTL_LIBS`.
- Integration role: this file is the authoritative build manifest for the session daemon binary and shows which source sets are optional vs always compiled.
- Risks and study notes: build behavior changes materially with `HAVE_LIBLTTNG_UST_CTL`; when tracing a symbol’s availability, check whether its translation unit is in the unconditional or conditional source list.

## `sources/lttng-tools/src/bin/lttng-sessiond/action-executor.cpp`
- Purpose: implements the asynchronous trigger action executor thread used by sessiond notifications/triggers.
- Important symbols: `action_executor` owns a bounded work queue (`MAX_QUEUED_WORK_COUNT`), thread handle, and notification thread handle; `action_work_item` snapshots trigger execution context plus flattened `subitems`; per-action handlers implement `notify`, `start-session`, `stop-session`, `rotate-session`, `snapshot-session`; `add_action_to_subitem_array()` recursively flattens list actions and samples session ids at enqueue time.
- Dependencies: command layer (`cmd_*`), session lookup/locking, notification thread/client list APIs, URCU, LTTng trigger/action/evaluation internals, and `lttng_thread`.
- Integration role: decouples event notification arrival from side-effecting action execution, while preserving enqueue-time context so later session renames/replacements do not redirect actions to the wrong object.
- Risks: queue overflow drops work with `ACTION_EXECUTOR_STATUS_OVERFLOW`; actions are skipped if the trigger is unregistered or the sampled session no longer exists; there is a deliberate race-tolerant design around sampled session ids and later validation. The executor can discard queued work on destroy.
- Study notes: the core design point is “flatten + snapshot context at enqueue, validate again at execution”. The ordering comments around session list lock vs session references are important for avoiding teardown/unpublish races.

## `sources/lttng-tools/src/bin/lttng-sessiond/action-executor.hpp`
- Purpose: exposes the opaque action executor type and the enqueue/create/destroy API.
- Important symbols: `action_executor_status` distinguishes success, overflow, generic error, and invalid input; `action_executor_enqueue_trigger()` explicitly transfers ownership of `evaluation` and acquires refs on `trigger` and client list.
- Dependencies: forward declarations only, keeping the implementation private.
- Integration role: narrow API surface for the notification subsystem to schedule trigger execution without depending on queue internals.
- Risks and study notes: ownership transfer of `evaluation` on both success and failure is easy to misuse; callers must not access it after enqueue returns.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.cpp`
- Purpose: provides minimal lookup helpers for `config::agent_domain`.
- Important symbols: `get_event_rule_configuration()` throws if a referenced `lttng_event_rule` is not present; `has_event_rule_configuration()` is a non-throwing existence check.
- Dependencies: `agent-domain.hpp` and `recording-channel-configuration.hpp` include chain.
- Integration role: this is the small implementation layer behind the in-header agent-domain container abstraction.
- Risks and study notes: lookup is by `std::reference_wrapper<const lttng_event_rule>`, so correctness depends on referenced event-rule object identity/lifetime, not structural copies.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.hpp`
- Purpose: models session configuration for agent-style domains (JUL, Log4j, Log4j2, Python), which store event-rule configs directly rather than through channels.
- Important symbols: `agent_domain` holds immutable `domain_class_`, `_event_rules` map keyed by referenced `lttng_event_rule`, templated `add_event_rule_configuration()`, throwing/non-throwing lookup helpers, and iterable dereferenced mapped-value views.
- Dependencies: `event-rule-configuration.hpp`, common container/exception helpers, `lttng/event-rule/event-rule-internal.hpp`, STL memory/hash facilities.
- Integration role: separates agent-domain configuration shape from normal UST/kernel channel-based configuration, matching the comment that agent domains have no channels.
- Risks and study notes: `_event_rules` stores keys as references into owned `event_rule_configuration` objects, so insertion ordering/lifetime is central. Move construction is supported, copy and move assignment are disabled, which avoids accidental reference invalidation through reassignment.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.cpp`
- Purpose: runs the sessiond thread that accepts agent registrations over TCP, updates configuration for newly registered apps, and tracks enablement state.
- Important symbols: `init_tcp_socket()` binds within configured port range and degrades by disabling agent support instead of aborting sessiond; `accept_agent_connection()` validates registration message length and protocol version; `thread_agent_management()` polls the quit pipe, registration socket, and registered agent sockets, creates `agent_app` objects, updates them under the session list lock, sends registration completion, and destroys apps on hangup.
- Dependencies: session list/orchestrator APIs, agent management API, TCP socket abstraction `lttcomm_sock`, poll helpers, atomic state, configuration globals like `the_config.agent_tcp_port`.
- Integration role: this is the network-facing control plane for Java/Python logging agents, bridging external app registrations into per-session/per-trigger agent state.
- Risks: agent support silently disables itself when all configured ports are unavailable; registration trusts a fixed protocol major/minor match; update of registered applications touches all sessions and trigger agents while holding the session list lock, so latency here affects global control operations.
- Study notes: readiness signaling via semaphore and `agent_tracing_enabled` is important because client commands query agent availability very early.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.hpp`
- Purpose: declares the agent management thread API with build-time stubs when UST support is absent.
- Important symbols: real declarations under `HAVE_LIBLTTNG_UST_CTL`; inline fallbacks return `true` for launch and `false` for tracing enabled when unsupported.
- Dependencies: only `<stdbool.h>` plus the feature macro.
- Integration role: lets the rest of sessiond compile regardless of UST support while preserving a uniform call surface.
- Risks and study notes: the stub `launch_agent_management_thread()` returning success means “no-op but okay”; code that needs actual agent capability must check `agent_tracing_is_enabled()`.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent.cpp`
- Purpose: implements agent-domain state, agent-app socket protocol, enable/disable/list operations, and per-domain trigger agent tables.
- Important symbols: hash matchers `ht_match_event_by_name()`/`ht_match_event()` define uniqueness by name + loglevel + filter; socket helpers `send_header()`, `send_payload()`, `recv_reply()` implement big-endian agent protocol; `enable_event()`, `disable_event()`, `app_context_op()`, `list_events()` marshal concrete agent commands; `agent_update()` replays enabled events/contexts to a newly registered app; `agent_find_event_by_trigger()` maps trigger event rules to agent event lookup keys.
- Dependencies: sessiond comm agent protocol structs, URCU hash/list utilities, LTTng event-rule/condition/log-level internals, UST app constants, and various global hash tables.
- Integration role: this is the core sessiond-side representation and transport logic for agent-backed logging instrumentation, used both by sessions and by trigger/event-notifier paths.
- Risks: protocol I/O assumes whole-message sends/receives and maps short reads to generic failures; `enabled_count` is a refcount, so mismatched enable/disable calls can leave remote agents incorrectly programmed; cleanup uses RCU-delayed reclamation, so publication/unpublication order matters.
- Study notes: two different scopes exist: session-scoped `agent` objects and global per-event-notifier-domain agents. Also note the non-owning `ust_event_rule_config` pointer in `agent_event`; visible code documents its purpose but not its assignment site.

## `sources/lttng-tools/src/bin/lttng-sessiond/agent.hpp`
- Purpose: declares the agent subsystem’s data structures and API surface.
- Important symbols: protocol version macros `AGENT_MAJOR_VERSION`/`AGENT_MINOR_VERSION`; global hash tables `the_agent_apps_ht_by_sock` and `the_trigger_agents_ht_by_domain`; `agent_event` with `enabled_count`, filter/exclusion payloads, and optional backing `ust_event_rule_config`; `agent` container with per-domain event hash and app context list.
- Dependencies: LTTng public types, common hash tables, URCU lists.
- Integration role: acts as the contract between sessiond orchestration/control code and the agent subsystem.
- Risks and study notes: comments clarify that `enabled_count` is not boolean and that `agent_event` access is protected by the session list lock. The API includes `agent_delete_event()` declaration, but its implementation is not shown in the provided subset.

## `sources/lttng-tools/src/bin/lttng-sessiond/channel-configuration.hpp`
- Purpose: defines immutable C++ configuration types for channels shared across sessiond internals.
- Important symbols: `ownership_model_t`; abstract base `channel_configuration` with buffer/full-policy/backend/timer parameters and pure virtual `channel_type()`; concrete `metadata_channel_configuration`; `fmt::formatter` specializations for policy/backend/ownership enums.
- Dependencies: `common/format.hpp`, `vendor/optional.hpp`, STL strings/integer types.
- Integration role: moves channel creation/configuration away from loose C structs into typed, immutable configuration objects used by orchestrators and higher-level config code.
- Risks and study notes: only metadata specialization is visible here; event/data channel specializations likely live elsewhere. Fields are `const`, so mutation requires replacement rather than in-place editing.

## `sources/lttng-tools/src/bin/lttng-sessiond/channel-memory-types.hpp`
- Purpose: provides typed result structures for channel memory usage and reclamation commands.
- Important symbols: `stream_group_owner` distinguishes per-process/per-user/system plus ABI bitness; `stream_identifier` optionally carries `cpu_id`; usage/reclamation result structs group per-stream entries; `reclaim_channel_memory_result` adds async completion token; completion/cancellation callback typedefs are declared.
- Dependencies: optional, chrono/function/vector, and `ust-application-abi.hpp`.
- Integration role: these are command-layer DTOs used to report channel memory usage and reclamation outcomes back through sessiond APIs.
- Risks and study notes: `SYSTEM` is explicitly unused for now; formatter support only covers owner type and stream identifier. The comments indicate physical vs logical size semantics and async token tracking matter for consumers of these types.

## `sources/lttng-tools/src/bin/lttng-sessiond/channel.cpp`
- Purpose: creates default `lttng_channel` attributes for different domains and buffer ownership models.
- Important symbols: `channel_new_default_attr()` allocates a channel, fills default overwrite/tracefile settings, selects domain-specific subbuffer sizes/counts/timers/output policies, sets extended attributes like blocking timeout and monitor/watchdog timers, and assigns default channel names.
- Dependencies: sessiond defaults/macros, `lttng_channel_create_internal()`, domain/buffer enums, and helper functions like `default_get_kernel_channel_subbuf_size()`.
- Integration role: central default-channel policy for both kernel and UST/agent domains before later orchestration code applies user overrides.
- Risks: invalid domain returns `nullptr`; invalid `snprintf` path leaks through early return; UST agent-like domains reuse the common UST branch except for default channel name.
- Study notes: the final comment documents that previous `channel_ust_create()` logic was moved into the UST domain orchestrator, so this file now only handles default attribute synthesis.

## `sources/lttng-tools/src/bin/lttng-sessiond/channel.hpp`
- Purpose: declares the default-channel factory.
- Important symbols: `channel_new_default_attr(lttng_domain_type, lttng_buffer_type)`.
- Dependencies: kernel/UST trace headers and control-memory wrappers.
- Integration role: thin C++/C boundary header for code that needs default channel attributes without including the implementation.
- Risks and study notes: no ownership commentary here, so callers need to know `lttng_channel_uptr` semantics from `common/ctl/memory.hpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/clear.cpp`
- Purpose: implements session clearing, including optional deferred client reply when trace output deletion completes through rotation.
- Important symbols: `cmd_clear_session()` stops active kernel/UST orchestrators, clears buffers, uses rotation with `LTTNG_TRACE_CHUNK_COMMAND_TYPE_DELETE` to delete stream files when `output_traces` is set, restarts tracing if needed, and opens packets afterward for viewer-visible boundaries; `cmd_clear_session_reply()` sends deferred success reply and closes the client socket.
- Dependencies: command/session/orchestrator APIs, defaults/error/utils, Unix socket send/close helpers.
- Integration role: clear is a high-level lifecycle command spanning tracer stop/clear/start plus consumer/relay cleanup behavior.
- Risks: relay support is version-gated and separately guarded by `relay_allows_clear`; asynchronous reply ownership is delicate because `sock_fd` may be transferred to notifier machinery; repeated clears after stop/clear or stop/rotation are intentionally no-ops.
- Study notes: the important design detail is that local/remote trace file deletion is delegated to the rotation subsystem, not done inline by clear itself.

## `sources/lttng-tools/src/bin/lttng-sessiond/clear.hpp`
- Purpose: declares the session clear command entry point.
- Important symbols: `cmd_clear_session(const ltt_session::locked_ref&, int *sock_fd)`.
- Dependencies: `session.hpp`.
- Integration role: exposes clear functionality to command-dispatch code.
- Risks and study notes: header guard comment ends with `CLEAT_H`, likely only a typo in the comment, not behavior-affecting.

## `sources/lttng-tools/src/bin/lttng-sessiond/client.cpp`
- Purpose: implements the main sessiond client command thread, command decoding/dispatch, consumer spawning, permission checks, and reply serialization.
- Important symbols: `process_client_msg()` is the core dispatcher: it validates command ids, decides whether a domain/session/consumer is needed, lazily creates kernel/UST sessions and consumer sockets, deserializes complex payloads (`receive_lttng_trigger`, `receive_lttng_event`, `receive_lttng_event_context`, `receive_lttng_error_query`), executes `cmd_*` handlers, and serializes replies into `cmd_ctx.reply_payload`; `thread_manage_clients()` accepts Unix-socket clients, retrieves peer creds, wraps `process_client_msg()` in extensive exception-to-error-code translation, and sends the final reply; `spawn_consumerd()`/`start_consumerd()` fork+exec consumer daemons and launch consumer management threads.
- Dependencies: almost every control-plane subsystem: agent support, clear/rotation/save commands, kernel and UST orchestrators, notification/trigger support, dynamic payload/buffer utilities, comm protocol structs, credentials helpers, and global configuration/state.
- Integration role: this is the primary external RPC entry point for `lttng` CLI/lib clients into sessiond, and the place where many subsystem contracts meet.
- Risks: very high complexity and branching; correctness depends on lock ordering between session list locks, session refs, and RCU state. Command handlers can assume ownership of sockets/payloads in special cases. Security-sensitive group membership checks and peer credential handling are here.
- Study notes: track three layers when reading: command framing/reply building, resource preconditions (session/domain/consumer), then command-specific `cmd_*` execution. The exception translation table at the bottom is a compact map from internal C++ failures to stable public error codes.

## `sources/lttng-tools/src/bin/lttng-sessiond/client.hpp`
- Purpose: declares client-thread startup and consumer start helpers.
- Important symbols: `launch_client_thread()` and `start_consumerd(struct consumer_data *)`.
- Dependencies: `consumer.hpp` and `thread.hpp`.
- Integration role: small public surface for sessiond bootstrap code to start its control socket thread and consumer daemons.
- Risks and study notes: ownership/lifetime details are entirely in the implementation; the header is intentionally minimal.

## `sources/lttng-tools/src/bin/lttng-sessiond/clock-class.cpp`
- Purpose: defines the trace clock class constructor and visitor entry point.
- Important symbols: constructor stores immutable name/description/uuid/offset/frequency; `accept()` dispatches to `trace_class_visitor::visit(*this)`.
- Dependencies: `clock-class.hpp` and `trace-class.hpp`.
- Integration role: part of the sessiond trace-class model used for metadata/schema generation or export.
- Risks and study notes: this file is straightforward; the main design point is use of the visitor pattern rather than direct formatting/serialization here.

## `sources/lttng-tools/src/bin/lttng-sessiond/clock-class.hpp`
- Purpose: declares the immutable base representation of a trace clock class.
- Important symbols: aliases `cycles_t`/`scycles_t`, owning alias `cuptr`, immutable fields `name`, `description`, optional `uuid`, `offset`, `frequency`, protected constructor, virtual `accept()`.
- Dependencies: optional UUID/time compatibility headers, URCU arch/system headers, STL strings/memory.
- Integration role: forms part of the object model for trace classes and supports visitor-based processing.
- Risks and study notes: copy/move are disabled, so instances are intended to be heap-owned and stable once constructed. The visitor interface is the extension point to inspect or emit clock metadata without exposing mutable state.
