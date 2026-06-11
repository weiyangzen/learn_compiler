# Research: sources/bpf-next/drivers/mailbox/mtk-vcp-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mtk-vcp-mailbox.c`
- Purpose: MediaTek VCP mailbox controller exposing one channel that transfers an `mtk_ipi_info` structure through a shared slot region.
- Important symbols/config: `mtk_vcp_mbox_cfg` supplies `set_in` and `clr_out` offsets; RX thread stores incoming data in `priv->ipi_recv`, which contains an allocated `msg` buffer sized to `MTK_VCP_MBOX_SLOT_MAX_SIZE`.
- Core flow: `send_data` checks that the chosen IPI bit is idle in `set_in`, bounds-checks `slot_ofs + len`, copies the payload into MMIO with `__iowrite32_copy`, then sets the IPI bit; threaded IRQ reads `clr_out` as the IRQ status, copies the full slot space out with `__ioread32_copy`, calls `mbox_chan_received_data()`, then clears the IRQ status.
- Dependencies/integration: uses polling TX completion by re-reading `set_in`; DT translation requires zero phandle args; depends on `linux/mailbox/mtk-vcp-mailbox.h` for `mtk_ipi_info` and slot size.
- Risks/study notes: `last_tx_done()` dereferences `chan->active_req` as `struct mtk_ipi_info *`, so completion polling assumes the active request pointer remains valid; RX copies the entire slot area regardless of actual message length.
