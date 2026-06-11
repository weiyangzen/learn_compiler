# Research: sources/bpf-next/drivers/crypto/ccp/Kconfig

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/Kconfig`
Purpose: build-time feature toggles for AMD Secure Processor/CCP stack. Important symbols: `CRYPTO_DEV_CCP_DD`, `CRYPTO_DEV_SP_CCP`, `CRYPTO_DEV_CCP_CRYPTO`, `CRYPTO_DEV_SP_PSP`, `CRYPTO_DEV_CCP_DEBUGFS`. Dependencies: architecture and subsystem guards (`CPU_SUP_AMD || ARM64`, `DMADEVICES`, `AMD_IOMMU`, `PCI_TSM`). Integration role: splits base device driver, CCP crypto offload, PSP support, and debugfs exposure into separate config knobs. Study notes: crypto frontend depends on both base driver and SP_CCP; debugfs is opt-in and gated on SP_CCP.
