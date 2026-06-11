# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852ae.c

Source group: `group-002903-7e726c574696`
Grouped report: `Docs/researches/groups/group-002903-7e726c574696_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852ae.c`
- Purpose: PCI transport binding for RTL8852A, wiring generic `rtw89` PCI code to 8852A-specific chip info.
- Important symbols/configuration: `rtw8852a_pci_info` encodes DMA/ring/tag/burst/register behavior; `rtw89_8852ae_info` binds `.chip = &rtw8852a_chip_info`; `rtw89_8852ae_id_table` matches device IDs `0x8852` and `0xa85a`.
- Dependencies: Linux PCI/module APIs plus `pci.h`, `reg.h`, and `rtw8852a.h`; runtime behavior is delegated to shared functions such as `rtw89_pci_probe`, `rtw89_pci_remove`, and `rtw89_pm_ops`.
- Integration role: this is the module entrypoint that makes the common 8852A chip implementation reachable on PCIe hardware.
- Risks: transport parameters are hard-coded and register-sensitive; incorrect burst/tag/ring settings would break DMA or interrupt behavior. No variant or quirk hooks are supplied here.
- Study notes: start with `rtw8852a_pci_info` to understand the bus contract, then follow `.driver_data` into `rtw89_8852ae_info`.
