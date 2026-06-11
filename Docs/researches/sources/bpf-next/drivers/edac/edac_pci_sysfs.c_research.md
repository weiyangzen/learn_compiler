# Research: sources/bpf-next/drivers/edac/edac_pci_sysfs.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/edac_pci_sysfs.c`
- Purpose: sysfs frontend and parity-scanning implementation for EDAC PCI support.
- Important symbols: module params `check_pci_errors` and `edac_pci_panic_on_pe`; per-instance sysfs via `edac_pci_create_instance_kobj()`; top-level `/sys/.../edac/pci` setup in `edac_pci_main_kobj_setup()`; parity routines `edac_pci_do_parity_check()`, `edac_pci_clear_parity_errors()`, `edac_pci_handle_pe()`, `edac_pci_handle_npe()`.
- Dependencies: EDAC core sysfs root from `edac_get_sysfs_subsys()`, PCI iteration APIs, and `edac_pci_ctl_info` from `edac_pci.h`.
- Integration role: exposes global EDAC PCI policy/counters in sysfs, exposes per-controller counters, and implements the actual PCI config-space parity/status scan used by generic or event-driven PCI EDAC paths.
- Risks: sysfs integer stores use `isdigit(*buffer)` plus `simple_strtoul()`, which is permissive and ignores malformed trailing input. Global counters `pci_parity_count`/`pci_nonparity_count` are `atomic_t`, but sysfs attributes `pci_parity_count`/`pci_nonparity_count` are wired through `edac_pci_int_show()` as if they were plain `int *`, which is type-fragile.
- Study notes: the kobject lifetime model is two-level: instance kobjects hold refs on the main `pci` kobject, and the main kobject holds a module ref until the last instance disappears.
