## `sources/lttng-tools/src/bin/lttng-sessiond/cmd.cpp`
Purpose: central `lttng-sessiond` command implementation file for client-thread operations. It handles session creation/destruction, channel/event/context management, consumer URI and relayd setup, start/stop, listing, snapshots, rotation, triggers/error queries, process-attribute tracking, metadata/statedump regeneration, and async channel-memory reclamation.

Important symbols/configuration: `cmd_*` entry points are the public command handlers; `cmd_enable_channel_internal()` and `_cmd_enable_event()` are the main internal workflow hubs. `destroy_completion_handler` plus `wait_on_path()` defer destroy completion for explicit `shm_path` sessions. `relayd_net_seq_idx` assigns per-relayd stream matching ids. The file hard-codes important policy/default behavior such as reserved metadata channel rejection, agent default channel names, `SESSION_DESTROY_SHM_PATH_CHECK_DELAY_US`, CTF2 requiring relayd minor `>= 15`, live-session timer overrides, and strict power-of-two subbuffer validation.

Dependencies: heavily coupled to session/config/orchestrator types (`session.hpp`, `domain.hpp`, `ust-domain-orchestrator.hpp`, kernel orchestrator accessors), consumer/relayd plumbing, notification and rotation threads, public `lttng_*` ABI structs/serializers, URCU read locks, and many helper APIs for trace chunks, filters, event rules, triggers, and snapshot outputs.

Integration role: this is effectively the translation layer between wire/protocol commands and the internal configuration/runtime model. A repeated pattern is “config-first, then tracer/orchestrator call, with rollback on failure”, especially for channel creation, process tracking policy changes, inclusion set updates, and event-rule enablement. It also serializes command replies directly into `lttng_payload`/`lttcomm_lttng_msg` formats, so it sits on an ABI boundary.

Risks: very large multi-responsibility file with mixed exception-based and integer error-code control flow, making recovery paths hard to audit. Several invalid-enum/default cases call `abort()`, so corrupted or unchecked inputs in internal paths are fatal. Agent domains have special-case limitations (single default-named channel, internal UST funnel events). Some paths are explicitly not fully rollback-safe, e.g. app contexts added to agents. Async destroy/reclaim logic depends on deferred callbacks, socket ownership transfer, and timer/thread cooperation, which raises lifetime/race complexity.

Study notes: follow the orchestration boundaries first: `cmd_enable_channel_internal()`, `_cmd_enable_event()`, `cmd_start_trace()`, `cmd_rotate_session()`, and `cmd_reclaim_channel_memory()`. The process-attribute tracker helpers at the top show how legacy public enums are mapped into the newer config/orchestrator model. The listing helpers (`serialize_event_rule_config_to_payload()`, `list_events_from_domain()`) also show the “new config model -> legacy reply ABI” bridge.

## `sources/lttng-tools/src/bin/lttng-sessiond/cmd.hpp`
Purpose: declaration surface for the command subsystem used by the session daemon’s dispatch layer.

Important symbols/configuration: `cmd_completion_handler` defines post-command deferred work; comments make clear handlers run without locks and can override normal reply timing. The header exposes the full `cmd_*` API grouped by concern: sessions, channels, events, listing, snapshotting, rotation, triggers, metadata, and reclaim.

Dependencies: depends on `command_ctx`, session types, snapshot output types, tracker/public ctl memory helpers, trace chunk types, and public kernel/trigger/error-query types.

Integration role: this is the contract between request dispatch code and the concrete implementations in `cmd.cpp`. It also documents which operations return `int`, `enum lttng_error_code`, object pointers, or RAII wrapper types like `lttng::ctl::trigger`.

Risks: API surface mixes exception-throwing implementations with C-style return conventions, and several functions transfer ownership through raw pointers (`return_descriptor`, `return_triggers`, `_results`, output arrays). Callers need to respect differing success/failure conventions carefully.

Study notes: use this as the index for navigating `cmd.cpp`; the grouping here mirrors the subsystem boundaries fairly well.

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.cpp`
Purpose: small command helper that exposes per-channel memory-usage queries through the session/orchestrator model.

Important symbols/configuration: `validate_agent_channel_name()` enforces that agent domains only accept their fixed default channel names. `get_channel_memory_usage()` rejects kernel-space queries, allows UST and agent domains, resolves the channel config from `session->get_domain(domain)`, then delegates to `session->get_ust_orchestrator().get_channel_memory_usage()`.

Dependencies: uses `DEFAULT_*_CHANNEL_NAME` constants, `lttng::domain_class`, session config lookup, the UST orchestrator API, and exception/logging helpers.

Integration role: thin validation/adaptation layer between higher-level command handling and the UST orchestrator’s memory accounting implementation.

Risks: kernel domain is hard-failed as unsupported, so callers must branch before use. Agent-domain support is intentionally narrow and tied to hard-coded channel naming rules. Any missing channel raises through config lookup rather than being normalized locally.

Study notes: useful for understanding how new memory-management features are intentionally scoped to UST-side channels even when surfaced through multiple logical domains.

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/get-channel-memory-usage.hpp`
Purpose: declaration for the channel-memory-usage query helper.

Important symbols/configuration: exports `commands::get_channel_memory_usage()` returning `std::vector<stream_memory_usage_group>` keyed by locked session, domain, and channel name.

