# Research: sources/bpf-next/drivers/scsi/esas2r/esas2r_disc.c

Source group: `group-003199-572e5438fa83`
Grouped report: `Docs/researches/groups/group-003199-572e5438fa83_research.md`

## `sources/bpf-next/drivers/scsi/esas2r/esas2r_disc.c`
- Purpose: device discovery state machine for RAID LUNs and passthrough devices. It handles initial wait-for-devices policy, full scans, hotplug/removal events, and the translation from firmware-visible entities into the driver target database.
- Important symbols/configuration: `esas2r_disc_initialize`, `esas2r_disc_check_complete`, `esas2r_disc_queue_event`, `esas2r_disc_start_port`, `esas2r_disc_continue`; state handlers for `DCS_BLOCK_DEV_SCAN`, `DCS_RAID_GRP_INFO`, `DCS_PART_INFO`, `DCS_PT_DEV_INFO`, `DCS_PT_DEV_ADDR`, `DCS_DEV_RMV`, `DCS_DEV_ADD`; discovery event flags `DCDE_*` and `DCF_*`.
- Dependencies/integration: uses the shared `general_req`, management requests via `VDAMGT_*`, ATTO HBA IOCTL tunneling for `GET_DEV_ADDR`, target-db helpers (`esas2r_targ_db_add_raid`, `esas2r_targ_db_add_pthru`, remove/find/report helpers), and interrupt/polled orchestration from init/interrupt code.
- Integration role: `esas2r_init_adapter_hw()` starts discovery, async LUN events queue `DCDE_DEV_CHANGE`, and completion callbacks advance the single-threaded discovery FSM. It also updates deferred I/O requests once target IDs stabilize after discovery or resume/reset.
- Risks: discovery relies on one shared request (`general_req`) plus one shared uncached `disc_buffer`, so reentrancy is intentionally avoided and any unexpected overlap would be dangerous. The code assumes many firmware errors are recoverable by restarting from `scan_gen`. There are visible little-endian shortcuts, e.g. assigning `rq->vrq->scsi.target_id` with `le16_to_cpu(...)` and filling tunneled IOCTL fields with `le32_to_cpu(...)`; these are harmless on little-endian systems but show endian fragility. Device-wait timing is policy-heavy and interacts with reset/power-management state.
- Study notes: the cleanest way to follow it is by state transitions: `DEV_SCAN -> RAID_GRP_INFO -> PART_INFO` for RAID devices, then `PT_DEV_INFO -> PT_DEV_ADDR` for passthrough devices. `disc_fix_curr_requests()` is the bridge from topology rediscovery back to queued SCSI I/O.
