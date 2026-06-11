# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bs.c

Source group: `group-002887-bb2c40123ba0`
Grouped report: `Docs/researches/groups/group-002887-bb2c40123ba0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822bs.c`
- Purpose: SDIO transport binding for RTL8822BS.
- Important symbols/configuration: `rtw_8822bs_id_table` matches `SDIO_DEVICE_ID_REALTEK_RTW8822BS`; `.driver_data` again points at `&rtw8822b_hw_spec`. `rtw_8822bs_driver` uses `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, and `rtw_sdio_pm_ops`.
- Dependencies: Linux SDIO/MMC APIs, `main.h`, `sdio.h`, and `rtw8822b.h`.
- Integration role: the SDIO analogue of the PCI wrapper. It bridges enumeration/power-management events into the generic SDIO core while selecting the common 8822B chipset description.
- Risks and study notes: local logic is minimal, so correctness hinges on SDIO core helpers and the `driver_data` chip-spec handoff. The SDIO PM hooks are attached via the nested `.drv.pm` field, which is easy to miss when tracing suspend/resume behavior.
