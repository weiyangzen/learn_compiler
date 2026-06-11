## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread-internal.hpp`

Purpose: internal data model and helper API for the sessiond notification thread: sessions/channels indexed in lock-free hash tables, notification clients, and event-notifier payload transport.

Important symbols/configuration:
- `channel_key`: `(key, domain)` identity for channel-scoped maps.
- `session_state_sample`: last sampled session state, including rotation status/location.
- `session_info`: refcounted session record with weak backrefs to `channels_ht`, per-session trigger list, and RCU reclamation.
- `channel_info`: owns a ref on `session_info`; session only keeps weak channel refs.
- `notification_client_list`: mutex + `urcu_ref` guarded subscriber list per condition; explicitly documents limited cross-thread safety with the action executor.
- `notification_client`: per-client protocol state, inbound/outbound buffering, validation flags, and “fatal communication error” state.
- `lttng_event_notifier_notification_*`: ownership-taking wrapper for tracer event notifier payloads.
- `notification_client_list_send_evaluation()`: fanout point from evaluated trigger to subscribed clients.

Dependencies:
- Public thread state in `notification-thread.hpp`.
- Notification protocol types from `lttng/notification/channel-internal.hpp`.
- RCU/lock-free hash tables via `urcu`.
- `lttng_payload`, credentials, sockets.

Integration role:
- Bridges trigger evaluation, notification fanout, and client lifecycle handling.
- Encodes the ownership model used by `notification-thread.cpp` and likely command/event handlers in sibling files.

Risks:
- Concurrency contract is intentionally narrow; misuse outside documented locking/refcount pattern is dangerous.
- Client outbound path drops notifications if a command reply is already buffered.
- Heavy reliance on weak references means destruction ordering matters.

