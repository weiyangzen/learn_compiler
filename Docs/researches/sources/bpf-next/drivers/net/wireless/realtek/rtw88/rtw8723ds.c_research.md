# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723ds.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723ds.c`
Purpose: SDIO bus glue for RTL8723DS variants.

Important symbols/configuration:
- `rtw_8723ds_id_table[]` includes 1-antenna and 2-antenna SDIO IDs, both using `&rtw8723d_hw_spec`.
- Driver uses common SDIO probe/remove/shutdown/PM hooks.

Dependencies:
- Linux SDIO subsystem.
- `rtw8723d_hw_spec` and common `sdio.h`.

Integration role:
- Connects SDIO-enumerated 8723DS hardware to the generic 8723D chip implementation.

Risks:
- Both antenna variants share the same chip spec here; differentiation must come from efuse/runtime data, not the ID table.

Study notes:
- Another example where bus-facing product naming is narrower than the shared chip logic underneath.
