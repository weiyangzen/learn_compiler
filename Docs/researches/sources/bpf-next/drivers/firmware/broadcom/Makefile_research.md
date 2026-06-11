# Research: sources/bpf-next/drivers/firmware/broadcom/Makefile

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/broadcom/Makefile`
- Purpose: object wiring for the Broadcom firmware directory.
- Important configuration: builds `bcm47xx_nvram.o`, `bcm47xx_sprom.o`, and `tee_bnxt_fw.o` behind `CONFIG_BCM47XX_NVRAM`, `CONFIG_BCM47XX_SPROM`, and `CONFIG_TEE_BNXT_FW`.
- Integration role: this is the direct build link between the Kconfig symbols and the implementation files.
