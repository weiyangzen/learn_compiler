# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.c`
Purpose: fabric-related node state machines: FLOGI/FDISC, name server discovery, fabric controller SCR/RSCN handling, and point-to-point login arbitration.

Important symbols/configuration: fabric states include `__efc_fabric_init`, `__efc_fabric_flogi_wait_rsp`, `__efc_fabric_wait_domain_attach`, `__efc_fabric_idle`; name-server states include `__efc_ns_*`; p2p states include `__efc_p2p_*`. `efc_p2p_setup()` decides winner/IDs; `efc_process_gidpt_payload()` turns namespace results into node add/missing/refound events.

Dependencies/integration: depends on ELS send helpers, domain attach, node attach, topology notifications, and backend `enable_target_rscn()` policy. It drives discovery after domain bring-up.

Risks/study notes: this file encodes many topology-specific branches and transient-node roles. `efc_get_wwpn()` actually returns `fl_wwnn`, then `efc_rnode_is_winner()` compares that value as “remote_wwpn”; the naming mismatch is visible and worth scrutinizing. `efc_process_gidpt_payload()` mutates/reads namespace payloads and current node lists, so off-by-one or endian mistakes there would affect discovery churn.
