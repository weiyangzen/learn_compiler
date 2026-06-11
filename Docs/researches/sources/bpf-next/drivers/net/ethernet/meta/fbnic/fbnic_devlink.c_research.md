# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_devlink.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_devlink.c`
- Purpose: wires the NIC into `devlink` for firmware version reporting, PLDM flash update, and health reporters for firmware and OTP faults.
- Important symbols/configuration: `fbnic_devlink_info_get()` publishes running/stored firmware and DSN serial; `fbnic_pldm_match_record()` adds anti-rollback filtering on top of generic PCI PLDM matching; `fbnic_flash_component()` implements chunked firmware transfer using mailbox completions; reporters `fw` and `otp` expose coredump/heartbeat/OTP state.
- Dependencies: `devlink`, `pldmfw`, PCI helpers, TLV/firmware mailbox APIs from `fbnic_fw.*`, and FW capability state in `fbd->fw_cap`.
- Integration role: this is the management-plane interface. It bridges kernel userspace control paths into the firmware mailbox protocol and ties firmware/OTP failures into standard devlink health reporting.
- Risks: the firmware upgrade loop is strict about offset/length sequencing; any firmware deviation becomes `-EFAULT`. `fbnic_pldm_match_record()` parses a vendor-defined descriptor by raw offsets and literal `"AntiRollbackVer"`, so format drift would silently skip protection. Coredump collection multiplexes many in-flight reads into one completion object and depends on exact response semantics.
- Study notes: the flash path uses two message classes: start/ack and repeated write-chunk requests. The health reporter dump path is a good map of the coredump mailbox protocol from driver perspective.
