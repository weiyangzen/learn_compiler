# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/usb_mcu.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/usb_mcu.c`
Purpose: MT76x0U-specific firmware loading over USB. Important symbols: `mt76x0u_upload_firmware`, `mt76x0_get_firmware`, `mt76x0u_load_firmware`, `mt76x0u_mcu_init`; firmware header validation checks ILM/DLM sizes and requires ILM to exceed `MT_MCU_IVB_SIZE`. Dependencies/integration: uses shared USB MCU transport (`mt76x02u_mcu_fw_send_data`, `mt76u_vendor_request`), common firmware metadata (`mt76x02_fw_header`), and sets ethtool fw version through `mt76x02_set_ethtool_fwver`. Risks/study notes: fallback from `MT7610E_FIRMWARE` to `MT7610U_FIRMWARE` is explicit, invalid size checks return `-ENOENT`, and the sequence relies on precise register programming before upload and polling `MT_MCU_COM_REG0` for firmware start.
