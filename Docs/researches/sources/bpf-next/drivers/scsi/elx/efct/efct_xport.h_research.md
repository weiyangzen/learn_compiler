# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_xport.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_xport.h`
Purpose: transport-facing header for the `efct` side of the driver. It defines control/status command enums, statistics payloads, and the main `struct efct_xport` that ties nodes, IO pools, pending IO bookkeeping, link state, and stats together.

Important symbols/configuration: `enum efct_xport_ctrl` and `enum efct_xport_status` define the control/status ABI for transport operations; `struct efct_xport_link_stats`, `struct efct_xport_host_stats`, `struct efct_xport_fcp_stats`, and `union efct_xport_stats_u` shape stats exchange; `struct efct_xport` stores requested WWNs, node table, IO-pending list with lock, atomic counters, configured link state, and a stats timer.

Dependencies/integration: depends on kernel primitives (`completion`, `atomic_t`, `spinlock_t`, `timer_list`, `list_head`) and on core driver objects like `struct efct`, `struct efc_node`, `struct efct_io_pool`. Prototypes show this layer sits above libefc/libtransport and below FC transport templates.

Risks/study notes: this header is state-heavy and concurrency-sensitive; pending IO list ownership is documented only in comments. The `...` varargs control API (`efct_xport_control`) hides type safety. Statistics layout looks ABI-like, so field order matters.
