# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822be.c

Source group: `group-002887-bb2c40123ba0`
Grouped report: `Docs/researches/groups/group-002887-bb2c40123ba0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822be.c`
- Purpose: PCI transport binding for RTL8822BE.
- Important symbols/configuration: `rtw_8822be_id_table` matches Realtek PCI device `0xB822`; `.driver_data` stores `&rtw8822b_hw_spec`. `rtw_8822be_driver` wires generic PCI callbacks: `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, `rtw_pm_ops`, and `rtw_pci_err_handler`.
- Dependencies: Linux PCI/module APIs, local `pci.h`, and the shared 8822B chip description in `rtw8822b.h`.
- Integration role: this file does not implement device logic; it hands transport discovery and lifecycle to the common rtw88 PCI layer while selecting the 8822B hardware spec.
- Risks and study notes: behavior depends almost entirely on generic PCI code and `rtw8822b_hw_spec`. There are no local quirks or per-subdevice exceptions, so any PCIe-specific oddities must be handled outside this wrapper.
