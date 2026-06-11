# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_pci.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_pci.c`
This is the main Freescale PCI/PCIe host-bridge backend: early quirks, link detection, ATMU outbound/inbound window programming, DMA window setup, mcheck recovery, PME suspend hooks, and SoC-specific bridge probing. Key symbols include `setup_pci_atmu()`, `fsl_add_bridge()`, `mpc83xx_add_bridge()`, `fsl_pci_immrbar_base()`, and `fsl_pci_mcheck_exception()`; the dominant risks are dense SoC/version conditionals and correctness-sensitive address window math.
