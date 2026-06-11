# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_mgmt.h

Source group: `group-003181-136186e18407`
Grouped report: `Docs/researches/groups/group-003181-136186e18407_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_mgmt.h`
This header declares management-plane interfaces and defines mailbox payload formats used by `be_mgmt.c` and callers.

- Purpose:
  expose firmware-management APIs, boot/session helpers, interface configuration calls, and request/response structs shared across the driver.
- Important symbols:
  `IP_ACTION_ADD/DEL`, `IP_V4_LEN`, `IP_V6_LEN`, PCI UE register offsets, `BE_INVLDT_CMD_TBL_SZ`, `BEISCSI_WRITE_FLASH`, `BEISCSI_READ_FLASH`.
- Key data definitions:
  `invldt_cmd_tbl` and `union be_invldt_cmds_params` define the invalidate-ICD mailbox payload.
  `mgmt_hba_attributes` and `mgmt_controller_attributes` model controller inventory data.
  `be_bsg_vendor_cmd` models flash access requests.
  `beiscsi_endpoint` is the endpoint object shared across management/open/offload flows.
- Dependencies:
  includes `be_iscsi.h`, `be_main.h`, and iSCSI BSG headers; many prototypes depend directly on `beiscsi_hba`, `be_dma_mem`, and mailbox response structs declared elsewhere.
- Integration role:
  this header is the public internal API for the driver’s control plane; main-path code calls into it for connection setup, boot-target work, interface config, and recovery.
- Risks and study notes:
  the helper macro `ISCSI_GET_PDU_TEMPLATE_ADDRESS` assumes a visible `phba` identifier rather than its formal argument, so it is macro-fragile.
  Several prototypes mention types defined outside this subset, so understanding exact mailbox wire formats requires the companion command headers too.
