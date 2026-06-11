# Research: sources/bpf-next/drivers/scsi/device_handler/scsi_dh_emc.c

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_emc.c`
- Purpose: array-specific device handler for EMC CLARiiON AX/CX/FC family, using vendor VPD data plus MODE SELECT “trespass” commands to move ownership between storage processors.
- Core state: `clariion_dh_data` stores flags for short-vs-long trespass and honoring reservations, a shared I/O buffer, and per-path ownership/default-SP/current-SP metadata.
- Discovery/config: `clariion_std_inquiry()` parses standard inquiry/model information to decide between short and long trespass formats; `clariion_send_inquiry()` fetches VPD page `0xC0` and `parse_sp_info_reply()` extracts failover mode, SP ownership, preferred path, and access state.
- Activation path: `clariion_activate()` refreshes inquiry state, short-circuits if already owned, else calls `send_trespass_cmd()` and then re-reads inquiry status.
- Error handling: `trespass_endio()` interprets sense data for copy-in-progress and non-disruptive upgrade cases as temporary busy; `clariion_check_sense()` treats passive-path `NOT READY 04/03` and some unit attentions as expected multipath behavior.
- Integration role: exposes handler `"emc"` via `scsi_register_device_handler`; `clariion_prep_fn()` blocks I/O on non-owned paths by returning `BLK_STS_IOERR`.
- Dependencies: SCSI DH framework, standard inquiry buffer already present in `sdev->inquiry`, vendor VPD page `0xC0`.
- Risks: much behavior depends on vendor-specific VPD layout offsets (`buffer[28]`, `buffer[48]`, etc.), so malformed firmware responses would be hard to diagnose. `long_trespass` and `short_trespass` arrays are mutated in place before send, so callers rely on single-threaded use per invocation pattern.
- Study notes: understand the distinction between discovery (`parse_sp_model`, `parse_sp_info_reply`) and activation (`send_trespass_cmd`); this module is comparatively linear.
