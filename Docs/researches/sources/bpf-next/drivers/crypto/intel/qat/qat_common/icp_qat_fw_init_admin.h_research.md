# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_init_admin.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_init_admin.h`
Defines the admin/init firmware request/response ABI: init AE, heartbeat, capabilities, rate limiting, PM state, SVN operations, and various query responses. It is used for control-plane messaging rather than data-path crypto operations.

Key items are `enum icp_qat_fw_init_admin_cmd_id`, `struct icp_qat_fw_init_admin_req`, `struct icp_qat_fw_init_admin_resp`, and `struct icp_qat_fw_init_admin_pm_info`. Study notes: many responses multiplex different payloads through unions, so correct command/response pairing is essential.
