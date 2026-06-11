# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.h

Source group: `group-003257-59a9d7d6a3ff`
Grouped report: `Docs/researches/groups/group-003257-59a9d7d6a3ff_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.h`
Purpose: shared UAPI-like internal ABI header for qla2xxx BSG vendor commands, status codes, and request/response payload layouts.

Important symbols/configuration: vendor opcodes `QL_VND_*` define the command namespace used by `qla_bsg.c`; `EXT_STATUS_*` defines vendor reply status values distinct from SCSI `DID_*`; packed structs such as `qla_bsg_a84_mgmt`, `qla_port_param`, `qla_mbx_passthru`, `qla_image_version_list`, `qla_i2c_access`, `qla_flash_update_caps`, `qla_bbcr_data`, `qla_dport_diag(_v2)`, `qla_active_regions`, and `qla_drv_attr` describe payload formats.

Dependencies/integration: included by BSG implementation and extended by `qla_edif_bsg.h`; these definitions are the command ABI expected by user-space tools issuing FC_BSG vendor requests.

Risks/study notes: all structs are packed and size-sensitive, so any field change is protocol-breaking; command/status numbering must stay synchronized with dispatch logic in `qla_bsg.c`; this header is the best starting point for decoding opaque vendor BSG traffic before tracing implementation details.
