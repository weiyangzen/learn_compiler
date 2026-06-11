# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/Kconfig

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/Kconfig`
- Purpose: Kconfig for NITROX PF driver support.
- Important symbols/config: hidden umbrella `CRYPTO_DEV_NITROX`, visible `CRYPTO_DEV_NITROX_CNN55XX`, and selected deps `CRYPTO_SKCIPHER`, `CRYPTO_AES`, `CRYPTO_LIB_DES`, `FW_LOADER`; user dependency is `PCI_MSI && 64BIT`.
- Integration/study notes: unlike CPT, this driver explicitly selects crypto primitives and firmware loader support because firmware-backed offload is integral to bring-up.
