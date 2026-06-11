# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcma_nand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcma_nand.c`
- Purpose: BCMA-bus glue for the generic BRCMNAND controller on supported Broadcom chips other than BCM4706.
- Important symbols: `struct brcmnand_bcma_soc` stores the BCMA ChipCommon pointer; `brcmnand_bcma_read_reg()`/`_write_reg()` map generic BRCMNAND offsets into BCMA registers and selectively byte-swap fields that are exposed big-endian.
- Data-path nuance: `brcmnand_bcma_prepare_data_bus()` resets `BCMA_CC_NAND_CACHE_ADDR` before accesses to keep the flash-cache window aligned.
- Dependencies: BCMA ChipCommon, `brcmnand_soc.ops`, and `brcmnand_probe()`.
- Integration role: provides non-MMIO `read_reg`/`write_reg` hooks so the core can operate against BCMA transport; rejects BCM4706 and instructs users to use `bcm47xxnflash`.
- Risks/study notes: register swapping is offset-specific and easy to regress if new offsets are added; this file is why the core has the `BRCMNAND_NON_MMIO_FC_ADDR` special case.
