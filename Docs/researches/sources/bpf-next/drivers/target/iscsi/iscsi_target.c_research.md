# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target.c

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target.c`
- Purpose: Mainline iSCSI target core plus the default iSCSI/TCP transport implementation. It owns IQN/network-portal/session/connection lifecycle, protocol validation, command queues, RX/TX kthreads, and construction/parsing of standard iSCSI PDUs.
- Important symbols/config: global registries (`g_tiqn_list`, `g_np_list`, `tiqn_idr`, `sess_ida`, caches), transport tables `iscsi_target_transport`, command handlers like `iscsit_setup_scsi_cmd()`, `iscsit_process_scsi_cmd()`, `iscsit_check_dataout_hdr()/payload()`, `iscsit_handle_*` for NOP/TMF/Text/Logout/SNACK, queue engines `iscsit_immediate_queue()` / `iscsit_response_queue()`, and connection/session teardown in `iscsit_close_connection()` / `iscsit_close_session()`.
- Dependencies: target core APIs, CRC32C, kernel socket/kthread infrastructure, session/login/recovery helpers from other `iscsi_target_*` units, and transport callbacks via `struct iscsit_transport`.
- Integration role: `cxgbit` plugs into this file’s transport abstraction. The offload driver reuses the same command/session/error-recovery machinery and only overrides network-portal setup, RX/TX PDU movement, and a few transport-specific hooks such as R2T/DDP handling and command unmap/free.
- Risks and study notes: This file is highly stateful and lock-heavy. Correctness depends on command-state transitions, CmdSN/StatSN ordering, recovery-level behavior, and queue discipline across RX/TX threads. For studying `cxgbit`, the most relevant comparison points are the generic TCP RX/TX implementations here versus the offload-specific replacements in `cxgbit_target.c`.
