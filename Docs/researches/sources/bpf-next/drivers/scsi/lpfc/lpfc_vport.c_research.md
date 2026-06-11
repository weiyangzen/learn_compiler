# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.c

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_vport.c`
- Purpose: implements LPFC NPIV virtual-port lifecycle: allocation, state updates, enable/disable, discovery synchronization, and deletion.
- Important symbols/config: `lpfc_vport_set_state()` mirrors FC transport state into LPFC internal `port_state`; `lpfc_alloc_vpi()` / `lpfc_free_vpi()` manage VPI bitmaps; `lpfc_vport_sparm()` fetches service parameters via mailbox; `lpfc_vport_create()`, `lpfc_vport_disable()`, and `lpfc_vport_delete()` are the main control entry points; `lpfc_create_vport_work_array()` snapshots active vports with host references.
- Dependencies: FC transport and SCSI host APIs, LPFC mailbox/discovery helpers, timers, debugfs/sysfs helpers, and many flags/state constants from other LPFC headers.
- Integration role: this is the bridge from the FC transport’s `fc_vport` operations into LPFC resource management, fabric login/logout, and SLI4 `INIT_VPI` handling.
- Risks: the code mixes synchronous waits, async mailbox completions, and discovery state polling; reference-counting in delete is subtle because `scsi_host_get/put()` must survive asynchronous `UNREG_VPI`; on the SLI4 `INIT_VPI` failure path in `lpfc_vport_create()`, cleanup is visibly incomplete in this file (`destroy_port()` is not called there).
- Study notes: trace the state machine around `FC_VPORT_NEEDS_INIT_VPI` and `FC_VPORT_NEEDS_REG_VPI`, and pay attention to the conditions that skip FDISC or LOGO when link topology, fabric support, or VPI registration state do not line up.