Study notes:
- Read this alongside `notification-thread.hpp`: this file explains object ownership, while the other explains thread-wide indices.
- The comments around `notification_client_list` are the key to understanding the executor/main-thread interaction.

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.cpp`

Purpose: implementation of the notification thread event loop, socket setup, poll-set initialization, and state lifecycle.

Important symbols/configuration:
- `notifier_consumption_paused`: exported test hook.
- `notification_thread_handle_create/destroy()`: owns command queue eventfd and consumer-monitor pipe read fds.
- `notification_channel_socket_create/destroy()`: builds/unlinks the sessiond notification UNIX socket using `DEFAULT_NOTIFICATION_CHANNEL_UNIX_SOCK`.
- `init_thread_state()/fini_thread_state()`: allocate/destroy all lock-free hash tables and the action executor.
- `thread_notification()`: main poll loop dispatching:
  - new client connections,
  - internal commands,
  - consumer channel monitoring samples,
  - tracer event notifier pipes,
  - client socket I/O.
- `state.restart_poll`: forces a fresh `poll_wait()` after handlers mutate the watched fd set.

Dependencies:
- Command/event handlers are delegated to sibling units such as `notification-thread-commands.hpp` and `notification-thread-events.hpp`.
- Health subsystem, RCU registration, `lttng_poll`, action executor.
- Socket permissions depend on `the_config.tracing_group_name`.

Integration role:
- Central runtime for trigger registration, client subscriptions, channel/session state tracking, and tracer event delivery.
- Exposes `launch_notification_thread()` used by the wider sessiond startup path.

Risks:
- `init_thread_state()` returns `0` even on success path after `goto end`; failure path returns `-1`, so callers depend on that convention being preserved.
- Poll-set size is fixed to 5 initial fds; dynamic tracer/client fds are added later, so correctness depends on `lttng_poll` growth semantics.
- Errors in many handlers are treated as fatal and tear down the whole thread.

Study notes:
- The loop’s fd classification order matters: known infrastructure fds are matched first, unknown fds are assumed to be client sockets.
- `fd_is_event_notification_source()` is linear over a list, not hash-based.

## `sources/lttng-tools/src/bin/lttng-sessiond/notification-thread.hpp`

Purpose: public internal interface and full state description for the notification thread.

Important symbols/configuration:
- `notification_thread_handle`: command queue eventfd/list/lock plus consumer monitoring pipe fds and a startup semaphore.
- `notification_thread_state`: all runtime indices:
  - `client_socket_ht`, `client_id_ht`
  - `channel_triggers_ht`, `session_triggers_ht`
  - `channel_state_ht`
  - `notification_trigger_clients_ht`
  - `channels_ht`, `sessions_ht`
  - `triggers_ht`, `triggers_by_name_uid_ht`, `trigger_tokens_ht`
  - tracer event source list
  - `action_executor *executor`
  - `restart_poll`
- Long comment documents lifecycle effects for channel/session creation/destruction, trigger registration/unregistration, client subscription management, and tracer event source registration.

Dependencies:
- `action-executor.hpp`, `thread.hpp`, `common/pipe.hpp`, `urcu`.
- Trigger/notification domain types from liblttng.

Integration role:
- Defines the contract consumed by command/event handling helpers and the rotation thread’s command submissions via `notification_thread_handle`.

Risks:
- `sessions_ht` does not own `session_info`; ownership is indirect through channels. That is subtle and easy to misuse.
- Comments enumerate event numbers with minor numbering inconsistencies; semantics are clearer than numbering.

Study notes:
- This header is the best overview of notification subsystem architecture.
- The `restart_poll` comment explains why one handler consuming another fd’s state would otherwise invalidate the current poll batch.

## `sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.cpp`

Purpose: background thread that receives per-application UST notify sockets from a dispatch pipe, polls them, and forwards notifications into `ust_app_recv_notify()`.

Important symbols/configuration:
- `thread_notifiers`: quit pipe plus `apps_cmd_notify_pipe_read_fd`.
- `thread_application_notification()`: creates a poll set over the dispatch pipe, quit pipe, and dynamically added app sockets.
- On new socket receipt from `apps_cmd_notify_pipe_read_fd`, it adds the socket to poll or closes it if fd budget is exhausted.
- On app socket activity:
  - `ust_app_recv_notify()` handles input.
  - failure or hangup removes from poll and calls `ust_app_notify_sock_unregister()`.

Dependencies:
- `lttng_poll`, `lttng_pipe`, health subsystem, fd accounting via `lttng_fd_put()`.
- UST app management helpers from elsewhere (`ust_app_recv_notify`, `ust_app_notify_sock_unregister`).

Integration role:
- Complements the registration thread by handling steady-state async notifications from already-registered UST apps.

Risks:
- Partial read of dispatched socket fd from the pipe is treated as fatal.
- Hitting poll/fd limits silently drops the new notify socket after close; application behavior then depends on retry paths outside this file.

Study notes:
- This thread never creates sockets itself; it only accepts ownership of fds passed by another thread.
- Cleanup path marks health errors only when `err` stayed non-zero.

## `sources/lttng-tools/src/bin/lttng-sessiond/notify-apps.hpp`

Purpose: small build-conditional interface for launching the application notification thread.

Important symbols/configuration:
- `launch_application_notification_thread(int apps_cmd_notify_pipe_read_fd)`.
- Stub inline version under `#else` when `HAVE_LIBLTTNG_UST_CTL` is absent, returning `true`.

Dependencies:
- Build-time `HAVE_LIBLTTNG_UST_CTL`.

Integration role:
- Lets the rest of sessiond call a uniform launcher regardless of UST control support.

Risks:
- Stubbed success can hide that no notification thread exists on builds without UST support; callers must rely on feature gating elsewhere.

Study notes:
- Pure compatibility header; most behavior is in the `.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.cpp`

Purpose: implementation of a registry for channel memory reclamation requests that complete asynchronously after one or more consumer daemons report completion.

Important symbols/configuration:
- Private class `pending_memory_reclamation_request` stores:
  - request token,
  - retained `ltt_session::ref`,
  - channel name,
  - completion/cancellation callbacks,
  - expected vs completed consumer count,
  - completion gate (`_completion_allowed`) to enforce message ordering,
  - aggregate failure bit.
- `invoke_completion_callback()` removes the channel from the session’s pending set, then calls completion callback with `!_any_failed`.
- `create_request()`:
  - requires session lock (`ASSERT_LOCKED(session._lock)`),
  - adds channel to pending reclaim set,
  - creates request with completion initially disallowed,
  - uses scope-exit rollback on failure.
