# Research: sources/bpf-next/drivers/firewire/ohci.c

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/ohci.c`
- Purpose: main PCI OHCI IEEE1394 host controller driver, implementing the `fw_card_driver` backend for async request/response traffic, bus-reset/self-ID handling, config ROM management, physical DMA gating, and isochronous TX/RX contexts.
- Important symbols/config: `struct fw_ohci` is the core per-controller state; DMA machinery is split into `ar_context` (async receive), generic `context` descriptor queues, `at_context` (async transmit), and `iso_context`; runtime knobs include module params `quirks` and `remote_dma`; quirk handling is centralized in `ohci_quirks[]` plus x86-specific detection for `QUIRK_REBOOT_BY_CYCLE_TIMER_READ`.
- Dependencies: FireWire core (`core.h`, `fw_card_*`, `fw_core_handle_*`), OHCI register/helper definitions from `ohci.h`, 2024 packet/PHY helper headers, PCI/MSI/PM runtime, DMA mapping, workqueues, threaded IRQs, and tracing (`trace/events/firewire*.h`).
- Integration role: `pci_probe()` allocates the controller, discovers supported async/iso contexts, installs IRQs, and registers with the FireWire core; `ohci_enable()` programs hardware and kicks off a bus reset; the `fw_card_driver` vtable exposes request/response send paths, CSR access, config-ROM updates, physical DMA enablement, and ISO context operations to upper layers.
- Risks/study notes: this file is concurrency-dense, mixing hard IRQ, threaded IRQ, workqueues, spinlocks, and a PHY mutex; self-ID handling intentionally stops and flushes AT contexts across resets; config ROM updates rely on bus-reset-time atomic hardware behavior plus a software workaround for endian issues; cycle-timer handling is full of hardware-specific defensive logic; `param_remote_dma` deliberately opens physical DMA access and should be treated as a high-risk debug feature.
