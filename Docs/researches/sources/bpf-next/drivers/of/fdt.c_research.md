# Research: sources/bpf-next/drivers/of/fdt.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/fdt.c`
- Purpose: core flattened device tree (FDT) ingest path for early boot and later unflattening into live `struct device_node` trees; also owns many `/chosen`, memory, initrd, crashdump, and root-cell helpers.
- Important symbols/config: `of_fdt_limit_memory()`, `__unflatten_device_tree()`, `of_fdt_unflatten_tree()`, `early_init_dt_verify()/scan()/scan_nodes()`, `early_init_dt_scan_memory()`, `early_init_dt_scan_chosen()`, `unflatten_device_tree()`. Gated heavily by `CONFIG_OF_EARLY_FLATTREE`, `CONFIG_OF_KOBJ`, `CONFIG_SYSFS`, `CONFIG_SERIAL_EARLYCON`, `CONFIG_CRASH_DUMP`, `CONFIG_KEXEC_HANDOVER`, `CONFIG_BLK_DEV_INITRD`.
- Dependencies/integration: built on `libfdt`, `memblock`, `of_private.h`, arch hooks like `early_init_dt_add_memory_arch()`, and global DT state such as `initial_boot_params`, `of_root`, `dt_root_{addr,size}_cells`; calls into alias scan, reserved-memory scan, randomness, earlycon, kexec handover, and sysfs export.
- Risks/study notes: many routines mutate the boot FDT in place (`fdt_setprop`, `fdt_delprop`, `fdt_nop_property`), so CRC tracking (`of_fdt_crc32`) and ordering matter; unflattening is two-pass and uses raw pointer bump allocation with an end marker check; node order is manually reversed to preserve DTS order expectations; several helpers assume root `#address-cells/#size-cells` were initialized first.
