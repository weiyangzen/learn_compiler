# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cs.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822cs.c`
- Purpose: SDIO module wrapper for RTL8822CS.
- Important symbols: `rtw_8822cs_id_table` exposes one Realtek SDIO ID with `driver_data = &rtw8822c_hw_spec`; `rtw_8822cs_driver` wires probe/remove/shutdown and `rtw_sdio_pm_ops`.
- Dependencies: Linux SDIO/MMC APIs, shared SDIO transport (`sdio.h`), common driver state (`main.h`), and chip description (`rtw8822c.h`).
- Integration role: enables the generic SDIO core to instantiate RTL8822C hardware over SDIO.
- Risks/study notes: very thin glue; all substantive behavior lives in `sdio.c` and the common chip tables.
