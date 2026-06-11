# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822ce.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822ce.c`
- Purpose: minimal PCI module wrapper for RTL8822CE devices.
- Important symbols: `rtw_8822ce_id_table` maps PCI IDs `0xC822` and `0xC82F` to `&rtw8822c_hw_spec`; `rtw_8822ce_driver` binds core PCI hooks `rtw_pci_probe/remove/shutdown` and PM/error handlers.
- Dependencies: Linux PCI/module APIs plus shared rtw88 PCI core in `pci.h` and chip definition in `rtw8822c.h`.
- Integration role: transports generic RTL8822C core logic onto PCIe by supplying bus IDs and the hardware-spec pointer via `driver_data`.
- Risks/study notes: no local device quirks; any transport/chip mismatch must be handled by shared PCI core or `rtw8822c_hw_spec`.
