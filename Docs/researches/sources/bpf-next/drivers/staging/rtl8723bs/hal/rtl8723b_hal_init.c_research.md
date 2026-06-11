# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_hal_init.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_hal_init.c`
- Purpose: main 8723B HAL control plane for firmware download/reset, efuse reads/parsing, chip-version detection, beacon setup, rate-mask updates, Tx descriptor construction, and `SetHwReg8723B`/`GetHwReg8723B` dispatch.
- Important symbols: `_FWDownloadEnable`, `_WriteFW`, `polling_fwdl_chksum`, `_FWFreeToGo`, `rtl8723b_FirmwareDownload`, `Hal_ReadEFuse`, `ReadChipVersion8723B`, `rtl8723b_update_txdesc`, `rtl8723b_fill_fake_txdesc`, `SetHwReg8723B`, `GetHwReg8723B`, `GetHalDefVar8723B`.
- Dependencies/integration: heavy user of `rtw_read/write{8,16,32}`, firmware loader API, efuse helpers, ODM rate selection, BT coexist hooks, H2C firmware commands, and register/mask constants from the HAL headers. This is the bridge between core MAC/PHY state and SDIO-specific init/xmit paths.
- Risks/study notes: `_BlockWrite` has an apparently incomplete “phase 2” path that computes 8-byte block counts but never writes them; `pBTFirmware` is allocated but unused; many flows rely on magic register values and polling loops; `hw_var_set_correct_tsf` uses `do_div` on `pmlmeext->TSFValue`, which mutates the dividend; `rtl8723b_cal_txdesc_chksum` ORs 16-bit words rather than using a more obvious additive checksum, so descriptor checksum semantics should be verified against hardware docs.
