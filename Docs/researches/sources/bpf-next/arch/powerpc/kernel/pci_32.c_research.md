# Research: sources/bpf-next/arch/powerpc/kernel/pci_32.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci_32.c`
- Purpose: 32-bit PowerPC PCI initialization and OF-bus-number mapping support layered on top of common PCI code.
- Important symbols/config: globals `isa_io_base`, `pci_dram_offset`, `pcibios_assign_bus_offset`; `pcibios_init()`; OF mapping helpers under `CONFIG_PPC_PCI_OF_BUS_MAP`; syscall `pciconfig_iobase`.
- Dependencies: common PCI infrastructure in `pci-common.c`, OF nodes/properties, memblock for `/proc` device-tree property creation, machine hooks in `ppc_md`.
- Integration role: scans all registered PHBs, optionally renumbers buses, optionally builds an OF-bus-to-kernel-bus map, then runs shared resource survey and machine-specific fixups.
- Risks: OF bus-map logic exists only on selected configs/platforms and depends on already-created PCI devices; `pciconfig_iobase` is pre-domain-era ABI and returns controller-wide physical offsets.
- Study notes: this file is mostly boot-time orchestration and compatibility glue, not core PCI mechanics.
