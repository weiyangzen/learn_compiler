# Research: sources/bpf-next/drivers/pci/switch/switchtec.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/switch/switchtec.c`
- Purpose: management driver for Microsemi/Microchip Switchtec PCIe switches, exposing a character device, sysfs metadata, MRPC command transport, flash/event ioctls, and interrupt-driven event handling.
- Important symbols:
  - Module params: `max_devices`, `use_dma_mrpc`, `nirqs`.
  - `struct switchtec_user`: per-open-file command state, completion queueing, payload buffer, event counter snapshot.
  - MRPC path: `mrpc_queue_cmd()`, `mrpc_cmd_submit()`, `mrpc_complete_cmd()`, `mrpc_timeout_work()`, `mrpc_error_complete_cmd()`. Commands are serialized via `stdev->mrpc_mutex` and `mrpc_queue`.
  - Sysfs attrs expose firmware/device metadata and partition info, with generation-dependent register layouts.
  - IOCTL handlers: flash info/part info, event summary/control, PFF<->port mapping.
  - Interrupts: `switchtec_event_isr()` for events/MRPC completion; optional `switchtec_dma_mrpc_isr()` when DMA MRPC is enabled.
  - Probe/remove: `switchtec_pci_probe()`, `switchtec_pci_remove()`, large PCI ID table covering Gen3/4/5 devices and EFAR PCI100X variants.
- Dependencies: `linux/switchtec.h` / `switchtec_ioctl.h`, PCI core, DMA-coherent memory, char-device core, MMIO register layout structs, MSI/MSI-X/virtual IRQ vectors, and optional NTB module autoloading for bridge-class devices.
- Integration role: userspace control plane for switch firmware and partition/event management, not normal endpoint function I/O.
- Risks:
  - MRPC queueing is single-flight per device; misuse or firmware stalls depend on timeout/error recovery.
  - MMIO layout is generation-sensitive; unsupported generations return `-EOPNOTSUPP`.
  - Event masking/clearing rewrites device registers and assumes index bounds derived from runtime-discovered partition/PFF counts.
  - Removal path must wake blocked readers/writers and invalidate hardware access; `alive` plus queue cleanup is central.
- Study notes: start with lifecycle (`stdev_create` -> `switchtec_init_pci` -> ISR setup -> char device add), then read MRPC state machine, then ioctls/events.
