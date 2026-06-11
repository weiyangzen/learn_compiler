# Research: sources/bpf-next/drivers/mtd/nand/Makefile

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/Makefile`
- Purpose: build wiring for generic NAND core, ECC engines, and subdirectories.
- Important symbols/config: `nandcore-objs := core.o bbt.o`, with optional ECC pieces appended through `nandcore-$(CONFIG_MTD_NAND_ECC)` and specific engine symbols. Standalone objects include `ecc-mtk.o`, `ecc-realtek.o`, and shared `qpic_common.o` for Qualcomm-related configs.
- Dependencies/integration: object composition mirrors Kconfig. `obj-y += onenand/ raw/ spi/` always descends into those directories, leaving actual object inclusion to subdir Kconfig/Makefiles.
- Risks: none in logic, but the split between `nandcore` aggregation and separately built ECC drivers is important when tracing symbol provenance.
- Study notes: useful as the high-level map of which source files actually become part of `nandcore` versus standalone platform drivers.
