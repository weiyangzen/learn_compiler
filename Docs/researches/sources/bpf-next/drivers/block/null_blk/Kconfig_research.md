# Research: sources/bpf-next/drivers/block/null_blk/Kconfig

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/null_blk/Kconfig`
- Purpose: Kconfig entry points for the null block test driver.
- Important symbols/configuration: `BLK_DEV_NULL_BLK` enables the driver and selects `CONFIGFS_FS`; `BLK_DEV_NULL_BLK_FAULT_INJECTION` adds configfs-driven fault injection and depends on both the driver and `FAULT_INJECTION_CONFIGFS`.
- Dependencies: configfs is mandatory even for the base driver; fault injection support is an optional extension.
- Integration role: this file controls whether the `null_blk` directory builds at all and whether fault injection code in `main.c` is compiled.
- Risks: none in logic; the main implication is feature gating.
- Study notes: pair this with `Makefile` and the `#ifdef CONFIG_BLK_DEV_NULL_BLK_FAULT_INJECTION` blocks in `main.c`.
