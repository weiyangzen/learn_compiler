# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_mgmt.c

Source group: `group-003181-136186e18407`
Grouped report: `Docs/researches/groups/group-003181-136186e18407_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_mgmt.c`
This file implements mailbox/non-embedded firmware management commands: flash access, TCP connect/offload setup, EQ delay tuning, network interface configuration, boot-session discovery, and ICD/connection invalidation helpers.

- Important flows:
  `mgmt_vendor_specific_fw_cmd` handles BSG vendor flash read/write commands.
  `mgmt_open_connection` sends TCP connect-and-offload setup and binds the connection to a CQ/default PDU rings.
  `beiscsi_exec_nemb_cmd` and `beiscsi_prep_nemb_cmd` are the reusable helpers for DMA-backed mailbox commands.
- Network/interface management:
  `beiscsi_if_get_handle`, `beiscsi_if_get_info`, `beiscsi_if_en_static`, `beiscsi_if_en_dhcp`, `beiscsi_if_set_gw`, `beiscsi_if_get_gw`, `beiscsi_if_set_vlan`, `mgmt_get_nic_conf`.
  These functions mostly build non-embedded mailbox payloads, submit them, and sometimes inspect per-record FW status beyond top-level completion.
- Boot-target handling:
  `beiscsi_boot_get_shandle`, `beiscsi_boot_get_sinfo`, `beiscsi_boot_logout_sess`, `beiscsi_boot_reopen_sess`, and `beiscsi_boot_process_compl` implement an async state machine used by the main file’s boot workqueue.
- Connection/offload helpers:
  `beiscsi_offload_cxn_v0` and `_v2` populate generation-specific target-context-update WRBs from negotiated session parameters.
  `beiscsi_invalidate_cxn`, `beiscsi_upload_cxn`, `beiscsi_mgmt_invalidate_icds` drive cleanup/error-recovery mailbox commands.
- Sysfs display helpers:
  `beiscsi_drvr_ver_disp`, `beiscsi_fw_ver_disp`, session count/family/port display helpers back the attributes declared in `be_main.c`.
- Dependencies:
  relies on `be_main.h` structures/macros, `be_iscsi.h`/`be_cmds`-style mailbox helpers, BSG transport types, and MCC queue primitives such as `alloc_mcc_wrb`, `be_mcc_notify`, `beiscsi_mccq_compl_wait`.
- Integration role:
  this is the control-plane counterpart to `be_main.c`’s data path. Most recovery, network provisioning, boot-target discovery, and firmware admin actions funnel through here.
- Risks and study notes:
  locking discipline centers on `ctrl->mbox_lock`; all mailbox submission code should be read with tag lifecycle and async callback ownership in mind.
  `beiscsi_exec_nemb_cmd` intentionally transfers DMA-buffer ownership to MCC tag state for async commands; that ownership model is easy to break if reused incorrectly.
  `beiscsi_if_get_info` loops on `-EAGAIN` to resize the response buffer based on FW-reported `actual_resp_len`, which is a useful pattern to remember for other variable-length mailbox commands.
