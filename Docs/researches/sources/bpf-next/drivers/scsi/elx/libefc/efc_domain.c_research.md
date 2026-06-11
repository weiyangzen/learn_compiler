# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.c`
Purpose: domain object lifecycle and domain state machine. It creates/frees domains, handles “domain found/lost” events, drives domain alloc/attach/free, and dispatches incoming FC frames to nports/nodes.

Important symbols/configuration: `efc_domain_cb()` translates hardware-domain events into SM events; `__efc_domain_*` states cover init, wait-alloc, allocated, wait-attach, ready, wait-nports-free, wait-shutdown, and wait-domain-lost. Frame dispatch path is `efc_dispatch_frame()` → `efc_domain_dispatch_frame()` → `efc_node_dispatch_frame()`.

Dependencies/integration: depends on xarrays for `fc_id` lookup, node/nport allocators, command layer, and frame receive structures. It is the bridge between transport discovery state and per-node protocol handling.

Risks/study notes: frame hold/replay logic is central. The code intentionally queues frames when domain/nodes are not ready, then drains pending lists. `efc_domain_dispatch_frame()` takes/releases nport refs manually; that path is easy to get wrong. Domain teardown and “found while shutting down” handling use `pending_drec` and `req_domain_free`, which are worth tracing end-to-end.
