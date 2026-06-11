# Research: sources/bpf-next/drivers/net/can/peak_canfd/peak_pciefd_main.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/peak_canfd/peak_pciefd_main.c`
Purpose: PCIe transport for PEAK PCAN-PCIe/M.2 FD boards, covering PCI probe/remove, BAR0 register definitions, DMA buffer/page management, per-channel setup, IRQ handling, and transport callbacks plugged into the shared uCAN layer. Important symbols are the system/CAN register maps, DMA/page structs, `pciefd_can_setup_{rx,tx}_dma()`, `pciefd_irq_handler()`, transport callback implementations (`pciefd_pre_cmd`, `pciefd_alloc_tx_msg`, etc.), `pciefd_can_probe()`, and `peak_pciefd_probe()`; dependencies include coherent DMA, PCI, and the generic `peak_canfd_*` APIs. Integration role: discovers board channel count from subsystem ID, creates one candev per channel, and maps the firmware DMA/command protocol onto the generic PEAK logic. Risks: firmware-version-dependent DMA mask workaround, shared 64-bit command-port locking, link-record/page-based Tx ring handling, and shared IRQ/tag synchronization are all transport-sensitive. Study note: understand the Rx DMA header (`irq_status`, timestamps, message list) and Tx page/link scheme before debugging data-path issues.
