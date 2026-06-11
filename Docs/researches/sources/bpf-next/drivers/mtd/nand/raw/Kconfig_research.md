# Research: sources/bpf-next/drivers/mtd/nand/raw/Kconfig

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/Kconfig`
- Build-time feature matrix for the raw NAND subsystem: `MTD_RAW_NAND` enables the raw NAND core/ECC stack, and the rest of the file exposes controller-specific driver options and dependencies.
- Important symbols/config: `config MTD_RAW_NAND`, controller entries such as `MTD_NAND_OMAP2`, `MTD_NAND_QCOM`, `MTD_NAND_ARASAN`, `MTD_NAND_GPIO`, plus helper configs like `MTD_NAND_OMAP_BCH` and `MTD_NAND_OMAP_BCH_BUILD`. Dependencies encode architecture, DMA, OF, clock, and helper-library requirements.
- Risks/study notes: this file determines which objects in `raw/Makefile` can ever build; some drivers have secondary config gates or implied helper modules, so debugging “missing driver” issues starts here.
