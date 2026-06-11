# Research: sources/bpf-next/drivers/target/target_core_pscsi.c

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_pscsi.c`
Implements the `pscsi` backend, bridging target-core commands to an existing Linux SCSI device and request queue. This is the passthrough backend rather than an emulated storage engine.

Important symbols: `pscsi_ops` backend registration, HBA lifecycle (`pscsi_attach_hba`, `pscsi_detach_hba`, `pscsi_pmode_enable_hba`), device discovery/config (`pscsi_configure_device`, `pscsi_set/show_configfs_dev_params`), request execution (`pscsi_parse_cdb`, `pscsi_execute_cmd`, `pscsi_map_sg`, `pscsi_req_done`), and inquiry/VPD harvesting (`pscsi_set_inquiry_info`, `pscsi_get_inquiry_vpd_serial`, `pscsi_get_inquiry_vpd_device_ident`).

Dependencies are Linux SCSI midlayer/block layer APIs such as `scsi_host_lookup`, `scsi_execute_cmd`, `scsi_alloc_request`, `blk_execute_rq_nowait`, bio construction, and target-core passthrough helpers like `passthrough_parse_cdb`. The backend advertises `TRANSPORT_FLAG_PASSTHROUGH`, `TRANSPORT_FLAG_PASSTHROUGH_ALUA`, and `TRANSPORT_FLAG_PASSTHROUGH_PGR`, which affects reservation handling in `target_core_pr.c`.

Integration role: wraps a real `struct scsi_device` as a target-core `se_device`, exposes vendor/model/revision and VPD data into `t10_wwn`, and forwards most command execution into the lower SCSI stack. `pscsi_complete_cmd()` also post-processes mode pages and tape sense semantics for target-core expectations.

Risks: device setup has several mode-dependent ownership paths (`PHV_VIRTUAL_HOST_ID` vs `PHV_LLD_SCSI_HOST_NO`); request SG mapping manually assembles bios and rejects SG elements spanning page boundaries; completion behavior depends on backend sense data validity; tape special cases modify `sector_size` dynamically. Because PGR passthrough is enabled by default, reservation behavior is split between this backend and the lower device.

Study notes: start from `pscsi_ops`, then follow `configure_device` to see how a Linux SCSI device becomes a target backend, and `pscsi_execute_cmd`/`pscsi_req_done` to see the steady-state I/O path. Tape and mode-sense handling are the main backend-specific quirks.
