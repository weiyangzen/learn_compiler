# Research: sources/bpf-next/drivers/mtd/nand/raw/Makefile

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/Makefile`
- Raw NAND build wiring: maps Kconfig symbols to controller objects/subdirectories and defines the composition of the core `nand.o` aggregate.
- Important symbols/config: `obj-$(CONFIG_MTD_RAW_NAND) += nand.o`, per-controller assignments like `obj-$(CONFIG_MTD_NAND_QCOM) += qcom_nandc.o`, `obj-$(CONFIG_MTD_NAND_ARASAN) += arasan-nand-controller.o`, and `nand-objs := nand_base.o ... nand_toshiba.o`.
- Risks/study notes: this is the integration map between Kconfig and compiled objects; OneNAND is notably outside this raw NAND subtree, so repository readers need to keep the raw NAND vs OneNAND split in mind.
