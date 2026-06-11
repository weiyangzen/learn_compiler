# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723cs.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723cs.c`
Purpose: SDIO bus glue for devices identified as `RTW8723CS`, but wired to the RTL8703B hardware spec.

Important symbols/configuration:
- `rtw_8723cs_id_table[]` maps the SDIO device ID to `&rtw8703b_hw_spec`.
- `rtw_8723cs_driver` uses common SDIO entry points: `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, `rtw_sdio_pm_ops`.

Dependencies:
- Linux SDIO subsystem headers.
- Common `rtw88` SDIO layer in `sdio.h`.
- `rtw8703b_hw_spec`.

Integration role:
- This is the device-registration module that binds a bus-enumerated SDIO function to the 8703B chip implementation.

Risks:
- The surprising part is naming: `8723cs` uses `rtw8703b_hw_spec`, so model naming and silicon family naming are not one-to-one here.
- All hardware behavior depends on the correctness of that aliasing.

Study notes:
- For bus modules, the key question is always which `rtw_chip_info` they point to; here it is 8703B, not 8723D.
