# Research: sources/bpf-next/drivers/firmware/qemu_fw_cfg.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/qemu_fw_cfg.c`
- Purpose: exposes QEMU `fw_cfg` firmware configuration entries in sysfs and optionally supports command-line-instantiated fw_cfg devices and DMA writes for vmcoreinfo.
- Important symbols: I/O globals (`fw_cfg_reg_ctrl/data/dma`), `fw_cfg_read_blob()`, `fw_cfg_write_blob()`, `fw_cfg_do_platform_probe()`, sysfs entry machinery (`fw_cfg_sysfs_entry`, `fw_cfg_register_file()`, `fw_cfg_build_symlink()`), command-line parser under `CONFIG_FW_CFG_SYSFS_CMDLINE`.
- Dependencies/integration: platform driver with OF/ACPI match, optional ACPI global lock, sysfs kobjects/ksets, VMCOREINFO/DMA support, and firmware top-level kobject under `/sys/firmware/qemu_fw_cfg`.
- Behavior: maps IO/MMIO window, validates `"QEMU"` signature, reads file directory entry `FW_CFG_FILE_DIR`, creates `/by_key/<select>` kobjects with metadata plus `raw` bin attribute, and best-effort `/by_name/...` symlink tree.
- Risks: heavy global state means only one device is supported. The path-building logic tolerates malformed names but may trigger sysfs warnings on collisions. DMA support assumes physical addressing without IOMMU protection and only exists when revision flags and register mapping allow it.
- Study notes: the file is half transport/probing and half sysfs object management; the latter is the larger maintenance surface.
