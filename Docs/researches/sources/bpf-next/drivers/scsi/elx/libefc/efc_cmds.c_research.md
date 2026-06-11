# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.c`
Purpose: hardware-command bridge for allocating, attaching, detaching, and freeing nports, domains, and remote nodes via SLI4 mailbox/resource APIs.

Important symbols/configuration: key flows are `efc_cmd_nport_alloc/attach/free`, `efc_cmd_domain_alloc/attach/free`, and `efc_cmd_node_alloc/attach/detach`. Private helpers sequence mailbox callbacks, DMA service-parameter reads, and resource cleanup (`sli_resource_alloc/free`, `sli_cmd_*`, `issue_mbox_rqst`).

Dependencies/integration: depends on `sli4.h`, `efc_sm.h`, and callback hooks like `efc_nport_cb`, `efc_domain_cb`, `efc_remote_node_cb`. It is the low-level backend used by higher state machines in domain/nport/node code.

Risks/study notes: asynchronous mailbox completion drives state progression, so cleanup paths are critical. The code mixes immediate failure cleanup with deferred callbacks. `efc_cmd_nport_alloc()` has a contradictory comment on the `else if (!wwpn)` branch (“domain NULL and wwpn non-NULL”) versus actual condition; study behavior rather than comment. Resource lifecycle is split across several helpers, so leaks/double-free bugs would likely appear around failed INIT/READ_SPARM/REG/UNREG sequences.
