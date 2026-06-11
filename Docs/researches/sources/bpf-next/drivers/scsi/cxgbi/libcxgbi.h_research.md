# Research: sources/bpf-next/drivers/scsi/cxgbi/libcxgbi.h

Source group: `group-003194-c39c8b881c22`
Grouped report: `Docs/researches/groups/group-003194-c39c8b881c22_research.md`

## `sources/bpf-next/drivers/scsi/cxgbi/libcxgbi.h`
Purpose: Shared public header for the cxgbi library and hardware-specific drivers. It defines debug helpers, core state/data structures, skb control-block layout, device callback ABI, task/DDP/ISO metadata, and exported function prototypes.

Important symbols/configuration:
- Debug/trace helpers: `enum cxgbi_dbg_flag`, `log_debug`, `pr_info_ipaddr`.
- Payload sizing and ULP constants: `SKB_TX_ISCSI_PDU_HEADER_MAX`, `ISCSI_PDU_NONPAYLOAD_LEN`, `ULP2_MODE_ISCSI`, `ULP2_MAX_PDU_PAYLOAD`, `CXGBI_MAX_ISO_DATA_IN_SKB`, `cxgbi_ulp_extra_len()`.
- Core state types: `struct cxgbi_sock`, `enum cxgbi_sock_states`, `enum cxgbi_sock_flags`.
- skb-private metadata ABI: `struct cxgbi_skb_cb`, RX/TX substructures, `enum cxgbi_skcb_flags`, and accessor macros like `cxgbi_skcb_rx_pdulen()` / `cxgbi_skcb_tx_ulp_mode()`.
- Device abstraction: `struct cxgbi_device` and its hardware callback table (`csk_ddp_*`, `csk_send_*`, `csk_init_act_open`, etc.).
- Session/task metadata: `struct cxgbi_conn`, `struct cxgbi_endpoint`, `struct cxgbi_task_data`, `struct cxgbi_iso_info`.

Dependencies:
- Linux net/scsi/skbuff headers and `libcxgb_ppm.h`.
- The header assumes consumers share the same understanding of `skb->cb` layout and `MAX_SKB_FRAGS`.

Integration role:
- Defines the ABI between `libcxgbi.c` and chip-specific drivers like `cxgb4i.c`.
- Centralizes inline helpers for refcounting, WR queue bookkeeping, state/flag mutation, and WR skb allocation.

Risks:
- `struct cxgbi_skb_cb` consumes `skb->cb`; any other subsystem using the same skb must respect this layout.
- `struct cxgbi_device` is callback-heavy; partially initialized instances would fail in opaque ways.
- Many correctness properties are encoded as inline helpers/macros rather than types, so misuse is easy if new callers bypass them.

Study notes:
- This header is the quickest way to understand object ownership: `cxgbi_device` owns ports/HBAs and hardware hooks; `cxgbi_sock` is the transport endpoint; `cxgbi_task_data` is per-iSCSI-task TX/DDP state.
- The WR pending list (`wr_pending_head/tail` plus `skb->csum` credits) is a custom mini-queue worth tracing before reading TX ack logic.
