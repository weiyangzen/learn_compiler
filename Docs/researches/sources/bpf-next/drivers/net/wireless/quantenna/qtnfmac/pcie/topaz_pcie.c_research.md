# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie.c`
This is the Topaz-specific PCIe backend, with a different BDA/state machine than Pearl: optional bootloader upload, endianness detection, explicit boot states, descriptor setup, IRQ gating via DMA write-done MSI address programming, TX stop/wake IPC, NAPI RX, reclaim tasklet, and suspend/resume EP PM signaling. Key symbols are `qtnf_pre_init_ep()`, `qtnf_post_init_ep()`, `qtnf_pcie_topaz_init_xfer()`, `qtnf_pcie_data_tx()`, `qtnf_topaz_rx_poll()`, and `qtnf_topaz_fw_work_handler()`. It depends on `topaz_pcie_regs.h`, `topaz_pcie_ipc.h`, SHM IPC, and the shared PCIe/core layers; main risks are state-machine sequencing, 32-bit DMA assumptions, TX flow-control correctness, and suspend/resume register handshakes. Study it as a distinct transport, not a small variant of Pearl.
