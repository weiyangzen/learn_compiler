# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814ae.c

Source group: `group-002885-da1070ac1a75`
Grouped report: `Docs/researches/groups/group-002885-da1070ac1a75_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814ae.c`
- Purpose: PCI transport wrapper for RTL8814A.
- Important symbols: `rtw_8814ae_id_table[]` matches Realtek PCI device `0x8813` and stores `&rtw8814a_hw_spec` in `driver_data`; `rtw_8814ae_driver` binds generic PCI callbacks `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, and `rtw_pm_ops`.
- Dependencies: Linux PCI/module APIs plus local `pci.h` and `rtw8814a.h`.
- Integration role: minimal glue layer that hands transport-specific enumeration to the shared `rtw88` PCI core while selecting the 8814A chip descriptor.
- Risks: only one PCI ID is listed in the visible code; unsupported subsystems/devices need table expansion, not logic changes.
- Study notes: there is no chip logic here; the substantive behavior lives in `rtw8814a_hw_spec` and generic PCI helpers.
