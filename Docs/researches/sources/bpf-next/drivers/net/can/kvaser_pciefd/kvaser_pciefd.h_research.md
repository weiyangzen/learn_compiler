# Research: sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd.h

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd.h`
- Purpose: shared header for the Kvaser PCIe FD driver, defining common limits, device/channel structs, driver-data hooks, and devlink registration APIs.
- Important symbols/configuration: constants cap channels/DMA buffers/TX count; `struct kvaser_pciefd_address_offset` and `struct kvaser_pciefd_irq_mask` abstract board-specific register/IRQ layout; `struct kvaser_pciefd_dev_ops` allows per-device DMA map programming; `struct kvaser_pciefd_can` extends `can_priv` with devlink port, MMIO state, completion objects, BEC polling timer, and TX command/ack tracking.
- Dependencies: Linux CAN core, PCI, completions, timers, spinlocks, and `net/devlink.h`.
- Integration role: defines the contract expected by `kvaser_pciefd_core.o` and `kvaser_pciefd_devlink.o`; the top-level `struct kvaser_pciefd` owns PCI/MMIO/DMA/global clock information and an array of per-channel `kvaser_pciefd_can`.
- Risks: state split between global device and per-channel objects implies synchronization requirements not shown here; the presence of command sequencing, `ack_idx`, flush/start completions, and periodic BEC polling indicates asynchronous firmware/device interactions that are likely easy to race.
- Study notes: without the `.c` files, this header is mainly valuable for understanding object layout and the devlink/channel model.
