# Research: sources/bpf-next/drivers/firewire/nosy.c

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/nosy.c`
- Purpose: PCI driver for TI PCILynx controllers in snoop mode, exposing captured bus traffic through a `miscdevice` named `nosy`.
- Important symbols/config: `struct pcilynx` owns MMIO registers, DMA PCLs/buffer, client list, and misc device; `struct client` holds a per-open packet ring and `tcode_mask`; `packet_buffer_*()` implement a userspace-facing circular buffer; IRQ flow goes through `irq_handler()`, `packet_irq_handler()`, and `bus_reset_irq_handler()`.
- Dependencies: PCI enablement, coherent DMA allocation, MMIO register programming via constants from `nosy.h`, UAPI controls from `nosy-user.h`, and misc char-device plumbing.
- Integration role: `add_card()` initializes DMA receive programs, forces the link into snoop mode, registers shared IRQ handling, and publishes a userspace access point; `remove_card()` tears the device down and wakes blocked readers.
- Risks/study notes: capture correctness depends on chip-specific register/PCL programming; userspace-visible buffering is lossy by design (`lost_packet_count`); removal detection is signaled indirectly by unlinking the card from `card_list` and waking readers, so reader behavior depends on that lifecycle convention.
