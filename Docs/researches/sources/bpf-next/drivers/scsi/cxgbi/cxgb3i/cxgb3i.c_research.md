# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.c

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb3i/cxgb3i.c`
Purpose: T3-specific Chelsio iSCSI offload driver. It registers with the cxgb3 offload stack, defines CPL handlers, manages offloaded TCP/iSCSI connections, programs DDP/pagepod resources, and hooks into the generic iSCSI transport layer.

Important symbols/configuration:
- Module params: `dbg_level`, `cxgb3i_rcv_win`, `cxgb3i_snd_win`, `cxgb3i_rx_credit_thres`, `cxgb3i_max_connect`, `cxgb3i_sport_base`.
- Registration objects: `t3_client`, `cxgb3i_host_template`, `cxgb3i_iscsi_transport`.
- Connection TX/RX/CPL path: `send_act_open_req`, `send_close_req`, `send_abort_req`, `send_abort_rpl`, `send_rx_credits`, `push_tx_frames`, `do_act_establish`, `do_act_open_rpl`, `do_peer_close`, `do_close_con_rpl`, `do_abort_req`, `do_abort_rpl`, `do_iscsi_hdr`, `do_wr_ack`.
- Offload/DDP setup: `cxgb3i_ofld_init`, `cxgb3i_ddp_init`, `ddp_set_map`, `ddp_clear_map`, `ddp_setup_conn_pgidx`, `ddp_setup_conn_digest`.
- Device lifecycle: `cxgb3i_dev_open`, `cxgb3i_dev_close`, `cxgb3i_dev_event_handler`, module init/exit.

Dependencies:
- Linux module/SCSI/iSCSI core APIs.
- cxgb3 offload/CPL infrastructure: `common.h`, `t3_cpl.h`, `t3cdev.h`, `cxgb3_offload.h`, `firmware_exports.h`.
- Shared cxgbi library via `../libcxgbi.h`.

Integration role:
- Adapts generic `cxgbi` iSCSI session/connection logic to Chelsio T3 hardware and firmware protocols.
- Registers as a `cxgb3_client`, allocates TIDs/ATIDs/L2T entries, and translates CPL events into generic socket/session actions.

Risks:
- Heavy stateful interaction between host-side socket state (`csk->state`, flags, WR credits) and hardware CPL replies; races are explicitly handled but complex.
- Preallocated close/abort CPL SKBs are required for error handling under memory pressure; failures here change recovery behavior.
- `do_iscsi_hdr()` assumes specific coalesced-CPL layout and manually peeks footer-like data from the skb tail, so format drift would be dangerous.

Study notes:
- Read in three passes: registration/templates, CPL send/receive state machine, then DDP programming.
- `push_tx_frames()` is the critical transmit scheduler: it accounts WR credits, prepends `tx_data_wr`, and decides when to request completion.
- `cxgb3i_ddp_init()` shows how firmware-reported pagepod bounds are converted into cxgbi tag format and capability wiring.
