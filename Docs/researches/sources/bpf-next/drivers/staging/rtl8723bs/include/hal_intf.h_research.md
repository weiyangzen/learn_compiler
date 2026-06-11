# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_intf.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_intf.h`
- Purpose/role: top-level HAL contract between common driver logic and chip/bus backends. Key selectors are `HW_VAR_*`, `enum hal_def_variable`, `enum hal_odm_variable`, power-source flags like `RF_CHANGE_BY_*`, and generic entry points such as `rtw_hal_init`, `rtw_hal_set_hwreg`, `rtw_hal_{xmit,mgnt_xmit}`, `rtw_hal_{read,write}_{bb,rf}reg`, plus 8723B-specific hooks like `SetHwReg8723BS` and `rtl8723b_SetBeaconRelatedRegisters`. Depends on shared driver types (`struct adapter`, `struct sta_info`, `struct xmit_frame`, `enum channel_width`).
- Risks/study: most control surfaces are `u8`/enum selector APIs with weak typing, so caller/callee numeric agreement is critical. Study how generic `rtw_hal_*` shims dispatch to 8723BS SDIO implementations before changing any selector values or buffer formats.
