# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852be.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852be.c`
- Purpose: PCI transport wrapper for RTL8852BE, wiring generic `rtw89` PCI code to `rtw8852b_chip_info`.
- Important symbols/configuration: `rtw8852b_pci_info` fills PCI DMA/ring/tag/burst policy, register addresses, interrupt handlers, and helper callbacks; `rtw89_8852be_info` selects `.chip = &rtw8852b_chip_info`; PCI IDs are `0xb852` and `0xb85b`.
- Dependencies: Linux PCI/module APIs plus `pci.h`, `reg.h`, `rtw8852b.h`; it relies on shared helpers like `rtw89_pci_probe`, `rtw89_pci_enable_intr`, `rtw89_pci_err_handler`.
- Integration role: bus-specific entrypoint module. It does not implement chip behavior itself; it supplies bus metadata and hands off to common PCI/core code.
- Risks: configuration is mostly hard-coded and static. `ssid_quirks = NULL` means no board-specific exceptions in this visible wrapper. Wrong DMA mask/tag/burst settings would affect runtime stability globally for this device family.
- Study notes: compare this file to `rtw8852bte.c` to isolate what changed for the BT variant; most of the structure is shared boilerplate.
