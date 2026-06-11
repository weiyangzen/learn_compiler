# Research: sources/bpf-next/arch/sparc/kernel/pci_common.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_common.c`
- Purpose: shared SPARC PCI host-bridge support for config-space access, OF property extraction, resource window registration, and generic PCI error scanning.
- Important symbols: `config_out_of_range()` gates bus access by `pci_first_busno/pci_last_busno`; `sun4u_config_mkaddr()` builds MMIO config-space addresses using `config_space_reg_bits`; `sun4u_*` and `sun4v_*` implement `struct pci_ops`; `pci_determine_mem_io_space()` parses OF `ranges`; `pci_get_pbm_props()` reads `bus-range` and `ino-bitmap`.
- Dependencies/config: relies on `struct pci_pbm_info` from `pci_impl.h`, OF properties (`ranges`, `bus-range`, `virtual-dma`, `ino-bitmap`), low-level config accessors `pci_config_read/write*`, and sun4v hypervisor helpers from `pci_sun4v.h`.
- Integration role: foundational utility layer used by controller-specific drivers (`fire`, `psycho`, `sabre`, `schizo`, `sun4v`) to populate PBM state and attach correct `pci_ops`.
- Risks: sun4u host-bridge config accesses have chipset-specific size quirks and recursive split reads/writes; misaligned accesses only log and return success; missing OF `ranges` or missing IO/MEM windows hard-stop via `prom_halt()`.
- Study notes: the `type` field decoded from `ranges` drives config/io/mem/mem64 window setup; `mem64_space` is trimmed to avoid overlap with `mem_space`; error scanners recurse buses and clear device status bits after logging.
