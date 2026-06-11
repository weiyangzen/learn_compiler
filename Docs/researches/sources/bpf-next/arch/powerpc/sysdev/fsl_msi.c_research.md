# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_msi.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_msi.c`
Implements Freescale MSI support across MPIC/IPIC/VMPIC variants: irqdomain mapping, bitmap allocation, per-MSIR cascade handlers, message composition, and PCI hose hook installation. Important symbols are `fsl_setup_msi_irqs()`, `fsl_teardown_msi_irqs()`, `fsl_msi_cascade()`, and `fsl_of_msi_probe()`; risks include global multi-controller state, erratum-specific endian handling, and delicate cleanup across IRQs, mappings, and bitmaps.
