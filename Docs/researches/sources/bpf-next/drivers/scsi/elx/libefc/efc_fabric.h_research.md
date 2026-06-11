# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.h`
Purpose: declarations for fabric, name-server, fabric-controller, and p2p state machines plus a few helpers.

Important symbols/configuration: exposes all `__efc_fabric_*`, `__efc_ns_*`, `__efc_fabctl_*`, and `__efc_p2p_*` handlers, plus `efc_p2p_setup()`, `efc_fabric_set_topology()`, and `efc_fabric_notify_topology()`.

Dependencies/integration: includes FC protocol headers and is pulled in by `efc.h`.

Risks/study notes: multiple prototypes are not matched by visible implementations in this subset (`__efc_fabric_domain_attach_wait`, `__efc_fabric_wait_nport_attach`, `__efc_ns_logo_wait_rsp`, `__efc_fabctl_wait_node_attach`, `__efc_p2p_domain_attach_wait`). Treat this header as broader than the shown implementation.