- `allow_completion()` and `consumer_completed()` can race safely through the registry mutex; callback execution occurs after releasing `_lock`.
- `cancel_request()` removes request and runs cancellation callback.

Dependencies:
- `session.hpp` pending reclaim bookkeeping.
- `common/error.hpp` logging macros.
- `lttng::make_scope_exit`.

Integration role:
- Mediates between synchronous client command handling and later consumer-daemon acknowledgements.

Risks:
- `invoke_cancellation_callback()` asserts the session lock is held, but `cancel_request()` does not acquire it before calling the method. That is a visible lock-contract mismatch and likely a bug.
- `consumer_completed()` increments count without upper-bound checks; duplicate consumer completions would be accepted and may complete early if upstream misbehaves.

Study notes:
- The “completion disallowed until initial reply is sent” rule is the core design constraint.
- Compare with `ltt_session::_channels_with_pending_reclaim` in `session.cpp/hpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.hpp`

Purpose: public declaration of the thread-safe registry for pending memory reclamation requests.

Important symbols/configuration:
- `pending_memory_reclamation_registry::token_t = uint64_t`.
- `create_request()`, `allow_completion()`, `consumer_completed()`, `cancel_request()`.
- `_pending_requests` is `unordered_map<token_t, unique_ptr<pending_memory_reclamation_request>>`.
- Global singleton `the_pending_memory_reclamation_registry`.

Dependencies:
- `session.hpp` because requests retain a session reference.
- `common/make-unique.hpp`, STL mutex/function containers.

Integration role:
- Gives other sessiond subsystems a single rendezvous point for reclaim request bookkeeping and completion ordering.

Risks:
- Thread safety is only at registry level; session-level side effects still depend on correct session lock usage by callers/callbacks.
- No API for bulk cancellation on session destruction is shown here; that coordination must exist elsewhere if needed.

Study notes:
- Header comments explain the race it prevents: completion must not overtake the initial client response.

## `sources/lttng-tools/src/bin/lttng-sessiond/process-attribute-tracker.hpp`

Purpose: typed tracking-policy container for process attribute filters (pid/vpid/uid/gid variants) used by session/domain configuration.

Important symbols/configuration:
- `tracking_policy`: `INCLUDE_ALL`, `EXCLUDE_ALL`, `INCLUDE_SET`.
- `resolved_process_attr_value<IntegralType>`:
  - stores resolved numeric ID,
  - optional original name,
  - compares/orders only by numeric ID.
- Exceptions:
  - `process_attribute_already_tracked`
  - `process_attribute_not_tracked`
- `process_attribute_tracker<ValueType>`:
  - owns a `std::set<ValueType> _inclusion_set`,
  - policy changes clear the set,
  - `add/remove/contains/inclusion_set/is_tracked`.
- Concrete aliases for pid/vpid/uid/vuid/gid/vgid trackers.

Dependencies:
- `common/exception.hpp`, `common/format.hpp`, `vendor/optional.hpp`, `fmt` formatter specialization for `tracking_policy`.

Integration role:
- Provides the in-memory filter model later serialized by `save.cpp`.

Risks:
- `add/remove/contains/inclusion_set` rely on `LTTNG_ASSERT(_policy == INCLUDE_SET)`; wrong API use is a hard assertion, not a recoverable error.
- UID/GID tracker deduplication by numeric ID discards distinction between a numeric input and a named input once stored.

Study notes:
- The comparison semantics intentionally preserve legacy “root” == `uid 0` behavior.
- The `fmt::formatter` at file end supports readable diagnostics.

## `sources/lttng-tools/src/bin/lttng-sessiond/process-utils.cpp`

Purpose: tiny helper to notify parent processes that sessiond is ready.

Important symbols/configuration:
- `sessiond_signal_parents()`.
- Uses `the_config.sig_parent`, `the_config.daemonize`, `the_config.background`, `the_ppid`, and `the_child_ppid`.
- Sends `SIGUSR1` via `kill()`.

Dependencies:
- Global process/config state from `lttng-sessiond.hpp`.
- POSIX signals.

Integration role:
- Startup synchronization with the original launcher and the daemonization parent.

Risks:
- Return values from `kill()` are ignored; failures are only implicitly tolerated.
- Depends on globals being initialized correctly before call.

