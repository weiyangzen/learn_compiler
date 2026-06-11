# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_recv.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723bs_recv.c`
- Purpose: SDIO receive-side software pipeline: initialize recv buffers, parse Rx descriptors, allocate/copy SKBs, attach PHY info, dispatch normal frames, and route C2H packets.
- Important symbols: `update_recvframe_attrib`, `update_recvframe_phyinfo`, `rtl8723bs_recv_tasklet`, `rtl8723bs_c2h_packet_handler`, `rtl8723bs_init_recv_priv`, `rtl8723bs_free_recv_priv`.
- Dependencies/integration: fed by `sdio_ops.c` via queued `recv_buf`s; uses ODM PHY parsing, station lookup, MLME state, and `rtl8723b_process_phy_info`.
- Risks/study notes: `pattrib->shift_sz` is consumed in offset calculations but is never populated in the visible descriptor parser; malformed packets break out and effectively drop the rest of the current recv buffer; the tasklet performs frequent `GFP_ATOMIC` allocations and full packet copies, which is simple but costly.
