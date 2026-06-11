# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/reg.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/reg.h`
- Purpose: master RTL8723BE register/bitfield dictionary spanning MAC, PCIe, USB, EFUSE, security CAM, PHY/BB/RF, DMA, rate tables, interrupt masks, EEPROM layout, and calibration registers.
- Important symbols/config: register addresses like `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_PCIE_CTRL_REG`; interrupt bits `IMR_*`/`HSIMR_*`; receive-control bits `RCR_*`; RF/BB addresses like `RFPGA0_*`, `ROFDM0_*`, `RF_CHNLBW`; EEPROM offsets/defaults such as `EEPROM_MAC_ADDR`, `EEPROM_CHANNELPLAN`, `EEPROM_DEFAULT_*`.
- Dependencies/integration: this header underpins nearly every visible RTL8723BE file: `sw.c` uses interrupt/RCR/EFUSE constants, `rf.c` uses RF and TXAGC registers, `trx.c` uses polling and queue-control registers, and `rtl8723com/fw_common.c` uses firmware-download registers.
- Risks/study notes: it is large, copy-heavy, and contains duplicate definitions (`REG_USB_*`, `MAX_MSS_DENSITY_*`, status bits) plus mixed 8723/88E naming, so edits must avoid silent redefinition drift. Treat it as ABI surface for MMIO access: incorrect masks here corrupt hardware state globally.
