# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/usb.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/usb.c`
Purpose: USB transport driver for MT7925U covering device IDs, probe, MCU send/init, reset, and USB PM suspend/resume.

Important symbols/configuration: USB IDs for MediaTek and Netgear variants; `mt7925u_mcu_send_message()` chooses in-band vs firmware-download endpoints, prepends USB/SDIO header, pads to 4-byte boundary, and submits bulk transfer. Probe installs USB-specific `mt76_driver_ops`/`mt792x_hif_ops`, allocates MCU/data queues, powers on firmware, and sets `hw->max_tx_fragments` from USB SG support.

Dependencies/integration: depends on shared USB helpers in `mt792x_usb.c`, generic registration via `mt7925_register_device()`, shared RX/TX handlers, and common PM/reset callbacks.

Risks/study notes: resume has SER/suspend-marker logic that may trigger DMA reinit; USB reset path is more self-contained than PCI because it fully stops RX/TX URBs and reboots WFSYS. `disable_hub_initiated_lpm = 1` signals transport sensitivity.
