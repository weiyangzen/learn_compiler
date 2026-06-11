# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821ce.c

Source group: `group-002886-6967b9853116`
Grouped report: `Docs/researches/groups/group-002886-6967b9853116_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8821ce.c`
Purpose: PCIe transport binding for the RTW8821C family.

Important symbols/configuration:
- `rtw_8821ce_id_table` matches Realtek PCI IDs `0xB821` and `0xC821`.
- `driver_data` stores `&rtw8821c_hw_spec` cast to `kernel_ulong_t`.
- `rtw_8821ce_driver` hooks generic rtw88 PCI ops:
  - `.probe = rtw_pci_probe`
  - `.remove = rtw_pci_remove`
  - `.driver.pm = &rtw_pm_ops`
  - `.shutdown = rtw_pci_shutdown`
  - `.err_handler = &rtw_pci_err_handler`

Dependencies:
- Includes Linux PCI/module headers plus local `pci.h` and `rtw8821c.h`.
- Relies on the shared PCI transport layer and the shared 8821C hardware-spec object.

Integration role:
- Minimal glue layer registering the 8821C hardware description with the PCI transport backend.
- `module_pci_driver(...)` makes this a standalone kernel module entrypoint for PCI enumeration.

Risks:
- All device identity routing hinges on correct PCI IDs and `driver_data`.
- No local validation: any transport/hardware mismatch would surface deeper in shared probe logic.

Study notes:
- This file is intentionally small; the real behavior is in `rtw8821c_hw_spec` and common PCI helpers.
- Compare with the SDIO/USB siblings to see the transport split pattern.
