# Research: sources/bpf-next/drivers/gpib/cec/cec_gpib.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/cec/cec_gpib.c`
- Purpose: PCI GPIB driver for CEC boards, exposing a `gpib_interface` named `cec_pci` and wiring it into the common GPIB core plus Linux PCI registration.
- Important symbols: `cec_pci_interface` is mostly a thin wrapper over `nec7210_*`; `cec_interrupt()` delegates to `nec7210_interrupt()` under `board->spinlock`; `cec_init()` resets the controller, programs `AUXMR` with `ICR | 8` for an 8 MHz input clock, then brings the board online.
- Device/config selection: hard-coded IDs `CEC_VENDOR_ID 0x12fc`, `CEC_DEV_ID 0x5cec`, `CEC_SUBID 0x9050`; `cec_pci_attach()` uses `gpib_pci_get_device()` plus subsystem-device filtering, then BAR1 for PLX9050 registers and BAR3 for NEC7210 I/O base.
- Integration role: depends on the common core for `gpib_register_driver()`, pseudo IRQ support, and board lifecycle; depends on `nec7210` helpers for nearly all bus semantics; registers a `pci_driver` only to make device IDs visible to PCI core, with probe doing no attach itself.
- Risks: attach error paths leak state in several places visible here (`pci_enable_device`, `pci_request_regions`, IRQ request, pseudo IRQ request`); `cec_generic_attach()` allocates private state but has no local unwind on later failure; `cec_pci_probe()` is a stub, so actual device binding is deferred entirely to the GPIB core’s ioctl-driven attach path.
- Study notes: this is a good example of the repository’s “board-specific transport + generic chip engine” pattern; compare with other `nec7210`-based drivers to see what board-specific work remains after the wrappers.