Study notes:
- Simple but important for readiness semantics when daemonizing or backgrounding.

## `sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.cpp`

Purpose: implementation of mutable operations and validation for recording channel configuration objects.

Important symbols/configuration:
- Exception constructors:
  - `event_rule_configuration_not_found_error`
  - `context_configuration_already_present_error`
- `recording_channel_configuration` constructor wires channel base-class settings plus recording-specific policies.
- `consumption_blocking_policy` constructor validates timeout presence:
  - timeout must exist iff mode is `TIMED`,
  - otherwise throws invalid-argument error.
- `set_enabled()`.
- `get_event_rule_configuration()` lookup by `lttng_event_rule` reference wrapper.
- `add_context()` preserves insertion order and rejects duplicates by `operator==`.
- `get_contexts()` returns ordered vector.

Dependencies:
- `recording-channel-configuration.hpp`, event rule internals, formatting/exception helpers.

Integration role:
- Core config object later traversed by `save.cpp` and likely used by session/domain orchestration code.

Risks:
- `add_event_rule_configuration()` is in the header and uses `unordered_map::emplace` without duplicate handling; this `.cpp` lookup assumes uniqueness.
- Event-rule map keys are reference wrappers to objects owned by the map values; that lifetime coupling is subtle.

Study notes:
- Context order is intentionally preserved because it affects trace record layout.

## `sources/lttng-tools/src/bin/lttng-sessiond/recording-channel-configuration.hpp`

Purpose: declaration of per-recording-channel configuration, policies, event rules, and attached contexts.

Important symbols/configuration:
- Enums:
  - `buffer_allocation_policy_t`: `PER_CPU`, `PER_CHANNEL`
  - `buffer_preallocation_policy_t`: `PREALLOCATE`, `ON_DEMAND`
- `consumption_blocking_policy` with `mode::{NONE,TIMED,UNBOUNDED}` and optional timeout.
- `recording_channel_configuration` inherits `channel_configuration`, always reports `channel_type_t::DATA`.
- Public state includes timer options, reclaim-age policy, tracefile limits, enabled flag.
- `event_rules`:
  - `unordered_map<reference_wrapper<const lttng_event_rule>, uptr, ..., lttng_event_rule_ref_equal>`.
- Private `_contexts` preserves context order.
- `fmt::formatter` specializations for policy enums and full channel formatting.

Dependencies:
- `channel-configuration.hpp`, `context-configuration.hpp`, `event-rule-configuration.hpp`, liblttng event-rule internals, `optional`.

Integration role:
- Shared representation for modern session/domain configuration; serialization code in `save.cpp` consumes it directly.

Risks:
- Exposed `event_rules` container is mutable public state, so invariants are not strongly encapsulated.
- Formatter for full channel prints many fields but omits watchdog/reclaim settings, so logs are not a complete serialization.

Study notes:
- The channel owns contexts and event-rule configuration objects via `unique_ptr`; map keys point into those owned objects.

## `sources/lttng-tools/src/bin/lttng-sessiond/register.cpp`

Purpose: application registration thread for UST apps: accept connections on the app UNIX socket, receive registration messages, and enqueue `ust_command` objects for another thread.

Important symbols/configuration:
- `thread_state`: quit pipe, `ust_cmd_queue *`, ready semaphore, running flag, application socket.
- `create_application_socket()`:
  - creates UNIX socket at `the_config.apps_unix_sock_path.value`,
  - sets CLOEXEC,
  - chmods to `0666`.
- `notify_ust_apps()`: wakes applications via shared-memory futex (`shm_ust_get_mmap`, `futex_wait_update`).
- `thread_application_registration()`:
  - listens on socket,
  - polls application socket + quit pipe,
  - accepts app connection,
  - sets socket timeouts from `the_config.app_socket_timeout`,
  - receives registration with `ust_app_recv_registration`,
  - enqueues `ust_command` into wait-free queue `cds_wfcq_enqueue`,
  - wakes consumer via `futex_nto1_wake`.
- Startup uses semaphore to report initialization success/failure back to launcher.

Dependencies:
- Health subsystem, `lttng_poll`, futex/shm helpers, `ust_cmd_queue`, fd accounting.
- Global config and app registration helpers.

