# Research: sources/bpf-next/drivers/crypto/cavium/cpt/Kconfig

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/Kconfig`
- Purpose: Kconfig definitions for Cavium CPT support.
- Important symbols/config: hidden umbrella `CRYPTO_DEV_CPT`, user-visible `CAVIUM_CPT`, dependencies on `ARCH_THUNDER || COMPILE_TEST`, `PCI_MSI`, and `64BIT`, and `select CRYPTO_DEV_CPT`.
- Integration/risk: this splits feature enablement from generic build plumbing. The 64-bit and MSI dependency matches the code’s extensive `readq/writeq`, DMA, and MSI-X assumptions.
