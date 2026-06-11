# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922de.c

Source group: `group-002908-42156efdf649`
Grouped report: `Docs/researches/groups/group-002908-42156efdf649_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8922de.c`
This is the PCI attachment layer for RTL8922DE and its VS variant. Key configuration is `rtw8922d_pci_info`, which differs from 8922AE in ISR generation, grouped BD addressing, DMA busy masks, TX channel mask, RPP format, and PCI helper versions; the ID table maps `0x892D`/`0x882D` to the VS variant and `0x895D` to the base chip info. Integration is standard `module_pci_driver` wiring into generic PCI probe/remove paths, and the main risk is incorrect transport config for the newer BE-v1 silicon because almost all runtime behavior hangs off this bus descriptor.
