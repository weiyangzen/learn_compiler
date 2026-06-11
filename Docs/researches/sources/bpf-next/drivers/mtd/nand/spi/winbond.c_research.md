# Research: sources/bpf-next/drivers/mtd/nand/spi/winbond.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/winbond.c`
- Purpose/integration: Winbond (`0xEF`) support spanning classic, high-speed, multi-die, and octal/ODTR families; adds vendor ops for VCR writes and target select, HS/VCR configuration callbacks, and multiple OOB/ECC schemes.
- Dependencies/risks/study: deeply tied to core ODTR support, dirmap selection, and vendor ops; key study areas are `w35n0xjw_vcr_cfg()`, `w25n0xjw_hs_cfg()`, and multi-die `w25m02gv_select_target()`. Risks are interface-mode transitions, dummy-cycle programming, and ensuring init forces buffer-read mode across all dies.