Integration role:
- Front door for UST applications joining the tracing session daemon.

Risks:
- Socket permissions are world read/write by design; security depends on higher-layer credential validation.
- On many failures the thread keeps running, but specific poll errors are fatal and stop registration entirely.
- Queue handoff ownership is manual: allocated `ust_command` is freed in another thread.

Study notes:
- The comment about the session list lock acting as a multi-session lock in `session.hpp` helps explain why registration is decoupled into queueing rather than applying immediately here.

## `sources/lttng-tools/src/bin/lttng-sessiond/register.hpp`

Purpose: declaration of the UST application registration thread launcher.

Important symbols/configuration:
- `launch_application_registration_thread(struct ust_cmd_queue *cmd_queue)`.

Dependencies:
- `lttng-sessiond.hpp` for `ust_cmd_queue` and thread types.

Integration role:
- Minimal interface used during sessiond startup.

Risks:
- None in the header itself; all behavior is in the implementation.

Study notes:
- This API returns an owning `lttng_thread *`, unlike `notify-apps.hpp`’s boolean launcher.

## `sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.cpp`

Purpose: implements automatic session rotation management, combining timer-queued jobs and notifications from the internal notification channel.

Important symbols/configuration:
- `rotation_thread_timer_queue`: mutex-protected job list plus wakeup pipe.
- `rotation_thread_job` types:
  - `SCHEDULED_ROTATION`
  - `CHECK_PENDING_ROTATION`
- `rotation_thread_enqueue_job()`: deduplicates `(job_type, session)` jobs, acquires a session ref, enqueues, and nudges wakeup pipe.
- `check_session_rotation_pending_on_consumers()`: polls UST/kernel consumer sockets to see whether the archived trace chunk still exists remotely.
- `check_session_rotation_pending()`: stops one-shot pending timer, checks completion, resets rotation state, notifies notification thread on completion, or rearms timer.
- `rotation_thread` constructor:
  - creates quit pipe,
  - opens notification channel to `lttng_session_daemon_notification_endpoint`,
  - polls quit pipe, timer queue pipe, notification channel socket, and a local eventfd used to flush queued notifications after subscribe/unsubscribe replies.
- `_handle_notification()` only accepts `LTTNG_CONDITION_TYPE_SESSION_CONSUMED_SIZE`; it validates that the trigger matches the session’s internal `rotate_trigger`, rotates, then resubscribes to the next threshold.
- `subscribe_session_consumed_size_rotation()` creates a hidden notify trigger with session credentials and registers it through the notification thread.

Dependencies:
- `cmd_rotate_session`, session locking, timers, notification-thread commands, consumer query APIs, trace chunk APIs, UST/kernel orchestrators.
- `lttng_notification_channel_*` APIs.

Integration role:
- Coordinates scheduled rotation, size-trigger rotation, and completion tracking across consumer daemons.

Risks:
- `launch_session_rotation()` logs “successfully launched” only via caller path, but its local `else` branch logs “aborted” on `LTTNG_OK`; that branch looks logically inverted/unreachable.
- Job queue wakeup pipe overflow is treated as survivable, so long bursts can delay processing.
- Notification handling assumes only session-consumed-size notifications arrive on this channel; any other condition type is fatal.

Study notes:
- The eventfd for subscription changes is a workaround for notification-channel semantics: command replies and notifications can interleave, so poll wakeups do not imply one-message granularity.
- `CHECK_PENDING_ROTATION` is about remote consumer drain, not about trigger evaluation.

## `sources/lttng-tools/src/bin/lttng-sessiond/rotation-thread.hpp`

Purpose: declaration of the rotation management thread and its timer queue interface.

Important symbols/configuration:
- `enum class rotation_thread_job_type { SCHEDULED_ROTATION, CHECK_PENDING_ROTATION }`.
- `rotation_thread` methods:
  - `launch_thread()`
  - `shutdown()`
  - `subscribe_session_consumed_size_rotation()`
  - `unsubscribe_session_consumed_size_rotation()`
- Private members:
  - reference to timer queue,
  - reference to `notification_thread_handle`,
  - quit pipe,
  - notification channel,
  - eventfd for subscription change wakeups,
  - poll set.

