# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb_mcu.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb_mcu.c`
Purpose: shared mt76x02 USB MCU transport, register read/write batching, and firmware block upload. Important symbols: `mt76x02u_mcu_wait_resp`, `__mt76x02u_mcu_send_msg`, `mt76x02u_mcu_wr_rp`, `mt76x02u_mcu_rd_rp`, `mt76x02u_mcu_fw_send_data`, `mt76x02u_init_mcu`. Dependencies/integration: uses USB bulk endpoints, shared DMA message fields, FCE register programming, and plugs a `mt76_mcu_ops` vtable into `mt76_dev`. Risks/study notes: response matching relies on 4-bit MCU seq values and event type `EVT_CMD_DONE`, read batching assumes exact payload sizing, and firmware upload increments `MT_TX_CPU_FROM_FCE_CPU_DESC_IDX` manually after each block.
