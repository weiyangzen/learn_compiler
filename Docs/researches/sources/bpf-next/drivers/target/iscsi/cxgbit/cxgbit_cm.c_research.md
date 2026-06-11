# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_cm.c

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_cm.c`
- Purpose: Chelsio iSCSI target connection-management layer. It binds `iscsi_np` listen portals to Chelsio offload devices, creates/removes server listeners, accepts offloaded TCP connections, and dispatches CPL control/data events into `cxgbit_sock` state machines.
- Important symbols/config: `cxgbit_init_wr_wait()`, `cxgbit_wait_for_reply()`, `cxgbit_np_hash_*()` for `cnp`→`stid` tracking, `cxgbit_setup_np()/cxgbit_free_np()`, `cxgbit_accept_np()`, `cxgbit_offload_init()`, `cxgbit_send_tx_flowc_wr()`, `cxgbit_rx_data_ack()`, and `cxgbit_cplhandlers[]` mapping firmware opcodes to handlers.
- Dependencies: Linux net/core types, Chelsio low-level APIs (`cxgb4_*`, `libcxgb_cm.h`), CLIP table helpers for IPv6, kernel completion/list/RCU/spinlock primitives, and target-core `iscsi_np` / `iscsit_conn` objects.
- Integration role: This file is the main adapter-facing control plane for `cxgbit`. It allocates STIDs/TIDs, translates PASS_ACCEPT/PASS_ESTABLISH into `cxgbit_sock` objects, populates local/remote sockaddr state for target-core, manages TX/RX credits, and wakes waiting threads when firmware replies or abort/close events arrive.
- Risks and study notes: Timeout handling is deliberate and asymmetric: several paths preserve resources on `-ETIMEDOUT` rather than freeing immediately. Listener association depends on runtime netdev lookup and rejects bonding devices. Credit accounting (`wr_cred`, `wr_una_cred`, pending WR list) is correctness-critical; `cxgbit_credit_err()` is a useful anchor for studying TX flow control invariants.
