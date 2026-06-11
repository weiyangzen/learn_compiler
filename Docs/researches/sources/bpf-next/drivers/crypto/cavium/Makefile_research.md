# Research: sources/bpf-next/drivers/crypto/cavium/Makefile

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/Makefile`
- Purpose: top-level build switch for Cavium crypto drivers.
- Important symbols/config: `obj-$(CONFIG_CRYPTO_DEV_CPT) += cpt/` and `obj-$(CONFIG_CRYPTO_DEV_NITROX) += nitrox/`.
- Integration/study notes: this is the branch point between the older Thunder CPT driver family and the NITROX family; Kconfig selects decide which subtree is entered.
