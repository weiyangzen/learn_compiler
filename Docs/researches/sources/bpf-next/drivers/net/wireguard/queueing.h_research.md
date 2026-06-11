# Research: sources/bpf-next/drivers/net/wireguard/queueing.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/queueing.h`
Purpose: queueing API plus packet metadata/control-block definitions and inline scheduling helpers. Important symbols: `PACKET_CB`, `packet_state`, `wg_queue_enqueue_per_device_and_peer`, per-peer tx/rx enqueue helpers, packet scrub helpers, CPU selection helpers.
Dependencies/integration: used by send, receive, socket-facing transmit path, and worker functions. Risks/study notes: packet lifetime relies on extra peer/keypair refs taken before state transitions; inline helpers encode the core ordered-parallel pipeline semantics.
