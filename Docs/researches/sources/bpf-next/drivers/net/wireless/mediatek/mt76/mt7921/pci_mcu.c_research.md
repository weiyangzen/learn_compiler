# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mcu.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mcu.c`
- Purpose: PCIe MCU transport implementation: driver-own handshake, MCU message enqueue, and MCU ops registration/firmware init.
- Important symbols: `mt7921e_driver_own()`, `mt7921_mcu_send_message()`, `mt7921e_mcu_init()`.
- Dependencies: L1 remap helpers, mt76 connac2 MCU framing, PCI MCU queues (`WM`, `FWDL`), and `mt7921_mcu_parse_response()`.
- Integration role: thin transport bridge between common MCU protocol logic and PCIe TX rings.
- Risks: driver-own timeout is a hard failure gate; queue selection for `FW_SCATTER` is command-specific; firmware-download queue cleanup is mandatory after init.
- Study notes: this file is small but critical: it defines how all higher-level MCU requests physically reach firmware on PCIe.
