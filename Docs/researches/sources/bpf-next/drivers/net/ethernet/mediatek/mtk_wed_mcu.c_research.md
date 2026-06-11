# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_mcu.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_mcu.c`
- Purpose: implements WO MCU messaging and firmware boot for MediaTek WED, including request/response SKB handling, unsolicited event dispatch, reserved-memory firmware placement, and boot release.
- Important symbols/configuration: `mem_region[]` names reserved-memory regions (`wo-emi`, `wo-ilm`, `wo-data`, `wo-boot`); `mtk_wed_mcu_send_msg()` serializes requests with per-message sequence IDs; `MTK_WED_DUMMY_CR_FWDL` is used as a firmware-download progress/ready scratch register; firmware choice is keyed by `hw->version`, DT compatibility, and WED index.
- Dependencies/integration: depends on `mtk_wed_wo_queue_tx_skb()` from `mtk_wed_wo.c`, protocol/layout definitions from `mtk_wed_wo.h`, register macros from `mtk_wed_regs.h`, Linux firmware API, reserved-memory DT helpers, and a WLAN callback `update_wo_rx_stats`.
- Risks/study notes: `mem_region` is file-global mutable state, so per-device lifetime/reuse is worth checking; firmware parsing trusts trailer/region metadata and only lightly validates lengths; response matching only checks sequence number, not command/status semantics beyond special cases; timeout is hard-coded to `20 * HZ` with a `TODO`.
