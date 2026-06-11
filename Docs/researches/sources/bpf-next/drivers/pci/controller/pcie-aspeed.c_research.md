# Research: sources/bpf-next/drivers/pci/controller/pcie-aspeed.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-aspeed.c`
- Purpose: Aspeed PCIe root-complex driver for AST2600 and AST2700, including host setup, manual config-TLP generation, INTx/MSI interrupt domains, and per-port DT parsing.
- Important symbols: `struct aspeed_pcie` is the host state; `struct aspeed_pcie_port` tracks child ports with clock/PHY/PERST resources; `struct aspeed_pcie_rc_platform` selects SoC-specific setup hooks, register offsets, range mapping, and fixed MSI address.
- Config access: AST2600 uses descriptor-driven H2X TX/RX transactions via `aspeed_ast2600_conf()`, while AST2700 splits root-port CFGI access from downstream CFGE access. Root-bus slot constraints are hard-coded (`PCI_SLOT(devfn) != 8` for AST2600, `devfn != 0` for AST2700).
- IRQ/MSI: `aspeed_pcie_init_irq_domain()` creates a linear INTx domain and an MSI parent domain. `aspeed_pcie_intr_handler()` demuxes INTx plus two 32-bit MSI banks; AST2700 uses `clear_msi_twice` as an explicit hardware workaround.
- Bring-up: platform `setup()` programs AHBC/SCU/syscon state, resets H2X, enables bridge paths, and selects the right `pci_ops`; `aspeed_pcie_parse_dt()` walks child `device_type = "pci"` nodes, gets per-port clock/PHY/reset, asserts/deasserts PERST, and initializes the port.
- Integration: `aspeed_pcie_map_ranges()` maps the first MEM window from `host->windows`; probe wires MMIO, resets, platform setup, DT child ports, IRQ domains, shared IRQ, then calls `pci_host_probe()`.
- Risks/study notes: INTx ack writes the enable register, so its semantics are hardware-specific and easy to misread during review. The config engines are timeout-heavy and return synthesized PCI error responses on failure. Error unwind after partial per-port initialization is thin in this file, so resource lifetime relies heavily on devm and reset state left by the hardware.
