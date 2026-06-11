# Research: sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/fmh_gpib/fmh_gpib.c`
- Purpose: driver for `fmh_gpib_core` hardware, supporting platform and prototype PCI transports, with multiple interface variants (`fmh_gpib_unaccel`, `fmh_gpib`, `fmh_gpib_pci`, `fmh_gpib_pci_unaccel`).
- Important symbols: standard bus ops mostly delegate to `nec7210_*`; custom pieces are FIFO/DMA accelerated reads/writes, `fmh_gpib_local_parallel_poll_mode()`, `fmh_gpib_serial_poll_response2()`, and interrupt handling in `fmh_gpib_internal_interrupt()`.
- Hardware model: extends the NEC7210 register set with extra status and FIFO registers; platform attach finds devices via `driver_find_device()` and OF compatible `fmhess,fmh_gpib_core`; PCI attach uses placeholder vendor/device IDs and can operate with or without FIFO MMIO support.
- Integration role: combines three transfer strategies. Pure unaccelerated uses generic NEC7210 byte I/O; accelerated platform mode uses DMA via a named slave channel `"rxtx"`; PCI “accelerated” mode here uses FIFO interrupt-driven transfers rather than DMA engine.
- Concurrency/status: IRQ path updates `READ_READY_BN`, `WRITE_READY_BN`, `COMMAND_READY_BN`, `RFD_HOLDOFF_BN`, and `RECEIVED_END_BN`, then wakes `board->wait`; many transfer paths depend on these bits plus FIFO status to drive blocking waits.
- Risks: attach error handling again appears partial for region/map/IRQ acquisition; `fmh_gpib_pci_attach_impl()` stores `board->dev = &pci_device->dev` but only drops the PCI ref on detach, so failures before detach can leak references; prototype PCI IDs are intentionally bogus and need patching for real hardware.
- Study notes: this is the most feature-rich backend in the subset and a good reference for how the core accommodates provider-specific capabilities such as `serial_poll_response2` and local parallel-poll mode.
