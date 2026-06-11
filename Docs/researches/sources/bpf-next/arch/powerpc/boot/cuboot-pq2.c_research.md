# Research: sources/bpf-next/arch/powerpc/boot/cuboot-pq2.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot-pq2.c`
Purpose: old U-Boot wrapper for PowerQUICC II with extra localbus/PCI hardware reconciliation. Key symbols: `update_cs_ranges()`, `fixup_pci()`, `pq2_platform_fixups()`, `cs_ranges_buf`, `pci_ranges_buf`. Dependencies: big-/little-endian MMIO from `io.h`, Freescale IMMR discovery from `fsl-soc.h`, DT translation helpers, `ppcboot.h`. Role: beyond normal RAM/MAC/clock fixups, it rewrites localbus chip-select registers from DT `ranges` and repairs PCI host bridge setup to match DT when old firmware did not. Risks/study: this is highly ABI/hardware-sensitive code with strict assumptions about `#address-cells`, `ranges`, power-of-two sizes, contiguous PCI memory windows, and register layouts; on mismatch it falls back with console warnings rather than partial repair.
