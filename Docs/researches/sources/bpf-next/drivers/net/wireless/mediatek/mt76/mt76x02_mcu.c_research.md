# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.c`
Purpose: generic mt76x02 MCU command/response plumbing for non-USB-specific callers. Important symbols: `mt76x02_mcu_msg_send`, `mt76x02_mcu_parse_response`, `mt76x02_mcu_function_select`, `mt76x02_mcu_set_radio_state`, `mt76x02_mcu_calibrate`, `mt76x02_mcu_cleanup`. Dependencies/integration: uses core mt76 MCU queues/response handling and the DMA message header format from `mt76x02_dma.h`; family code uses it for calibration, radio power, and queue selection. Risks/study notes: command sequencing is 4-bit and must avoid zero, `mcu_timeout` permanently gates future sends until reset, and MT76x2e calibration has a special COM_REG0 completion handshake.
