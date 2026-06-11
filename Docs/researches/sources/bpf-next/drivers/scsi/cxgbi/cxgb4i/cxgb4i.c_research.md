# Research: sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.c

Source group: `group-003194-c39c8b881c22`
Grouped report: `Docs/researches/groups/group-003194-c39c8b881c22_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/cxgb4i/cxgb4i.c`
Purpose: Chelsio T4/T5/T6-specific iSCSI offload driver entrypoint. It binds the generic `libcxgbi` iSCSI/TCP machinery to cxgb4 firmware/CPL messaging, registers as a cxgb4 ULD, exposes an `iscsi_transport`, and manages active open/close/abort, RX/TX work requests, DDP pagepod writes, and adapter lifecycle.

Important symbols/configuration:
- Module params: `dbg_level`, `cxgb4i_rcv_win`, `cxgb4i_snd_win`, `cxgb4i_rx_credit_thres`, `cxgb4i_max_connect`, `cxgb4i_sport_base`.
- Driver registration objects: `cxgb4i_uld_info`, `cxgb4i_host_template`, `cxgb4i_iscsi_transport`.
- Core per-connection transmit helpers: `send_act_open_req{,6}()`, `send_close_req()`, `send_abort_req()`, `send_rx_credits()`, `send_tx_flowc_wr()`, `push_tx_frames()`.
- RX CPL dispatch table: `cxgb4i_cplhandlers[]` with handlers for establish/open reply/close/abort/ack/iscsi/DDP/completion events.
- DDP setup path: `cxgb4i_ddp_init()`, `ddp_set_map()`, `ddp_ppod_write_idata()`, `ddp_setup_conn_pgidx()`, `ddp_setup_conn_digest()`.

Dependencies:
- cxgb4 firmware and transport headers: `t4_regs.h`, `t4_msg.h`, `t4fw_api.h`, `cxgb4.h`, `cxgb4_uld.h`, `l2t.h`, `clip_tbl.h`.
- Generic iSCSI common layer from `../libcxgbi.h`.
- Linux SCSI/iSCSI transport and TCP/IP stack.
- Optional DCB path under `CONFIG_CHELSIO_T4_DCB`.

Integration role:
- `t4_uld_add()` creates a `cxgbi_device`, copies `cxgb4_lld_info`, enables DDP/ISO features based on firmware and memory config, initializes host/connection limits, and registers HBAs.
- `t4_uld_rx_handler()` converts CPL responses into `skb`s and dispatches by opcode.
- `cxgb4i_ofld_init()` wires cxgb4-specific callbacks into `struct cxgbi_device`, so `libcxgbi` can drive connection open/close, TX, RX credits, and CPL allocation without knowing Chelsio details.
- Module init/exit register/unregister the cxgb4 ULD and iSCSI transport.

Risks:
- State/refcount handling is delicate: ATID/TID ownership, module refcounts (`try_module_get`/`module_put`), L2T references, and `csk` refcounts all interact across async CPL callbacks.
- `push_tx_frames()` mutates WR credits, completion requests, ISO framing, and `snd_nxt`; bugs here would corrupt offload queue accounting.
- Multiple blocking waits exist indirectly via `wait_for_completion()` in digest/page-size setup replies; no timeout is visible.
- RX path is strict about sequence/PDU length matching and aborts aggressively on unexpected CPLs; this is robust but potentially unforgiving under malformed or reordered inputs.

Study notes:
- Read this file as the hardware/CPL half of the stack; pair it with `libcxgbi.c` for generic socket/session logic.
- The active-open code has per-chip request layouts (`t4`, `t5`, `t6`) and is a good map of firmware ABI differences.
- ISO support is gated by firmware version and adapter memory mode; data path handling branches on `SKCBF_TX_ISO` throughout TX assembly.
