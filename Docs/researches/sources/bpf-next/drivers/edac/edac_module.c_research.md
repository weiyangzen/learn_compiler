# Research: sources/bpf-next/drivers/edac/edac_module.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/edac_module.c`
- Purpose: EDAC core module entry/exit and top-level EDAC sysfs bus registration.
- Important symbols: `EDAC_VERSION`, `edac_set_debug_level()` and `edac_debug_level` under `CONFIG_EDAC_DEBUG`, `edac_op_state_to_string()`, static `edac_subsys`, `edac_init()`, `edac_exit()`.
- Dependencies: EDAC core helpers from `edac_mc.h`/`edac_module.h`, especially `edac_mc_sysfs_init/exit()`, `edac_pci_clear_parity_errors()`, `edac_debugfs_init/exit()`, and workqueue setup/teardown.
- Integration role: creates `/sys/devices/system/edac`, exposes `edac_get_sysfs_subsys()` to other EDAC files, then initializes sysfs/debugfs/workqueue in a defined order via `subsys_initcall()`.
- Risks: init unwinding is manual and order-sensitive; the `FIXME` notes PCI parity clearing only covers devices present at module init, not later hotplugged devices.
- Study notes: `edac_op_state_to_string()` is a small but central diagnostic helper used by lower drivers when logging controller mode.
