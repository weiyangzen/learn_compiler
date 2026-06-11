# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.c`
- Purpose: shared firmware download/reset flow for RTL8723-family devices.
- Important symbols/config: `rtl8723_enable_fw_download`, `rtl8723_write_fw`, `rtl8723ae_firmware_selfreset`, `rtl8723be_firmware_selfreset`, `rtl8723_fw_free_to_go`, `rtl8723_download_fw`. Key protocol bits are `MCUFWDL_RDY`, `FWDL_CHKSUM_RPT`, `WINTINI_RDY`, page size `4096`, and per-chip max-page selection (`6` for AE, `8` for BE).
- Dependencies/integration: uses register constants from `fw_common.h` and lower-level helpers like `rtl_fw_page_write`, `rtl_fill_dummy`, `rtl_read/write_*`; called from chip init after firmware has been fetched in `sw.c`.
- Risks/study notes: `rtl8723_download_fw()` logs an error if `rtl8723_fw_free_to_go()` fails but still returns `0`, which can mask firmware bring-up failures. The `version` parameter passed into `rtl8723_write_fw()` is unused in the visible implementation.