Dependencies:
- `notification-thread.hpp`, `session.hpp`, `common/eventfd.hpp`, `common/pipe.hpp`, internal notification channel type.

Integration role:
- Encapsulates rotation logic behind a small, thread-oriented API used by timer/session management code.

Risks:
- Public subscribe/unsubscribe APIs assume caller holds the session lock, but that precondition is only implicit from the `.cpp`.
- Thread object lifetime is external; `launch_thread()` hands execution to `lttng_thread` infrastructure without extra readiness handshake.

Study notes:
- Pair this header with the `.cpp` to understand why both timer jobs and notification subscriptions are needed.

## `sources/lttng-tools/src/bin/lttng-sessiond/save.cpp`

Purpose: XML serialization of session state using the newer domain/channel/context/event-rule configuration model.

Important symbols/configuration:
- `session_config::writer`: RAII wrapper over `config_writer_*`; throws `save_error`/invalid-argument errors on failure.
- Large set of conversion helpers from modern enums/types to legacy XML schema strings:
  - buffer full/consumption/allocation/preallocation policies,
  - domain types,
  - context types,
  - blocking timeout encoding.
- Channel serialization:
  - `save_channel_attributes_from_config()`
  - `save_context_from_config()`
  - `save_events_from_config()`
  - `save_channel_from_config()`
- Event-rule serializers for:
  - user tracepoints,
  - JUL/Log4j/Log4j2/Python agent logging,
  - kernel tracepoints/syscalls/kprobes/uprobes.
- Process attribute tracker serialization:
  - `save_process_id_tracker_from_domain()`
  - `save_resolved_id_tracker_from_domain()`
- Domain serialization distinguishes regular domains from agent domains, with agent channel attributes sourced from the underlying UST default channel.
- `save_session()`:
  - checks access,
  - resolves output path,
  - creates directories/file via `run_as_*`,
  - writes `<sessions><session>...`,
  - saves domains, started state, attributes, outputs, rotation schedules.
- `cmd_save_sessions()` locks the session list and saves either one session or all accessible sessions.

Dependencies:
- New config classes (`domain`, `recording_channel_configuration`, trackers, contexts, agent domains).
- Legacy XML writer/schema constants from `common/config/session-config.hpp`.
- Many liblttng event-rule accessors.
- Session lock/ref helpers from `session.hpp`.

Integration role:
- Compatibility bridge: runtime state in modern C++ config objects is serialized into the legacy `.lttng` XML schema.

Risks:
- `event_rules` is an `unordered_map`, so serialized event order is not stable.
- Kernel-only / UST-only fields are sometimes written unconditionally because the schema tolerates them; readers must preserve that compatibility.
- Agent domains depend on finding default internal UST channels by special names; absent channels yield empty `<channels>` sections.

Study notes:
- This file is mostly translation logic, not business logic.
- Good place to study how modern configuration objects map back to persisted schema.

## `sources/lttng-tools/src/bin/lttng-sessiond/save.hpp`

Purpose: save command interface and the dedicated `save_error` exception type.

Important symbols/configuration:
- `LTTNG_THROW_SAVE_ERROR(msg)` macro.
- `lttng::sessiond::exceptions::save_error`.
- `cmd_save_sessions(struct lttng_save_session_attr *attr, lttng_sock_cred *creds)`.

Dependencies:
- `common/compat/socket.hpp`, `common/exception.hpp`, `lttng/save.h`.

Integration role:
- Shared error/type boundary for the serialization code in `save.cpp`.

Risks:
- None beyond macro-based exception creation style.

Study notes:
- Thin header; semantics are almost entirely in `save.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/session.cpp`

Purpose: central session object lifecycle, lookup, locking/refcounting, trace chunk management, rotation-state reset, and pending memory reclaim bookkeeping.

Important symbols/configuration:
- Global registries:
  - `ltt_sessions_ht_by_id`
  - `ltt_sessions_ht_by_name`
  - `the_session_list`
- Lookup helpers:
  - `session_find_by_name()`
  - `session_find_by_id()`
  - `sample_session_id_by_name()`
