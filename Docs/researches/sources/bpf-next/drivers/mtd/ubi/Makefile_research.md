# Research: sources/bpf-next/drivers/mtd/ubi/Makefile

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/ubi/Makefile`
- Purpose: Kbuild composition for UBI core and optional companion drivers.
- Important symbols/configuration: `ubi-y` lists the core object set; `ubi-$(CONFIG_MTD_UBI_FASTMAP)` and `ubi-$(CONFIG_MTD_UBI_BLOCK)` append optional core-integrated features; separate modules/objects are built for `gluebi` and `nvmem`.
- Dependencies: driven directly by the Kconfig symbols from `ubi/Kconfig`.
- Integration role: controls linkage shape: the main `ubi.o` is an aggregate object, while `gluebi.o` and `nvmem.o` are separate build outputs.
- Risks: none in the file itself; it is a concise manifest.
- Study notes: `block.o` is linked into `ubi.o` rather than built standalone, matching the Kconfig help that says block support is built into the UBI driver.
