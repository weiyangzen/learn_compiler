# Research: sources/bpf-next/drivers/edac/Makefile

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/Makefile`
- Purpose: build map for EDAC core objects and all hardware-specific drivers.
- Important symbols: `obj-$(CONFIG_EDAC) := edac_core.o` assembles the common framework from `edac_mc.o`, `edac_device.o`, sysfs helpers, module glue, and optional `debugfs.o`, `scrub.o`, `ecs.o`, `mem_repair.o`.
- Dependencies/integration: config symbols from Kconfig directly select objects; `CONFIG_PCI` conditionally extends the core with `edac_pci.o` and `edac_pci_sysfs.o`. Shared implementation is reused through multi-object modules like `mpc85xx_edac_mod`, `layerscape_edac_mod`, and `skx_edac_common.o`.
- Risks: object composition is part of behavior. For example `EDAC_SKX`, `EDAC_I10NM`, and `EDAC_IMH` all share `skx_common.o`; changing that file affects multiple families. `edac_op_state` behavior also depends on which drivers compile in poll vs IRQ support.
- Study notes: `a72_edac.o`, `al_mc_edac.o`, `altera_edac.o`, `amd64_edac.o`, and `amd76x_edac.o` are all independent leaf drivers hanging off the same core APIs.
