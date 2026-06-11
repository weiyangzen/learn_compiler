# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821cs.c

Source group: `group-002886-6967b9853116`
Grouped report: `Docs/researches/groups/group-002886-6967b9853116_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821cs.c`
Purpose: SDIO transport binding for RTW8821CS.

Important symbols/configuration:
- `rtw_8821cs_id_table` matches `SDIO_VENDOR_ID_REALTEK` plus `SDIO_DEVICE_ID_REALTEK_RTW8821CS`.
- `driver_data` again points to `&rtw8821c_hw_spec`.
- `rtw_8821cs_driver` uses shared SDIO hooks:
  - `.probe = rtw_sdio_probe`
  - `.remove = rtw_sdio_remove`
  - `.shutdown = rtw_sdio_shutdown`
  - `.drv.pm = &rtw_sdio_pm_ops`

Dependencies:
- Includes Linux SDIO/MMC headers, `main.h`, `rtw8821c.h`, `sdio.h`.
- Depends on the rtw88 SDIO core and shared chip description.

Integration role:
- Registers the SDIO-facing variant of the same 8821C silicon with the generic SDIO transport code.
- Keeps bus-specific module metadata isolated from chip logic.

Risks:
- Same `driver_data` pattern means a wrong SDIO ID would bind the full 8821C stack to unsupported hardware.
- Power-management behavior is delegated entirely to shared SDIO code.

Study notes:
- Structurally identical to the PCIe wrapper except for Linux bus API differences; useful for understanding rtw88’s bus-abstraction model.
