# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_target.c

Source group: `group-003353-faa14b357d8d`
Grouped report: `Docs/researches/groups/group-003353-faa14b357d8d_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/cxgbit_target.c`
- Purpose: `cxgbit` transport implementation for target-core send/receive paths. It builds offloaded TX skbs, negotiates digest/DDP/ISO features after login, parses LRO-combined RX skbs into iSCSI PDUs, and hands them to generic `iscsit_*` handlers.
- Important symbols/config: TX helpers `__cxgbit_alloc_skb()`, `cxgbit_tx_data_wr()`, `cxgbit_push_tx_frames()`, `cxgbit_map_skb()`, `cxgbit_xmit_pdu()`; login/parameter hooks `cxgbit_validate_params()`, `cxgbit_set_params()`, `cxgbit_put_login_tx()`; RX path `cxgbit_process_iscsi_pdu()`, `cxgbit_target_rx_opcode()`, `cxgbit_wait_rxq()`, `cxgbit_get_rx_pdu()`. ISO transfer is gated by `csk->max_iso_npdu`; DDP by `CSK_DDP_ENABLE`.
- Dependencies: Heavy reuse of target-core helpers from `iscsi_target.c`, Chelsio WR/CPL layout helpers, LRO metadata from `cxgbit_lro.h`, and connection state from `cxgbit_cm.c`.
- Integration role: This is the offload-specific replacement for the generic socket transport’s wire handling. It translates target-core PDUs into Chelsio WRs/SGLs on transmit, and on receive it converts adapter-generated LRO/DDP metadata into the same command-processing calls used by the normal iSCSI target stack.
- Risks and study notes: Several fast paths assume exact fragment layouts, especially immediate-data and DDP-complete cases. Partial PDU reassembly uses `csk->lro_hskb`; that carry-over state is central to understanding multi-CPL PDU assembly. Comparing this file against `iscsi_target.c` shows the core design clearly: same target semantics, different transport plumbing.
