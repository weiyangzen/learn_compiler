# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_recv.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_recv.h`
- Purpose/role: common receive-path framework: reorder control, per-packet PHY metadata, RX attributes, receive buffers/frames, recv-private state, and queue/timer helpers. Key types are `struct recv_reorder_ctrl`, `struct rx_pkt_attrib`, `struct recv_priv`, `union recv_frame`, and public allocation/enqueue/entry APIs.
- Risks/study: this file encodes buffer ownership and in-place pointer arithmetic (`recvframe_pull`, `recvframe_put`, `recvframe_pull_tail`), so length/accounting bugs can corrupt frames. Reordering logic (`SN_LESS`, `REORDER_WAIT_TIME`) is central for AMPDU behavior and should be traced with STA-specific reorder state.
