# Research: sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/ops_bcm4706.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/ops_bcm4706.c`
- Purpose: BCM4706-specific NAND implementation on top of BCMA ChipCommon nonstandard control/data registers.
- Important symbols/configuration: `NCTL_*` bits encode command sequencing; `NFLASH_READY_RETRIES` bounds polling loops; `bcm47xxnflash_ops_bcm4706_ns_to_cycle()` derives wait-counter fields from clock frequency.
- I/O model: implements legacy NAND callbacks (`cmd_ctrl`, `cmdfunc`, `read_byte`, `read_buf`, `write_buf`, `dev_ready`) because BCM4706 command/address/page/column handling does not map cleanly to standard core helpers.
- Read/write path: `bcm47xxnflash_ops_bcm4706_read()` and `_write()` program row/column registers, issue READSTART/SEQIN-style controller commands, then transfer 32-bit words through `BCMA_CC_NFLASH_DATA`.
- Initialization: enables NAND access, computes wait counters from package option or PLL, calls `nand_scan()`, then derives and programs row/column size encoding for `BCMA_CC_NFLASH_CONF`.
- ECC: explicitly unimplemented, with `ecc.engine_type = NAND_ECC_ENGINE_TYPE_NONE`; BBT is stored in flash with `NAND_BBT_USE_FLASH`.
- Risks/study notes: code assumes 4-byte aligned transfer granularity in several places; many errors only log and return early without richer recovery; READID is fully cached because the hardware requires a special final cycle; this is a legacy callback-style driver rather than `exec_op`.
