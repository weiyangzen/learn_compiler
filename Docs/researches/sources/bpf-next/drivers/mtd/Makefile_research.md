# Research: sources/bpf-next/drivers/mtd/Makefile

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/Makefile`
Purpose: build manifest for MTD core, translation layers, and subdirectories.

Important symbols/configuration: `obj-$(CONFIG_MTD) += mtd.o` builds the core aggregate from `mtdcore.o mtdsuper.o mtdconcat.o mtdpart.o mtdchar.o`, plus optional `mtd_virt_concat.o`. `obj-$(CONFIG_MTD_BLKDEVS)` and related lines wire Kconfig selections to user-facing block/FTL/logging modules. `nftl-objs` and `inftl-objs` show multi-object module composition.

Dependencies: directly mirrors symbols from `drivers/mtd/Kconfig`; always descends into `parsers/`, `chips/`, `lpddr/`, `maps/`, `devices/`, `nand/`, `tests/`, while `spi-nor/`, `ubi/`, and `hyperbus/` stay conditional.

Integration role: connects subsystem configuration to final link products and reveals the boundary between the core `mtd.o` aggregate and optional modules.

Risks: `obj-y += tests/` means the tests directory is always traversed, even if individual test objects are gated internally; understanding actual built artifacts requires both this file and each subdir’s Makefile/Kconfig.

Study notes: use this as the entry point for “what object implements what Kconfig symbol” before diving into source.