Dependencies: relies on `channel-memory-types.hpp`, domain/session abstractions, and `c_string_view`.

Integration role: narrow interface used by sessiond command paths that need structured usage data without exposing orchestrator internals directly.

Risks: none in the header itself beyond the implicit requirement that callers hold a valid locked session and choose a supported domain.

Study notes: the return type signals grouping is important; memory usage is not a flat per-channel number but grouped stream data.

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.cpp`
Purpose: thin orchestration wrapper for initiating channel-memory reclamation.

Important symbols/configuration: mirrors the validation pattern from the usage query helper. `reclaim_channel_memory()` accepts `reclaim_older_than_age`, `require_consumed`, and completion/cancellation callbacks, rejects kernel domain, validates agent default channel names, resolves the channel config, and delegates to `session->get_ust_orchestrator().reclaim_channel_memory(...)`.

Dependencies: depends on the UST orchestrator reclaim API, optional duration type, channel-memory result/callback types, session domain lookup, and exception/logging helpers.

Integration role: it is the lower-level operation used by `cmd.cpp`’s higher-level async reclaim command, which handles socket lifetime and reply protocol while this file only validates and dispatches the reclaim request.

Risks: same domain constraints as the usage helper. Callback behavior and async completion semantics are external; this wrapper assumes orchestrator-side lifecycle management is correct.

Study notes: read together with `cmd_reclaim_channel_memory()` in `cmd.cpp`; this file does the domain/channel gatekeeping, while `cmd.cpp` does protocol and deferred completion wiring.

## `sources/lttng-tools/src/bin/lttng-sessiond/commands/reclaim-channel-memory.hpp`
Purpose: declaration for channel-memory reclamation entry point.

Important symbols/configuration: exports `reclaim_channel_memory()` returning `reclaim_channel_memory_result` and taking optional age threshold plus completion/cancellation callbacks.

Dependencies: uses `channel-memory-types.hpp`, `domain.hpp`, `session.hpp`, `vendor/optional.hpp`, and `std::chrono`.

Integration role: typed boundary between command logic and UST orchestrator reclaim implementation.

Risks: callback ownership and execution timing are part of the contract but not obvious from the signature alone; readers need the `.cpp` and call sites for lifecycle details.

Study notes: the `require_consumed` boolean is important; it implies reclaim policy can depend on whether data has already been consumed/output.

## `sources/lttng-tools/src/bin/lttng-sessiond/condition-internal.cpp`
Purpose: sessiond-side hashing and copying helpers for `lttng_condition` objects.

Important symbols/configuration: specialized hash functions exist for buffer-usage, session-consumed-size, session-rotation, and event-rule-matches conditions. Hash inputs include condition type and only the fields relevant to identity/comparison, using hashtable utilities like `hash_key_str`, `hash_key_u64`, and `lttng_ht_seed`. `lttng_condition_copy()` performs serialize-then-deserialize cloning through `lttng_payload`.

Dependencies: depends on internal condition subtype layouts, event-rule hashing, payload serialization/deserialization, and GPL hashtable utilities.

Integration role: supports sessiond data structures that need stable condition hashing without pulling GPL hashing helpers into `liblttng-ctl`. It also provides a generic deep-copy path for immutable-ish condition objects.

Risks: hash behavior is field-selective; changes to condition semantics require matching updates here or equality/hash mismatches can appear. Unsupported condition types call `abort()`. Copying via serialization is robust for deep copies but potentially more expensive than manual cloning.

Study notes: good file for understanding which condition fields are treated as identity. The comment explains the licensing split clearly: implementation stays in sessiond specifically to avoid GPL contamination of the control library.

## `sources/lttng-tools/src/bin/lttng-sessiond/condition-internal.hpp`
Purpose: declaration header for sessiond-only condition helpers.

Important symbols/configuration: exposes `lttng_condition_hash()` and `lttng_condition_copy()`.

Dependencies: only includes the public condition type header.

Integration role: lightweight bridge for sessiond modules that need hashing/copy services for conditions without depending on implementation details.

Risks: none in the header itself; semantics are defined entirely by the `.cpp`.

Study notes: the comment is important context for why these helpers live outside the control library.

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer-destination-type.hpp`
Purpose: defines the consumer output destination kind enum.

Important symbols/configuration: `enum consumer_dst_type { CONSUMER_DST_LOCAL, CONSUMER_DST_NET }`.

Dependencies: standalone.

Integration role: tiny shared type used across session/consumer/rotation/snapshot code to branch between filesystem-local output and relayd/network output behavior.

Risks: binary/ABI-sensitive if persisted or serialized elsewhere; the enum is intentionally minimal and central to many switch paths.

Study notes: this small type has outsized impact because many command paths in `cmd.cpp` pivot on exactly these two destination modes.

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer-output.hpp`
Purpose: declaration for consumer output network URI setup helper.

Important symbols/configuration: exports `consumer_set_network_uri(const ltt_session::locked_ref&, consumer_output *, lttng_uri *)`.

Dependencies: needs session locking context and consumer/output URI structs.

Integration role: lower-level helper used by `cmd.cpp`’s `add_uri_to_consumer()` path when building local/network consumer destinations.

Risks: interface suggests mutation of `consumer_output` depends on session context; callers must ensure proper locking and consistent URI sequencing.

Study notes: this header is thin, but it marks `consumer_set_network_uri()` as part of the command/session output plumbing rather than a generic utility.
