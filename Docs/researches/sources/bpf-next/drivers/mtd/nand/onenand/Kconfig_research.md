# Research: sources/bpf-next/drivers/mtd/nand/onenand/Kconfig

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/Kconfig`
- Purpose: configuration menu for OneNAND core support and board/controller-specific glue.
- Important symbols/config: `MTD_ONENAND` gates the subsystem. Optional features include `MTD_ONENAND_VERIFY_WRITE`, `MTD_ONENAND_OTP`, and `MTD_ONENAND_2X_PROGRAM`. Platform variants are `MTD_ONENAND_GENERIC`, `MTD_ONENAND_OMAP2`, and `MTD_ONENAND_SAMSUNG`.
- Dependencies/integration: options depend on MMIO and, for SoC-specific drivers, the relevant architecture/platform symbols such as `OMAP_GPMC` or Samsung SoCs.
- Risks: `2X_PROGRAM` changes the effective page/block interpretation for supported chips, so consumers need to understand that logical geometry can diverge from simpler OneNAND expectations.
- Study notes: this file is the feature gate for the `onenand/` subtree, especially the generic platform glue in `generic.c`.
