# Research: sources/bpf-next/drivers/scsi/device_handler/scsi_dh_rdac.c

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_rdac.c`
- Purpose: device handler for LSI/Engenio/NetApp E-Series RDAC arrays, including controller discovery, ownership checks, and queued MODE SELECT failover for one or more LUNs.
- Core objects: `rdac_controller` is shared per array/controller/host and owns the mode-select work item plus shared failover queue; `rdac_dh_data` is per-device path state; `rdac_queue_data` holds pending activation callbacks.
- Discovery path: `get_lun_info()` parses VPD `0xC8` to identify array and LUN; `initialize_controller()` parses VPD `0xC4` to determine controller slot and attach to a shared `rdac_controller`; `check_ownership()` parses VPD `0xC9` for mode, ownership, and preferred path; `set_mode_select()` uses VPD `0xC2` to choose MODE SELECT(6) vs MODE SELECT(10).
- Failover path: `rdac_activate()` decides if ownership transfer is needed based on mode and preference, then `queue_mode_select()` batches requests onto controller-local work `send_mode_select()`. `rdac_failover_get()` builds the appropriate page 0x2c payload with LUN bitmap.
- Concurrency model: controller registry `ctlr_list` under `list_lock`; failover serialization via per-controller ordered work and `ms_lock`; RCU protects `dh_list` during access-state propagation.
- Request/sense handling: `rdac_prep_fn()` blocks passive paths; `rdac_check_sense()` recognizes several RDAC-specific transition conditions and ownership-loss errors.
- Integration role: registered device handler `"rdac"` for multipath stacks using E-Series/Engenio semantics.
- Risks: heavy reliance on vendor VPD page formats and magic ASC/ASCQ values. Shared-controller work batching is efficient but makes lifecycle/refcount handling subtle, especially around detach while work is queued. `release_controller()` removes from global list without its own locking, expecting callers to hold `list_lock`.
- Study notes: study the four VPD pages (`C2/C4/C8/C9`) first; then read `send_mode_select()` to see how per-LUN activation requests are coalesced.
