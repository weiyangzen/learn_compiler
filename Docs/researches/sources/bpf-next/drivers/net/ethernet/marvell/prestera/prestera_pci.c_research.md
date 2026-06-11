# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_pci.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_pci.c`
- Purpose: PCI transport driver that loads firmware, maps BARs, manages firmware command/event queues, handles IRQs, and instantiates the generic Prestera device.
- Important symbols/config: supported firmware versions `4.1` with fallback to `4.0`; firmware paths differ for some ARM64-targeted device IDs; firmware loader registers and runtime queue registers are described via `struct prestera_ldr_regs` / `struct prestera_fw_regs`; MSI is used with a single IRQ vector.
- Dependencies: PCI core, firmware loader, I/O polling, circular buffer helpers, and the generic Prestera device API from `prestera.h`.
- Integration role: lowest visible platform layer. `prestera_pci_probe()` sets up MMIO, loads/starts firmware, configures command/event queues, requests IRQ, then calls `prestera_device_register(&fw->dev)`. Firmware callbacks feed into higher-layer `recv_msg` / `recv_pkt`.
- Risks: firmware/driver compatibility is version-gated and hard-coded; queue operations assume power-of-two ring sizes for `CIRC_*`; event work disables FW event delivery while draining queues; loader send path writes 32-bit chunks from a byte buffer with type-punning/alignment assumptions.
- Study notes: BAR usage is device-specific: some devices split BAR2 for firmware and PP registers, others use BAR4 for PP. `prestera_fw_cmd_send()` serializes per queue with mutexes and uses an in-band request/reply mailbox rather than DMA descriptors.
