# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851be.c

Source group: `group-002901-a46e95381aea`
Grouped report: `Docs/researches/groups/group-002901-a46e95381aea_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851be.c`
- Purpose: PCI transport glue for the RTL8851BE variant; it binds generic `rtw89` PCI code to 8851B chip info and a Realtek PCI device ID.
- Important configuration: `rtw8851b_pci_info` defines AX-generation PCI DMA/ring/tag/burst settings, interrupt helpers, register addresses/bitmasks, channel mask selection, and callback hooks such as `rtw89_pci_probe`, `rtw89_pci_enable_intr`, `rtw89_pci_parse_rpp`.
- Important symbols: `rtw89_8851be_info`, `rtw89_8851be_id_table`, `rtw89_8851be_driver`.
- Dependencies: Linux PCI/module APIs plus internal `pci.h`, `reg.h`, and `rtw8851b.h`; relies on external `rtw8851b_chip_info`, `rtw89_pm_ops`, and `rtw89_pci_err_handler`.
- Integration role: publishes the module-facing `pci_driver`, associates vendor/device `0xb851` with `rtw89_8851be_info`, and passes chip/bus metadata via `driver_data`.
- Risks: correctness is highly table-driven; wrong ring mode, register offsets, DMA busy masks, or TX channel masks would break bring-up in ways that are hard to diagnose from this file alone.
- Study notes: this file contains no chip algorithms, only bus binding. For behavior, follow `rtw8851b_chip_info` and generic PCI helpers.
