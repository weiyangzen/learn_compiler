# Research: sources/bpf-next/drivers/pci/controller/pci-aardvark.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-aardvark.c`
- Purpose: Full Marvell Armada 3700 Aardvark host-controller driver with custom PIO config transactions, emulated root bridge config space, outbound window setup, MSI/INTx/PME IRQ domains, PHY/reset handling, and remove path.
- Important symbols: `advk_pcie_setup_hw()` programs controller mode, MSI, default outbound behavior, and interrupts; `advk_pcie_rd_conf()` / `advk_pcie_wr_conf()` issue config TLPs through PIO registers and handle retry/UR/CA/RRS completion semantics; `advk_sw_pci_bridge_init()` sets up `pci_bridge_emul`; IRQ domains split into legacy INTx, MSI inner domain, and root-port domain for PME/AER.
- Dependencies: Uses `pci-bridge-emul`, generic MSI parent domains, PHY, GPIO reset, OF PCI windows, and controller-specific MMIO register layout.
- Integration role: Self-contained host controller that emulates missing Type 1 bridge semantics in software while exposing a Linux PCI root bus.
- Risks: PIO engine is fragile when link is down or a prior transfer is still running; code explicitly guards against controller lockups and external aborts. Window configuration requires power-of-two/aligned splits and errors out on leftover ranges. Root-port config is partly emulated, so capability behavior comes from both hardware and software.
- Study notes: The file’s core design is “real endpoint config via PIO, root bridge config via emulation.” Trace reads/writes separately for root bus vs downstream bus. The RRS handling in `advk_pcie_check_pio_status()` is a notable PCIe-spec compliance detail.
