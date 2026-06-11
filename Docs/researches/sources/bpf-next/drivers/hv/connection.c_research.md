# Research: sources/bpf-next/drivers/hv/connection.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/connection.c`
- Purpose: owns global VMBus connection setup/teardown, protocol version negotiation, message-page and monitor-page allocation, relid lookup, event callback dispatch, and generic `vmbus_post_msg()` transport retries.
- Key symbols/config: global `vmbus_connection`; ordered `vmbus_versions[]`; module param `max_version`; `vmbus_negotiate_version()`, `vmbus_connect()`, `vmbus_disconnect()`, `relid2channel()`, `vmbus_on_event()`, `vmbus_set_event()`.
- Dependencies/integration/risk/study notes: depends on `hv_post_message()`, per-CPU Hyper-V context, `set_memory_decrypted/encrypted()`, and channel workqueues created here then used by `channel_mgmt.c`; failure handling intentionally leaks pages if encryption state is unknown, and connect/disconnect semantics depend on protocol-version-specific message connection IDs and confidential-VM behavior.
