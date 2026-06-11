# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922ae.c

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922ae.c`
This is the PCI bus binding for RTL8922AE and RTL8922AE-VS. Important symbols are `rtw8922a_pci_info` (BE-generation PCI DMA/interrupt config), an SSID quirk table enabling `RTW89_QUIRK_THERMAL_PROT_120C` for one Realtek/Dell subsystem ID, and two driver-info structs selecting base vs variant firmware requirements. Integration is through `rtw89_pci_probe` and the device ID table (`0x8922`, `0x892B`); primary risk is variant misrouting, since PCI IDs decide both firmware floor and behavior flags.
