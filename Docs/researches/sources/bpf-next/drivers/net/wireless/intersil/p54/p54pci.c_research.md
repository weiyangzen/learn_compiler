# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54pci.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54pci.c`
Purpose: PCI front-end for Prism54 softmac devices. Important symbols: PCI ID table, firmware upload/reset sequence (`p54p_upload_firmware()`), descriptor-ring management (`p54p_refill_rx_ring()`, `p54p_check_rx_ring()`, `p54p_check_tx_ring()`), IRQ/tasklet handling, transport TX (`p54p_tx()`), and driver probe/remove/PM entrypoints. Integration role: binds PCI resources and DMA rings to the common `p54_common` core, performs async firmware request/read-EEPROM/register flow, and converts device interrupts into shared RX/TX completion handling. Risks/study notes: legacy hand-rolled ring logic is sensitive to DMA sync/unmap correctness and firmware boot ordering; probe uses `request_firmware_nowait()`, so teardown races are managed through completions and `pci_dev_get/put`.
