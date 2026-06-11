# Research: sources/bpf-next/drivers/firewire/sbp2.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firewire/sbp2.c`
- Purpose: Linux FireWire SBP-2 transport driver that exposes IEEE-1394 storage targets as SCSI devices, handling login/reconnect/logout, ORB submission, status writes, DMA mapping, and SCSI queueing.
- Important symbols/config: module params `exclusive_login` and `workarounds`; core state structs `sbp2_target`, `sbp2_logical_unit`, `sbp2_orb`, `sbp2_management_orb`, `sbp2_command_orb`; workaround flags such as `SBP2_WORKAROUND_128K_MAX_TRANS`, `FIX_CAPACITY`, `POWER_CONDITION`; `sbp2_workarounds_table` hardcodes bridge-specific quirks.
- Dependencies/integration: binds as `fw_driver` via `sbp2_driver`; consumes FireWire core (`fw_send_request`, address handlers, bus generations), SCSI midlayer (`scsi_host_alloc`, `__scsi_add_device`, `queuecommand`, error handler), and DMA/scatterlist APIs for ORB and page-table transport.
- Risks: heavy concurrency around bus resets and ORB completion ordering; generation/node_id memory barriers are correctness-critical; timeout/cancel paths can race with status writes; `__scsi_add_device()` during reset is explicitly called out as fragile; quirk selection can alter device behavior materially.
- Study notes: trace `sbp2_probe` → unit/LUN scan → delayed `sbp2_login`; then `sbp2_scsi_queuecommand` → `sbp2_map_scatterlist` → `sbp2_send_orb` → `complete_command_orb`; reset recovery flows through `sbp2_update`, `sbp2_conditionally_block`, `sbp2_reconnect`, and `sbp2_remove`.
