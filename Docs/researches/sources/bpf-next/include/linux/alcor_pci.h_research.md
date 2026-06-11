# Research: sources/bpf-next/include/linux/alcor_pci.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/alcor_pci.h`
- Purpose: hardware register map, constants, and helper declarations for Alcor Micro PCI card-reader controllers.
- Important symbols/configuration: device IDs, clock/range limits, a large register/bitfield map for SD and MemoryStick engines, PCIe capability offsets, and driver-private structs `alcor_dev_cfg` / `alcor_pci_priv`; read/write helpers abstract MMIO access including big-endian variants.
- Dependencies/integration: depends on PCI, device core, MMIO, and controller-specific implementation elsewhere.
- Risks: many register definitions are reverse-engineered per comments, including partially unknown functionality; AU6601/AU6621 DMA engines differ materially, so shared code must branch carefully.
- Study notes: this header is effectively the hardware programming manual embedded in C macros; the timeout, clock, and interrupt fields are the highest-value areas to study first.
