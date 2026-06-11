# Research: sources/bpf-next/drivers/pci/controller/pci-ftpci100.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-ftpci100.c`
- Purpose: Faraday FTPC100 host bridge driver handling legacy config-space accesses, DMA-range programming, optional cascaded INTx domain, clock setup, and root-bus scan.
- Important symbols: `faraday_res_to_memcfg()` converts resource size/base into controller encoding for memory windows; `faraday_raw_pci_read_config()` / write issue CONFIG1 cycles through `FTPCI_CONFIG` and `FTPCI_DATA`; IRQ support uses `FARADAY_PCI_CTRL2` status/mask bits and an irqdomain when `variant->cascaded_irq` is true.
- Dependencies: Uses host-bridge resource lists (`windows`, `dma_ranges`), OF interrupt-controller child node, clocks `PCLK` and `PCICLK`, and standard PCI scan helpers.
- Integration role: Legacy non-ECAM host driver that programs bridge-side address decode from DT resources, then scans/assigns/adds devices manually.
- Risks: Resource sizes must map exactly to a small fixed encoding set; extra DMA ranges beyond three are ignored; config accesses do not appear to reject nonexistent slots explicitly; cascaded IRQ setup depends on child interrupt-controller DT node presence.
- Study notes: Compare bridge window configuration vs DMA-range configuration: both use the same encoding helper but write different registers. Probe also opportunistically upgrades the PCI bus clock to 66 MHz if capability and clock allow.
