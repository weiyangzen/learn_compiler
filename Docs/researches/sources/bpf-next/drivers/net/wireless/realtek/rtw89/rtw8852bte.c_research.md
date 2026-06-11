# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bte.c

Source group: `group-002905-a6ff3f0af1b2`
Grouped report: `Docs/researches/groups/group-002905-a6ff3f0af1b2_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852bte.c`
- Purpose: PCI transport wrapper for the RTL8852BT/“8852BE-VT” variant, reusing generic PCI operations but selecting `rtw8852bt_chip_info`.
- Important symbols/configuration: `rtw8852bt_pci_ssid_quirks` adds one HP subsystem quirk (`103C:88E9`) enabling `RTW89_QUIRK_THERMAL_PROT_110C`; `rtw8852bt_pci_info` is almost identical in shape to the 8852BE PCI info; `rtw89_8852bte_info` points at `rtw8852bt_chip_info`; PCI ID table contains `0xb520`.
- Dependencies: Linux PCI/module APIs plus `pci.h`, `reg.h`, `rtw8852bt.h`, and shared `rtw89_pci_*` helpers.
- Integration role: module-level binding layer for the BT silicon variant over PCIe.
- Risks: quirk handling is narrowly scoped to one subsystem entry; all other devices get the generic configuration path. Like `rtw8852be.c`, this file trusts static transport settings entirely.
- Study notes: diff against `rtw8852be.c` to isolate variant-specific transport differences; the main semantic delta here is chip selection plus the SSID quirk table.
