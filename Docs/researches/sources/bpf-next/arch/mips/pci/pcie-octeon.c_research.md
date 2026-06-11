# Research: sources/bpf-next/arch/mips/pci/pcie-octeon.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pcie-octeon.c`
Purpose: Cavium Octeon PCIe root-complex implementation for both NPEI/gen1 and PEM/SLI gen2 families, plus Linux-facing config ops/controllers. Key symbols: `union cvmx_pcie_address`, indirect CSR config accessors `cvmx_pcie_cfgx_read/write()`, address builders, RC init pipelines `__cvmx_pcie_rc_initialize_*`, Linux config ops `octeon_pcie*_read/write_config`, per-port controllers/resources, and `octeon_pcie_setup()`. Dependencies: large Cavium CSR surface, board/errata helpers, shared Octeon interrupt routing and DMA init, and generic `register_pci_controller()`. Integration role: brings PCIe ports out of reset, trains links, configures BAR1/BAR2 apertures and mem subindices, works around many chip errata, then exposes up to two root controllers plus a dummy bus-0 controller for broken IDT bridges. Risks/study notes: this file is highly errata-driven and fragile; it has model-specific retries, bus-number workarounds, SRIO coexistence handling, and hardware-specific assumptions that make maintenance risky without silicon documentation.