- Session list/hash-table maintenance:
  - `add_session_list()`, `del_session_list()`
  - `add_session_ht()`, `del_session_ht()`
- Lock/ref wrappers:
  - `session_lock/unlock`, `session_get/put`
  - `ltt_session::{find_locked_session, find_session, ...}`
- `session_create()`:
  - allocates session,
  - initializes lock/refcount/notifier arrays,
  - creates default local consumer output,
  - validates or auto-generates name,
  - initializes snapshot and rotation state,
  - publishes in list and hash tables.
- `session_release()`:
  - destroys orchestrators/relayd outputs,
  - removes published session from list/hash tables,
  - temporarily tombstones refcount to run destruction notifiers via locked refs,
  - frees consumer, arrays, trigger, paths, object.
- Trace chunk handling:
  - `session_create_new_trace_chunk()`
  - `session_set_trace_chunk()` / `_session_set_trace_chunk_no_lock_check()`
  - `session_close_trace_chunk()`
- Rotation helpers:
  - `session_get_trace_archive_location()`
  - `session_reset_rotation_state()`
- Pending reclaim bookkeeping:
  - `has_pending_recording_channel_memory_reclamation()`
  - `add_pending_reclamation()`
  - `remove_pending_reclamation()`

Dependencies:
- Kernel/UST orchestrators, consumer socket APIs, trace chunk APIs, snapshot/timer helpers, pending-memory-reclamation registry consumer.
- `common/urcu.hpp` for safe iteration.

Integration role:
- Core ownership nexus for almost every higher-level sessiond subsystem.

Risks:
- Session destruction ordering is delicate: removal from name HT happens at `session_destroy()`, removal from id HT happens on final ref release.
- `_session_set_trace_chunk_no_lock_check()` performs multi-peer trace chunk creation; partial failures require careful ref rollback.
- `session_release()` manually rewrites `ref_count.refcount` to a tombstone value before notifier dispatch; this is subtle and correctness-critical.
- `sample_session_id_by_name()` reads the name hash table under RCU but without the session list lock; that is deliberate sampling semantics, not a stable reference.

Study notes:
- This file is the best source for session lifetime rules.
- Read `session_destroy()` and `session_release()` together; visible-vs-owned lifetime is intentionally split.

## `sources/lttng-tools/src/bin/lttng-sessiond/session.hpp`

Purpose: public internal definition of `ltt_session`, session list locking semantics, ref wrapper types, and session-related utility APIs.

Important symbols/configuration:
- `ASSERT_SESSION_LIST_LOCKED()` uses `session_trylock_list()` as an assertion probe.
- `ltt_session_list`: mutex, condition variable, `next_uuid`, intrusive list head.
- `ltt_session` fields cover:
  - identity/name/hostname,
  - orchestrators and consumer output,
  - lock/refcount,
  - snapshot/live/output flags,
  - rotation timers and state,
  - current/archive trace chunks,
  - notifier arrays,
  - base path override,
  - new config objects:
    - `user_space_domain`, `kernel_space_domain`
    - agent domains (`jul_domain`, `log4j_domain`, `log4j2_domain`, `python_domain`)
  - private `_channels_with_pending_reclaim` set.
- RAII reference aliases:
  - `locked_ref`, `ref`, `const_locked_ref`, `const_ref`
- Accessors:
  - `get_domain()`, `get_agent_domain()`, orchestrator getters
  - static lookup helpers returning refs/locked refs
  - pending reclaim set methods.
- Exception type `session_not_found_error` carries original query parameter (name or id).

Dependencies:
- Consumer/orchestrator/domain/snapshot/trace chunk infrastructure, dynamic arrays, non-copyable reference helper.

Integration role:
- Defines the central session object used across sessiond threads and command handlers.

Risks:
- Many methods rely on caller-held locks but enforce only through assertions.
- `get_domain()` maps agent domain classes back to `user_space_domain`, while agent-specific data lives in separate `agent_domain` members; callers must choose the correct accessor.
- The session list lock protects more than the list itself, as documented in comments; misuse can cause cross-session races during app synchronization.

Study notes:
- This header explains the locking model better than the `.cpp`.
- The coexistence of legacy session fields and newer config-domain objects is important when tracing data flow into `save.cpp` and rotation/notification code.
