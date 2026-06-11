# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723de.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723de.c`
Purpose: PCIe bus glue for RTL8723DE.

Important symbols/configuration:
- `rtw_8723de_id_table[]` binds PCI ID `0xD723` to `&rtw8723d_hw_spec`.
- `rtw_8723de_driver` uses common PCI hooks: `rtw_pci_probe`, `rtw_pci_remove`, `rtw_pci_shutdown`, `rtw_pci_err_handler`, and `rtw_pm_ops`.

Dependencies:
- Linux PCI subsystem and `pci.h`.
- `rtw8723d_hw_spec`.

Integration role:
- Registers the PCI driver that instantiates the shared 8723D chip implementation for PCIe devices.

Risks:
- Very thin wrapper; correctness rests on matching the right PCI ID to the right chip spec.

Study notes:
- This is bus registration only; all real hardware behavior lives in common PCI code and `rtw8723d.c`.
