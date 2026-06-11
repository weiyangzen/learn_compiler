# Research: sources/bpf-next/drivers/net/ethernet/8390/ne2k-pci.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/ne2k-pci.c`
- Purpose: PCI NE2000-clone driver layered on the 8390 core, with chipset-specific I/O width quirks and optional full-duplex programming.
- Important symbols/config: module params `ne2k_msg_enable`, `options[]`, `full_duplex[]`; PCI ID table `ne2k_pci_tbl`; clone metadata `pci_clone_list[]`; flags stored in `ei_status.ne2k_flags` such as `ONLY_16BIT_IO`, `ONLY_32BIT_IO`, `FORCE_FDX`, `REALTEK_FDX`, `HOLTEK_FDX`, `STOP_PG_0x60`.
- Dependencies: PCI subsystem, ethtool, port I/O, and 8390 core APIs (`alloc_ei_netdev()`, `NS8390_init()`, `ei_interrupt`, `ei_open/close`, `ei_*` netdev ops). Uses 16-bit or 32-bit remote-DMA data paths depending on clone flags.
- Integration role: `module_pci_driver(ne2k_driver)` registers the driver; `ne2k_pci_init_one()` enables the device, validates BAR0 as I/O space, reads SAPROM, configures `ei_status`, and registers the netdev.
- Risks: also relies on global `ei_status`, so chipset flags and private pointer storage are not obviously per-device-safe. Timing loops for reset/RDC are short and hardware-specific. Full-duplex setup is clone-specific “magic sequence” programming with limited validation.
- Study notes: unlike ISA `ne.c`, this assumes at least 16-bit access, opportunistically uses 32-bit `inl/outsl/insl`, and exposes message-level tuning through ethtool.
