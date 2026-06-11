# Research: sources/bpf-next/drivers/scsi/isci/host.h

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/host.h`
- Purpose: public/private controller header for `isci`, defining the main `struct isci_host`, controller states, power-control and port-agent support structs, tag macros, wait helpers, controller/IO APIs, and PCI/controller utility inlines.
- Important symbols/configuration: `struct isci_host` aggregates controller state machine, timers, OEM/user parameters, hardware tables, DMA addresses, PHY/port arrays, libsas host embedding, IRQ/tasklet/waitqueue/lock state, and request/device tables; `enum sci_controller_states` defines lifecycle from `SCIC_INITIAL` through `SCIC_FAILED`; tag helpers `ISCI_TAG`, `ISCI_TAG_SEQ`, `ISCI_TAG_TCI` define the hardware/software IO tag format.
- Dependencies: includes libsas headers and local headers for devices, PHYs, remote-node tables, unsolicited frame handling, registers, and option ROM parsing. Many declarations are consumed by `host.c`, `init.c`, `phy.c`, and likely other driver units not shown.
- Integration role: central type contract across the whole `isci` subtree. Anything manipulating controller, PHY, or device state depends on this file’s struct layouts and helper declarations.
- Risks: `device_table` and `reqs` are fixed-size arrays keyed by hardware indices, so bounds and lifecycle discipline matter; `invalid_phy_mask` is a `u8` with a comment suggesting future bitops conversion, hinting at legacy/non-atomic handling; several helpers assume stable pointer topology, e.g. `dev_to_ihost()`, `idev_to_ihost()`.
- Study notes: use this file as the map of subsystem ownership. The most useful anchors are `struct isci_host`, `struct sci_power_control`, `struct sci_port_configuration_agent`, and the inline node-count/tag macros.
