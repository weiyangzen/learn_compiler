# Research: sources/bpf-next/drivers/s390/block/Makefile

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/s390/block/Makefile`
Purpose: Kbuild object composition for S/390 block drivers.

Important symbols/configuration:
- Multi-object modules: `dasd_mod-objs`, `dasd_eckd_mod-objs`, `dasd_fba_mod-objs`, `dasd_diag_mod-objs`, `scm_block-objs`.
- `ifdef CONFIG_DASD_EER` appends `dasd_eer.o` into `dasd_mod-objs`.
- `obj-$(CONFIG_...)` ties Kconfig selections to final objects.

Dependencies:
- Kbuild and the Kconfig symbols from the same directory.

Integration role:
- Shows that `dasd.c` is only one part of the `dasd_mod.o` aggregate, alongside ioctl/proc/devmap/genhd/ERP code.
- Explains why many helpers referenced from `dasd.c` live elsewhere.

Risks:
- Build composition is configuration-sensitive; profiling/EER logic changes the main DASD object shape.

Study notes:
- Good map for locating sibling source files needed to fully understand symbols referenced from `dasd.c`.
