# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.c`
- Purpose: implements the IOSM shared-memory IPC protocol data path and control path: message ring allocation/commit, UL/DL transfer descriptor lifecycle, pipe cleanup, and status queries.
- Important symbols: `ipc_protocol_free_msg_get()` reserves a message-ring slot; `ipc_protocol_msg_hp_update()` publishes the new head and rings `ipc_pm_signal_hpda_doorbell()`. Message builders are `ipc_protocol_msg_prepipe_open()`, `_close()`, `_prep_sleep()`, `_prep_feature_set()`, all dispatched by `ipc_protocol_msg_prep()`.
- Data movement: `ipc_protocol_ul_td_send()` fills UL TDs from an `sk_buff_head`; `ipc_protocol_ul_td_process()` validates completed UL TDs against `IPC_CB(skb)->mapping`; `ipc_protocol_dl_td_prepare()` allocates DMA-backed RX skbs; `ipc_protocol_dl_td_process()` validates DMA address/length/completion status and discards aborted/error buffers.
- Dependencies/integration: tightly coupled to `struct iosm_protocol`, shared-memory layout `p_ap_shm`, PCIe DMA helpers (`ipc_pcie_alloc_skb()`, `ipc_pcie_kfree_skb()`), per-pipe ring state in `struct ipc_pipe`, and completion tracking via `rsp_ring`.
- Risks/study notes: correctness depends on endian conversions and head/tail bookkeeping across firmware-owned shared memory; cleanup resets shared head/tail arrays unconditionally; UL/DL completion paths reject mismatched DMA addresses and oversize buffers, which is good for corruption detection but can drop traffic if firmware/driver ring state diverges.
