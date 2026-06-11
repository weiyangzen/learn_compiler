# Research: sources/bpf-next/arch/arm/mach-mvebu/board-v7.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/board-v7.c`
- DT machine descriptors for Armada 370/XP, 375, 38x, and 39x. It initializes IRQs, SCU, coherency fabric, and MBUS; optionally reserves the first 10 KiB of each DRAM bank for bootloader DDR training overwrite; patches old I2C compatibles on early Armada XP revisions; and installs Armada XP SMP ops in `dt_fixup`.
- Dependencies: DT scanning/mapping, cache/SCU helpers, `coherency_init()`, `mvebu_mbus_dt_init()`, and SoC-ID lookup. Risks/study notes: the DDR training reservation is only compiled under `CONFIG_SUSPEND`; the I2C quirk mutates live device-tree properties at boot.
