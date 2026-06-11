# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_main.c

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_main.c`
- Purpose: Module entry/exit and Chelsio ULD bridge. It creates `cxgbit_device` instances, registers the target transport with `iscsit`, handles adapter state changes, and implements the LRO receive path and optional DCB event handling.
- Important symbols/config: global `cdev_list_head` / `cdev_list_lock`, `_cxgbit_free_cdev()`, `cxgbit_set_mdsl()`, `cxgbit_uld_add()`, `cxgbit_uld_state_change()`, `cxgbit_uld_lro_rx_handler()`, `cxgbit_transport`, and `cxgbit_uld_info`. `CDEV_DDP_ENABLE` and `CDEV_ISO_ENABLE` are derived from adapter capabilities/firmware.
- Dependencies: Chelsio ULD registration (`cxgb4_register_uld()`), target transport registration (`iscsit_register_transport()`), LRO manager types, and optional DCB notifier APIs.
- Integration role: This file is the glue between adapter callbacks and the higher `cxgbit` transport. It sets negotiated limits like `cdev->mdsl`, funnels firmware RX events into `cxgbit_cplhandlers[]`, and exposes the transport callback table that target-core uses instead of plain TCP.
- Risks and study notes: Device detach is two-phase: free immediately only if no `csk` remains, otherwise wake/close connections first. LRO behavior is ordering-sensitive because some opcodes accumulate into `csk->lro_skb` while others force flush. `cxgbit_set_mdsl()` is the visible source of the transport’s MaxXmitDataSegmentLength cap.
